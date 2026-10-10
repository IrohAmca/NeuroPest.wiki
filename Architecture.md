> Türkçe: [Mimari](Mimari)

## 2.1 Processes and data flow

NeuroPest is three cooperating processes. The GUI never waits for the brain.

```mermaid
flowchart LR
  subgraph GUI["GUI process (Qt, about 60 Hz tick)"]
    OV["Transparent click-through overlay"]
    PH["Odor field and antennae"]
    ME["Metabolism: energy and hunger"]
    FL["Fly body: position, heading, walls"]
  end
  subgraph CAP["Capture process"]
    BB["GDI BitBlt, 480x480 crop around the fly"]
  end
  subgraph ENG["Engine worker process (4 ms chunks)"]
    EN["Sensory encoding: Poisson drive"]
    NET[("LIF network, 15k to 138k neurons")]
    RD["Readout: 80 ms smoothed DN rates and GF spike event"]
    SM["State machine"]
    MB["Mushroom-body valence layer, 50 ms step"]
    EY["Vision detectors, 20 ms frames"]
  end
  OV --> FL
  PH --> EN
  ME --> EN
  FL -->|"pose, cursor, stamp"| EN
  BB -->|"shared memory"| EY
  EY --> EN
  EN --> NET --> RD --> SM
  SM -->|"state, steer, telemetry"| FL
  RD --> MB
  MB -->|"valence"| EN
```

| Piece | Where | Facts |
|---|---|---|
| Overlay | `neuropest/app.py` | Frameless, translucent, click-through, always on top; inset by 1 px so Windows does not treat it as a fullscreen app and demote the taskbar (fixed in v0.5.2). Excluded from screen capture with `SetWindowDisplayAffinity(0x11)`, so the fly never sees itself. |
| Tick | `app.py` `Overlay.tick` | 16 ms timer; physics `dt` clamped to 50 ms. |
| Input to worker | `runner.py` | A shared array of 28 doubles, *latest value wins*. Every frame carries a `perf_counter` stamp so the worker measures the cursor's closing speed itself. |
| Output from worker | `runner.py` | A shared array of 36 doubles: state index, DN rates, valence, dopamine, real-time factor, CPU, lag. |
| Chunk size | `runner.py` | 4 ms (CPU) or 12 ms (GPU: a read-back costs about 1 ms regardless of size). |
| Pacing | `runner.py` | Wall-clock paced; if the circuit is too heavy it falls behind, reports `lag_ms`, and drops a backlog beyond 0.25 s (slow motion instead of catching up). |
| Restart | `runner.py` | Changing circuit, size, `dt` or hardware swaps the worker on a helper thread; each start gets fresh shared arrays. |
| Capture | `capture.py` | Own process, zero-lock shared memory; 8 fps while the scene changes, 2 fps when static; ≈5 ms per frame; per-monitor DPI aware. |
| Control window | `control.py` | Seven pages: Live Telemetry, Behaviour, Visual Input, Pheromones & Odor, Circuit & Hardware, Appearance, Learning & Memory. |

## 2.2 Modules

| Module | Role |
|---|---|
| `brain.py` | Glue: stimulus → Poisson drive on named groups; spikes → rates → behaviour state. Holds `BrainSpec` (per-circuit gains and thresholds), arousal, valence hooks, V_motor. |
| `flywire.py` | FlyWire loader, named neuron groups, relevance ranking, tiers, left-right symmetrisation. |
| `engine/` | `LIFEngine` (event-driven Numba CPU), `ReferenceEngine` (dense NumPy, the test oracle), `WGPUEngine` (WebGPU), `Network`, `LIFParams`. |
| `vision.py`, `visual.py`, `visionparams.py`, `eyebuild.py`, `capture.py` | Visual front end ([§6](Vision)). |
| `mushroom.py` | Learning layer ([§9](Reinforcement-Learning)), random model and real-wiring model. |
| `metabolism.py`, `pheromone.py` | Hunger ([§7](Hunger-and-Metabolism)) and odor field ([§8](Pheromone-and-Olfaction)). |
| `fly.py` | Kinematics, wall physics, multi-monitor play area. |
| `render.py`, `theme.py`, `tray.py`, `mb_view3d.py`, `mb_geometry.py` | Sprites and skins, UI theme, tray icon, 3D mushroom-body viewer. |
| `toy_circuit.py` | 146-neuron hand-built fallback (LOOM 40, VIS 40, GF 6, WALK 30, REST 30) used when the connectome is not installed. |

## 2.3 Data pipeline

Raw files (not in git): `Connectivity_783.parquet` (100.8 MB) and `Completeness_783.csv` from the Shiu et al.
packaging, plus `Supplemental_file1_neuron_annotations.tsv` (Schlegel et al.). `tools/build_flywire.py` writes
`data/circuits/flywire_v783.npz` (≈125 MB) and a per-tier cache; `build_eye.py`, `build_mushroom.py`,
`fidelity.py` write the eye, mushroom and tier tables. The packaged Windows app downloads and builds the
connectome on first launch (about 135 MB). Per-tier `.npz` files load in about 20 ms instead of 0.8 s from the full
cache. **[MEASURED]**, commit `53f1d0d`.

## 2.4 Stack

Python 3.13 (pinned: all Numba timings were taken on it), PySide6, NumPy/SciPy, Numba, `wgpu`; built with `uv`;
PyInstaller for the Windows release; CI runs the pytest suite on Windows. Code licence PolyForm Noncommercial 1.0.0;
FlyWire data **CC BY-NC 4.0** (an earlier README said CC BY 4.0, corrected in `bb00fea`).


## Screenshots

![Live telemetry page](images/ui-live-telemetry.png)

*Control panel rendered offscreen with a fake engine: the layout is real, the numbers are placeholders.*

![Circuit and hardware page](images/ui-circuit.png)

*Control panel rendered offscreen with a fake engine: the layout is real, the numbers are placeholders.*

![Tray menu](images/ui-tray-menu.png)

*Tray menu.*
