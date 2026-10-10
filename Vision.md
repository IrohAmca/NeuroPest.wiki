# Vision

The fly can see in two ways. By default the cursor is shown to the visual system as a dark disc at eye level (`cursor_model="sphere"`). With **Screen Capture Vision** enabled, it looks at the real pixels of your desktop through a compound-eye model built from the connectome.

```mermaid
flowchart LR
    SCR["Desktop pixels"] --> CAP["capture.py<br/>GDI BitBlt 480×480<br/>own window excluded"]
    CUR["Cursor as dark disc<br/>(default scene)"] --> FUN
    CAP --> FUN["Funnel view<br/>one ray per medulla column<br/>(azimuth, elevation, eye height)"]
    FUN --> DET["Retinotopic detectors<br/>expansion (LPLC2-like)<br/>small object (LC10-like)"]
    DET --> PN["Projection-neuron rates<br/>through connectome receptive fields<br/>LPLC2 · LC4 · LPC1 · LC10"]
    PN --> NET["LIF connectome"]
    DET --> MBC["Mushroom Body cue PNs<br/>aMe12 · MTe32 · MTe30 · LTe25 · MTe40 · aMe26 · LTe72 · MTe37"]
```

## Geometry: the funnel

The fly stands on the screen plane at a configurable eye height. Each medulla column looks along an (azimuth, elevation) direction taken from the connectome. A direction pointing below the horizon meets the screen at distance `h / tan(−elevation)`, so the nearby screen is seen by the fine, lower ommatidia while the far screen is squeezed into a thin band just under the horizon: a funnel with a very low slope.

![Visual input tab](images/ui-visual-input.png)

*Eye Height in the control panel changes the downward cone angle.*

## Capture pipeline

| Property | Value |
|---|---|
| API | Windows GDI `BitBlt`, in a dedicated subprocess |
| Region | 480 × 480 px centered on the fly, converted to uint8 grayscale (Numba) |
| Cost | ≈ 5 ms per frame |
| Frame rate | 8 fps while the scene changes (≈ 4 % of a core), 2 fps when static (≈ 1 %) |
| Transport | Zero-lock shared memory (`multiprocessing.Array`) |
| Self-exclusion | `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` so the fly never sees itself |
| Monitors | Per-monitor DPI awareness, including negative virtual-screen coordinates |

## Detectors

| Detector | Mimics | Computes | Drives |
|---|---|---|---|
| Expansion | LPLC2 / LC4 | Symmetric outward edge growth across four quadrants; LPLC2 reads area (angular size), LC4 reads expansion velocity | Giant Fiber escape, MDN retreat |
| Small object | LC10 | Local dark or bright contrast against the surround | Bearing and steering (DNa02) |

Scene change is measured at the *current* pose, so the fly's own walking is not mistaken for looming.

## Calibration

- `tools/build_eye.py` builds `eye.npz` (photoreceptor directions) and `field.npz` (columns and receptive fields) from the raw connectome, plus an `eye_map.png` sanity plot.
- `tools/vision_runner.py` runs the real worker with scripted cursor motions; `tools/vision_calibrate.py` scans cursor scenes over eye height and speed through the same `VisionDrive` the app uses.
- **Body axes** (ahead / right / up) are derived from the data itself: photoreceptors give right, gustatory-to-central-complex gives up, Kenyon-cells-to-olfactory gives ahead. The volume is mirrored relative to its left/right labels, so the model uses the labelled sides.

## Honest limits

A spiking optic lobe driven by the image did **not** produce looming or motion selectivity (`tools/vision_experiment.py`). The optic lobe is therefore replaced by the two simple detectors above, and only their outputs drive the real projection neurons. See [Problems and Solutions](Problems-and-Solutions).
