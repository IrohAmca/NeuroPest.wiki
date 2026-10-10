> Türkçe: [Sorunlar ve Çözümler](Sorunlar-ve-Çözümler)

## 10. Problems encountered and what we did

Status at `94a2925`. Evidence in parentheses is a commit, a table in the repository, or a project note.

### 10.1 Circuit and engine

| # | Problem | Cause | What we did | Status |
|---|---|---|---|---|
| 1 | The 2,000-neuron circuit stopped being faithful once retreat and steering were added (MDN error 66 %) | Active circuit grew with more input families | Ranked tiers over all families and mixtures; 15,000 became the default (`b243e15`) | FIXED |
| 2 | Take-off was slow when read as a smoothed rate | Real take-off is triggered by one or two GF spikes | Read 2 GF spikes in 10 ms as an event; rate kept as exit and second path: 16 → 8 ms at 20 /s (`72ce151`) | FIXED |
| 3 | Worker restart and cold start were slow (about 7 s, then 3.4 s) | Eager pandas/scipy imports; the full cache cut per tier each time | Lazy pandas/scipy imports (`d781c52`: about 7 s down to 3.4 s); per-tier `.npz` cache tied to the full cache by size and mtime and a non-blocking restart (`53f1d0d`) | FIXED |
| 4 | Which integration step? Finer is slow, coarser distorts grooming and steering | Accuracy/speed trade-off | `dt` sweep over 0.1, 0.5 and 1 ms: 0.5 kept; 1 ms ruins grooming (`ef2e3b8`) | DECIDED |
| 5 | Engine reseeds on every call, so seeds `s` and `s+1` replay the same random numbers shifted by 4 ms | `np.random.seed(seed)` inside `_advance`, seed incremented per call | Research probes use seeds spaced by 1,000,003. `tools/latency.py --seeds 8` still uses 0…7: its spread is too narrow | **OPEN** |

### 10.2 Vision

| # | Problem | Cause | What we did | Status |
|---|---|---|---|---|
| 6 | A spiking optic lobe saw neither looming nor motion | Graded cells have no tuning in raw LIF | Two retinotopic detectors, connectome receptive fields (`f8a4ac2`; `tools/vision_experiment.py`) | FIXED (design) |
| 7 | The fly's own walking looked like looming; GUI divided by a clamped frame time so a 200 ms stall made a 4× false speed | Wrong divisor; previous cursor position measured from the old fly position | Closing speed measured in the worker from stamped samples; scene change measured from the current pose; gaps over 250 ms ignored (`f8a4ac2`, `18be48d`) | FIXED |
| 8 | A cursor that rested near the fly then left produced a false retreat | 2 s luminance baseline left a bright footprint | 8 s baseline (`vision_calibrate.py`) | FIXED |
| 9 | With the eye raised the pet did not flee at all | A 30 px disc seen from 250 px up spans less than a column | Disc grows with eye height, gain scaled back (`833cdb4`), then an eye-level disc independent of height (`18be48d`) | FIXED |
| 10 | LPC1 is a poor biological stand-in for the retreat input | Probed: LC16 works but needs ≥ 100 Hz | Kept LPC1, labelled **PLACEHOLDER**, raw tables committed (`b6ac149`) | MITIGATED |
| 11 | Screen events inflated 6–25× | The same capture frame pair was re-used every 20 ms and the change divided by 0.02 s | Detector counts a capture change once, with the real interval (`runner._Eye._frame`) | FIXED, but see 12b |
| 12 | Cursor on a captured frame was a flat disc with uncalibrated gains: at 400 px/s only 2 of 16 trials fled | Sphere gains used with a plane-disc drawing | Composite the eye-level sphere on the sampled columns (B2): 16 of 16 flee, same as without capture | FIXED |
| 12b | On a *static* screen (2 fps) the first changed frame arrives 0.5 s later and only 0.02/0.5 = **4 %** of the change is counted: a window or notification opening on a still screen produces no reaction | Over-correction of problem 11 | One-line fix proposed (cap the interval at one active frame); not applied. Whole-window changes then flee, notifications freeze or retreat | **OPEN** |

### 10.3 Behaviour

| # | Problem | Cause | What we did | Status |
|---|---|---|---|---|
| 13 | Left circling on a static desktop (−100 °/s) | AOTU041 → AOTU025 asymmetry ([§5.3](Behavior#53-the-left-bias-finding-cause-fixes)) and a static-contrast small-object channel | A1 temporal channel; A2 symmetric option; A3 filter | FIXED / default stays individual |
| 14 | The A3 filter (α = 0.8) stopped the pet visiting a stationary cursor (0 of 12 vs 6 of 12) | A sustained command was cut by 80 % | α lowered to 0.4 in `0501ef8`; **not re-measured** (the audit measured 0.2, 0.3, 0.5, 0.8: ≤ 0.2 matched the old behaviour) | MITIGATED |
| 15 | Walk / stop was a 0.6 s metronome at the default | One DNp09 spike moved an 80 ms mean over a 3 Hz threshold; 600 ms dwell set the rhythm | C1: 400 ms mean with 3.5 / 2.0 Hz hysteresis. Over-corrected: at the default 0.65 the fly never stops (100 % walking); useful window is only 0.54–0.60; 0.50 → never walks | **OPEN** |
| 16 | Groom blocked retreat | Priority order | Retreat above groom (`4f6d47a`) | FIXED |
| 17 | The "flee from the cursor" rule was removed (`0501ef8`), so flight direction follows DNa02 and the heading | LC10 also steers the fly toward the cursor | Approach from the front: flight path deviates 176° from "directly away" on average; 94° from the side; 4° from behind. **README still says escape is directed opposite to the cursor: stale.** Design rule vs reading DNp02/DNp11 is a pending decision (DNp02 fires on the same side as the stimulus, r = +0.84, but only 0–13 spikes by decision time) | **OPEN** |
| 18 | Food-directed "voluntary" flight misses the food | It runs through the Giant Fiber (about 40–45 Hz, 5–6 spikes), starts about 110–150 px from the food and lands 580–775 px away from it; 4 of 4 trials did not eat in 20 s | Documented; proposal: a GF-free long mode | **OPEN** |
| 19 | Default settings: no escape from the cursor (0 / 18) | Cursor "attract" mode zeroes closing speed; odor × hunger > 0.05 zeroes looming, retreat and freeze | Documented; proposals: default cursor "none", graded suppression | **OPEN** |
| 20 | Wall impact "pain" teaches fear of the cursor and does not retreat the fly | One 16 ms frame at 16 Hz into LPC1 never lifts MDN over threshold; the same impact goes straight to PPL1 | Documented | **OPEN** |
| 21 | Odor direction does not emerge from the model ([§8.5](Pheromone-and-Olfaction#85-can-odor-direction-come-from-the-model-a-negative-result)) | No adaptation, depression or inhibitory gain control in the neuron model | Odor steering injected into LC10 | **OPEN** |

### 10.4 Platform and release

| # | Problem | What we did |
|---|---|---|
| 22 | The fly could sit under the Windows taskbar | Use each monitor's available area (`29b5a05`) |
| 23 | The overlay, spanning the whole desktop, made Windows treat it as fullscreen and demote the taskbar; maximised windows slid under it | Inset the overlay by 1 px (`462f3b8`, v0.5.2) |
| 24 | Windows file-locking broke atomic preference writes | Retry with back-off and a direct-write fallback (`6d214d3`) |
| 25 | README said CC BY 4.0 for FlyWire data and a hash-fetch recipe that GitHub refuses | Corrected to CC BY-NC 4.0 with a shallow-clone recipe checked by `git hash-object` (`bb00fea`) |
| 26 | Numba timings drifted between Python versions | Pinned Python 3.13 (`3f4e827`) |
| 27 | Packaged exe could not find the connectome or the eye files | Dynamic circuit discovery in the spec, first-launch connectome pre-fetch, tracked eye/field files (`e4b2823`, `1f74496`) |
| 28 | Display scale other than 100 % drew the fly in the wrong place (reported at `741f35a`) | Later commits switch to physical desktop coordinates and per-monitor DPI awareness (`e2db5c2`, `app.main`); **not re-verified** for this document |

## 11. Open questions and decisions pending

| Topic | State | Where it matters |
|---|---|---|
| Should the default pet be startled by the cursor or chase it? | Open; audit recommendation: startled, odor/food mode optional | [§8.4](Pheromone-and-Olfaction#84-the-escape-gate-and-its-footprint), [§9.7](Reinforcement-Learning#97-what-the-audit-found-about-learning) |
| Escape direction: a labelled design rule or read from DNp02/DNp11? | Open | [§10](Problems-and-Solutions#10-problems-encountered-and-what-we-did) problem 17 |
| Wall contact as pain? | Open; audit recommendation: remove or make mechanical only | [§9.7](Reinforcement-Learning#97-what-the-audit-found-about-learning) |
| Walk / stop: smooth slider, long-tailed bout lengths, a connectome stop path (FG/BB neurons of Sapkal et al. 2024, ids not verified) | Open | [§10](Problems-and-Solutions#10-problems-encountered-and-what-we-did) problem 15 |
| Voluntary flight without the Giant Fiber | Open | [§10](Problems-and-Solutions#10-problems-encountered-and-what-we-did) problem 18 |
| Odor direction from the model: adaptation, depression, gain control in both engines | Research task, outcome uncertain; would force re-calibration of GF/MDN/DNa02 | [§8.5](Pheromone-and-Olfaction#85-can-odor-direction-come-from-the-model-a-negative-result) |
| Retreat input: LPC1 placeholder vs an LC16 detector | Open | [§6.7](Vision#67-the-retreat-input-is-a-placeholder) |
| Fidelity for symmetric tiers | `fidelity.py` not run for them | [§5.3](Behavior#53-the-left-bias-finding-cause-fixes) |
| Speed scale: 70 px/s walking is about 4–5 mm/s if 40 px ≈ 2.5 mm; real flies walk at 10–30 mm/s | A choice for a pet; the owner was asked | [§5.2](Behavior#52-kinematics) |
| Unused or stale pieces | `BrainSpec.min_fly_ms`; `spawn_random_sources(attract_ratio=…)` call in `app.py` would raise `TypeError` (rare path); `neuropest-download` mushroom step message; README escape-direction line; REFERENCES.md reset potential (−55 mV, the code uses −52 mV) and the file `engine/lif.py` (now `lif_numba.py`); pheromone page says "18 px" border, the code uses 30 px × scale | cleanup |
