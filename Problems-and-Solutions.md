# Problems and Solutions

Building a pet out of a real connectome means running into the places where biology, physics and a desktop computer disagree. This page lists the problems we hit, what caused them, and what we changed.

> **Status:** this is the first pass, assembled from the README, module docstrings and commit history. The detailed investigation write-up is merged in once it is ready; items are grouped by subsystem.

## Performance and fidelity

| Problem | Cause | Solution | Where |
|---|---|---|---|
| The full connectome runs at only ×2.5 real time on average, ×0.4 in the worst case, on one CPU core | 138,639 neurons and 15.1 M synapses is too much for a background desktop app | **Relevance-ranked reduced tiers.** Silent neurons are pruned; the 15,000-neuron tier keeps r = 0.999 against the full brain (takeoff error 0.6 %) at ×11 average speed | [Neural Layers](Neural-Layers#reduced-connectome-tiers), `tools/fidelity.py` |
| Heavy circuits froze the overlay | Simulation shared the GUI event loop | Brain runs in its own **worker process**; GUI and worker exchange state through shared arrays; the worker reports `lag_ms` / `rt` instead of blocking | [Architecture](Architecture) |
| Dense visual input overwhelms the CPU engine (×0.2–0.3 at 100 % retina, 100 Hz) | Event-driven cost scales with spikes | **WebGPU engine** (Vulkan / Metal / DirectX, no CUDA); *Auto* uses it from 50,000 neurons | [Neural Layers](Neural-Layers#simulation-engines) |
| Screen capture stalled the app | Capturing and converting 480 × 480 pixels on the GUI thread | Isolated **capture subprocess** with zero-lock shared memory; 8 fps when moving, 2 fps when static | [Vision](Vision#capture-pipeline) |

## Motor decoding and behavior

| Problem | Cause | Solution | Where |
|---|---|---|---|
| Takeoff took 16 ms, slow for a startle | Takeoff was read from a smoothed firing rate, while the real Giant Fiber needs only one or two spikes | Decode takeoff as an **event**: two GF spikes within 10 ms switch to `FLY`; the smoothed rate only serves as the exit condition. Latency 8 ms at 20/s expansion | `brain.py`, `tools/latency.py` |
| No neuron in the model represents freezing | Freezing has no identified single command neuron | An **engineered rule**: looming above 0.7/s without escape or retreat freezes the fly for ≥ 1.2 s; documented as a rule, not biology | `BrainSpec.freeze_on` |
| The fly turned left much more readily than right | FlyWire is a single brain with real left/right asymmetry | Optional **hemispheric symmetrization** (weight and sign averaging) and a note in the Circuit tab | `flywire.py`, `lif_wgpu.py` |
| Retreat had no clean sensory driver | The sensory input that drives MDN under looming is still uncertain | **LPC1 is used as a functional surrogate**, and marked as such; re-probed in the full brain | `tools/probe_retreat.py`, `tools/probe_inputs.py` |
| Food approach and predator avoidance compete for the same motor pathways | A cursor that carries food scent also looms | Food odor **suppresses looming escape and retreat** while the fly is approaching food; satiated flies keep normal predator avoidance | `brain.py` |

## Vision

| Problem | Cause | Solution | Where |
|---|---|---|---|
| A spiking optic lobe did not respond selectively to looming or motion | Image-driven lamina input to the full simulated optic lobe produced no looming selectivity | Replace the optic lobe with **two retinotopic detectors** (expansion, small object) whose outputs drive the real projection neurons through connectome receptive fields | `tools/vision_experiment.py`, `vision.py` |
| Cursor response depended on eye height | The cursor was a disc lying on the screen plane, seen through the funnel | New default **sphere cursor model**: a dark disc at eye level, expansion = v / d regardless of height. The plane model is kept for real screen content | `visual.py`, `VisionParams.cursor_model` |
| Calibration results did not carry over to the app | The first calibration tool re-implemented the drive with its own gains | `vision_calibrate.py` now runs the **real `VisionDrive`** | `tools/vision_calibrate.py` |
| The fly saw itself in the screenshot and mistook its own sprite for a predator | The overlay is part of the desktop | `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` hides the overlay from the capture | `capture.py` |
| The fly's own walking looked like looming | Whole-scene change is not necessarily an object expanding | Scene change is measured at the **current pose** | `vision.py` |
| How to split looming between LPLC2 and LC4 | Both are looming-sensitive projection neurons, but they are not redundant | **LPLC2 reads angular size, LC4 expansion speed**; the change was reverted once and re-applied in a later PR | PRs on `feat/vision-lc4-lplc2` |

## Learning

| Problem | Cause | Solution | Where |
|---|---|---|---|
| The connectome cannot learn | The FlyWire circuit has no plasticity or neuromodulation | A **designed Mushroom Body layer** on top of the spikes, with dopamine-gated KC→MBON plasticity; only its valence is fed back | [Reinforcement Learning](Reinforcement-Learning) |
| A learned cue should stop teaching once it is predicted | Naive reward learning keeps strengthening | **Dopamine as prediction error** (reinforcement − valence) plus **extinction** when the expected outcome does not arrive | `mushroom.py` |
| Reward should depend on internal state | A satiated fly gains nothing from food | Reward is **gated by hunger** (Krashes et al. 2009) | [Hunger and Metabolism](Hunger-and-Metabolism) |
| A learned memory should survive a restart | Plasticity weights live in RAM | Weights are persisted to `data/memory/fly_memory.npz`, with a *Reset Memory* button | `mushroom.py`, `preferences.py` |

## Desktop integration

| Problem | Cause | Solution | Where |
|---|---|---|---|
| Fly body or wings poked past the screen edge | No margin between center and bezel | A **strict 2 px safety margin** and elastic bounce; the bounce keeps pure physical reflection (no artificial deflection). Each wall hit injects a nociceptive PPL1 pulse, so the fly learns to avoid borders | `fly.py` |
| Multi-monitor setups and negative coordinates | Virtual screen offsets, per-monitor DPI | Screen boxes with portal boundaries and per-monitor DPI awareness | `fly.py`, `capture.py` |
| Preferences failed to save on Windows | File locking | Retry with a direct-write fallback | `preferences.py` |
| The overlay demoted the taskbar | Window flags of the overlay | Overlay fix shipped in v0.5.2 | `app.py` |

## Data and safety

| Problem | Cause | Solution | Where |
|---|---|---|---|
| A pickle file ships with the upstream data | `pickle` can execute arbitrary code on load | `sez_neurons.pickle` is **deliberately not used**; it is not needed for circuit construction | README |
| Hundreds of MB of data cannot live in git | Raw parquet and circuits are large | Data is git-ignored; a **one-click setup dialog** and `neuropest-download` fetch and verify files (git blob SHA-1 table in the README) | `data_manager.py` |
