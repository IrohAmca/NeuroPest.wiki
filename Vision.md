> Türkçe: [Görme](Görme)

## 6.1 Three ways the fly "sees"

| Mode | What drives the projection neurons |
|---|---|
| **Cursor numbers** (default) | distance, closing speed and bearing become rates directly ([§3.2](Neural-Layers#32-input-groups-l1--l2)) |
| **Cursor as an eye-level disc** (`cursor_model = "sphere"`) | a dark disc of 30 px radius facing the fly at eye level, subtending `atan(r/d)`; an approach expands it at `v/d` independent of eye height |
| **Real screen capture** (opt-in) | a 480 × 480 px crop around the fly is sampled through the funnel geometry, and the cursor disc is composited at eye level on top |

## 6.2 Optics and eye model

* **Funnel geometry.** The fly "stands" `h` px above the screen plane. A column looking at elevation `e` below the
  horizon meets the plane at `h / tan(−e)`: near ground falls on fine bottom ommatidia, the far screen is squeezed
  into a thin band under the horizon. This is the right geometry for screen content, and the wrong one for the
  cursor, which is why the cursor is drawn at eye level. **[DESIGNED]**
* **Column directions come from the connectome** (`eyebuild.py`, from the raw files once): a sphere is fitted to
  the medulla's columnar Mi1 neurons, and each column's viewing direction points from the sphere centre to the
  neuron; the body frame (ahead, right, up) is derived from landmark cell classes. Result: **1,584 medulla
  columns**. Fitting a sphere to photoreceptor or lamina positions gave wrong or degenerate fields. **[MEASURED]**
* **Receptive fields.** Every visual projection neuron's field is the synapse-weighted mean direction of its
  presynaptic columnar neurons (the length of the mean says how narrow the field is): **7,995 neurons across 326
  types**, including LPLC2, LC4, LPC1 and LC10 (`data/circuits/field.npz`). The dataset's axes form a left-handed
  frame (a mirrored volume), so labelled sides are used; the eyes are mirror-symmetric. **[CONNECTOME]**
* **Not simulated.** The optic lobe (about 77.5 k neurons, 56 % of the brain, per the earlier README) receives no
  image drive. Driving photoreceptors with Poisson spikes is possible and is what the GPU benchmark does
  (`tools/probe_retina.py`, `bench_gpu.py`), but it was not used for behaviour (next point).

## 6.3 The negative result: a spiking optic lobe did not see looming

`tools/vision_experiment.py` drove lamina cells from an image and ran the full brain on the GPU. A dark disc
approaching, sliding, receding, appearing and the whole screen darkening all left T4/T5/Mi1/LPLC2 silent
(0–0.2 Hz). Adding tonic current (5.5 mV) to lift the optic lobe off rest made the network run away
(270–340 k spikes/s, Giant Fiber at about 12 Hz even on a flat field) with no difference between stimuli.
Cause: graded, non-spiking cells have no tuning in raw LIF. So the optic lobe is skipped. **[MEASURED]**

## 6.4 The two detectors (`vision.Features`)

Computed on the column lattice (numba, ≈1.6 ms per 60 Hz frame, in the engine process):

* **Expansion (LPLC2/LC4-like).** A column lies inside an object and the object's edge grows in **all four
  quadrants** of a ring around it; the *weakest* quadrant counts, so a translating edge or one-sided change scores 0
  and a shrinking object scores 0. A change that is the same everywhere in an eye is subtracted. Dark and bright
  objects are separate channels.
* **Small object (LC10-like).** Temporal centre-surround contrast with a 3 s habituation (the A1 fix).

Scene change is measured **from the current pose** (the previous frame is re-sampled at the present position), so
the fly's own walking is not looming. A slow luminance baseline (8 s) stops a cursor that rested near the fly from
leaving a bright after-image that reads as a growing bright object (a false retreat at 2 s). **[MEASURED]**
(`tools/vision_calibrate.py`, scenario "recede after 3 s near")

## 6.5 LPLC2 reads size, LC4 reads speed

LC4 codes the angular *velocity* of an expanding edge, LPLC2 the angular *size* (von Reyn 2017; Ache 2019,
**[LITERATURE]**). `VisionParams.loom_split` sends the expansion output to LC4 unchanged and to LPLC2 scaled by
how much of its 30° pool the object covers (0 at 10 %, full at 80 %). Peak rates for the default 30 px disc at
800 px/s: LC4 141 Hz, LPLC2 125 Hz; sliding disc 23 / 2 Hz. History: PR #8 introduced it, PR #9 reverted it, PR #12
re-applied it merged with the freeze state (commit message of `39ae1d0`; the reason for the revert is not recorded).
Receptive-field weighting (`rf_sigma_deg`) was tried and left off: at 8–12° total input falls and take-off vanishes
at 800 px/s even with gain 60. **[MEASURED]**

## 6.6 Calibration

`tools/vision_calibrate.py --grid` drives the **real** `VisionDrive`, a 20 ms vision frame and 4 ms engine chunks.
(Its first version re-implemented the drive with its own gains and the findings did not carry over.) Outcome and
time to first reaction, 15,000 tier, eye-level disc, any eye height 20–300 px: **[MEASURED]**

| Approach speed | Outcome | First reaction |
|---|---|---:|
| 150 px/s | stand | n/a |
| 400 px/s | retreat | 0.76 s |
| 800 px/s | flee (take-off) | 0.48 s |
| 1,500 px/s | flee | 0.24 s |
| 800 px/s from 60° right / 100° left | flee | 0.42 / 0.48 s |

A still, sliding (400 px/s at 150 px), receding, or "near for 3 s then leaving" cursor all leave the fly
standing. The old plane-disc model changed with height (at 300 px a 800 px/s approach retreated instead of fleeing)
and is kept as `DISK_PLANE`. A caveat from the audit: with the cursor stopping 20 px away, even 400 px/s ended in
take-off; the table above lists the *first* reaction, the audit counted the strongest. **[MEASURED]**

## 6.7 The retreat input is a placeholder

`RETREAT_IN` is LPC1. In the animal LPC1 is a regressive-flow cell whose activation slows the fly (Isaacson et al.
2023), and MDN's visual input is LC16 (Sen et al. 2017). **[LITERATURE]** The model's probe (`tools/probe_retreat.py`,
123 VPN types with ≥ 4 neurons, tables `data/probes/retreat_*.csv`): **[MEASURED]**

| Type | n | MDN at 25 / 50 / 100 Hz | Note |
|---|---:|---|---|
| **LPC1** | 164 | 19 / 36.5 / 55 Hz | frontal half: 0 / 10 / 28 Hz; GF stays 0 |
| **LC16** | 151 | 0 / 0 / 23.5 Hz | the literature's cell *does* drive MDN in the model, but needs ≥ 100 Hz on all neurons; 0 when only frontal ones are driven |
| LC6 | 125 | 0 / 3.8 / 35 Hz | drives GF (up to 194 Hz) more than MDN: a take-off input |
| LPLC1 | 140 | 0 / 0 / 0 | GF at most 12 Hz; at 25 Hz it sets off a 10 k-neuron avalanche, but no MDN |

LPC1 was kept because it works at low input and its suppression of GF is what separates retreat from take-off.
Read it as a **behaviour design**, not as a biological finding. Moving to LC16 would need a detector that pushes
all LC16 cells to ≥ 100 Hz without suppressing GF, plus re-ranking and re-calibration.

## 6.8 Timing bugs on the screen path

Two bugs, both on the capture path, are covered in [§10](Problems-and-Solutions#10-problems-encountered-and-what-we-did) (problems 11 and 12): re-using the same capture frame pair
every 20 ms inflated screen events 6–25 times; and drawing the cursor as a flat plane disc on the captured frame
used uncalibrated gains.


## Screenshot

![Visual input page](images/ui-visual-input.png)

*Control panel rendered offscreen with a fake engine: the layout is real, the numbers are placeholders.*
