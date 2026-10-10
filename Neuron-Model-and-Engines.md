> Türkçe: [Nöron Modeli ve Motorlar](Nöron-Modeli-ve-Motorlar)

## 4.1 Neuron model

Constants are those of Shiu et al. 2024 (`engine/params.py`). **[LITERATURE]** adopted unchanged:

| Parameter | Value |
|---|---|
| Resting and reset potential | −52 mV |
| Threshold | −45 mV |
| Membrane time constant | 20 ms |
| Synaptic time constant | 5 ms |
| Refractory period | 2.2 ms (state frozen while refractory) |
| Synaptic delay | 1.8 ms, quantised to the time step (4 steps = 2.0 ms at `dt` = 0.5 ms) |
| Unit weight | 0.275 mV per synapse, signed by predicted neurotransmitter |

Dynamics are integrated exactly per step: `dv/dt = (v_rest − v + g)/τ_m`, `dg/dt = −g/τ_syn`; a spike adds its
weight to `g` of each target after the delay.

**Consequence that shapes everything: the model has no spontaneous activity.** A neuron that never fires has no
effect on the rest. This is why reduced circuits work ([§4.3](Neuron-Model-and-Engines#43-reduced-circuits-tiers)) and also why anything that needs an "internal state"
(hunger, arousal, spontaneous walking) has to be designed outside the network.

## 4.2 Engines

| Engine | Style | Notes |
|---|---|---|
| `LIFEngine` | Event-driven Numba CPU | Only *active* neurons are integrated; cost ≈ active neurons × steps + synaptic events, not network size. Rest-snapping at 0.1 mV changed the spike count by 1 in 46,000 and cut work about 1.6 times. |
| `ReferenceEngine` | Dense NumPy | Test oracle; `tests/test_engine.py` compares the two. |
| `WGPUEngine` | WebGPU (`wgpu`), time-driven | One fused dispatch per step; spike scatter into a delay ring with fixed-point atomics (1/4096 mV; WGSL has no float atomics); runs on NVIDIA, AMD, Intel and Apple GPUs through Vulkan, D3D12 or Metal with no CUDA. Weights are rounded to 1/4096 mV; the Poisson generator is a hash. At full-brain scale CPU and GPU give the same spike counts (537,701 vs 538 k spikes/s). |

"Auto" hardware uses the GPU from 50,000 neurons upward; the CPU engine is faster for light, sparse activity.

**GPU benchmark** (full brain, `dt` = 0.5 ms, photoreceptors driven by Poisson spikes, `tools/bench_gpu.py`;
CPU numbers drifted with machine load): **[MEASURED]**

| Load (spikes/s) | CPU (Numba) | GTX 1650 (Vulkan) | Intel UHD (Vulkan) |
|---|---:|---:|---:|
| 10 % retina @ 20 Hz (21 k) | ×9–11 | ×12.8 | ×3.4 |
| 50 % retina @ 20 Hz (105 k) | ×1.9 | ×13.7 | ×3.0 |
| 50 % retina @ 50 Hz (265 k) | ×1.0–1.4 | ×11.7 | ×3.1 |
| 100 % retina @ 50 Hz (538 k) | ×0.5 | ×9.1 | ×2.5 |
| 100 % retina @ 100 Hz (1.1 M) | ×0.2–0.3 | ×7.0 | ×2.1 |
| looming 50 Hz (33 k) | ×0.4 | ×8.6 | ×2.7 |

## 4.3 Reduced circuits ("tiers")

Because silent neurons change nothing, the full network is cut to its *N most relevant neurons*. Relevance is
the neuron's total spike count under the training stimulus protocols in the full brain, with a structural
path score (forward share of input traceable to visual projection neurons × backward share of output reaching the
anchors) as tie-breaker. The stimulus inputs and anchor outputs are pinned first (2,797 neurons, per the
README at `741f35a`), so a "15,000" tier is 12,203 ranked neurons plus the pinned ones.

Error is the mean relative difference against the full brain for stimulus levels the ranking was **not** built
from; speed is simulated seconds per wall second on one core. **[MEASURED]**, `data/circuits/tiers.json`,
`tools/fidelity.py`:

| Neurons | Edges | GF err | MDN err | DNa02 err | Groom err | Mixed err | DN corr. | Speed avg / worst |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2,000 | 26,447 | 28.6 % | 75.0 % | 97.5 % | 52.9 % | 58.2 % | 0.743 | ×65 / ×28 |
| 5,000 | 281,726 | 12.7 % | 19.7 % | 22.6 % | 6.1 % | 10.3 % | 0.993 | ×27 / ×7.0 |
| 10,000 | 788,036 | 9.0 % | 6.1 % | 9.7 % | 3.3 % | 5.4 % | 0.997 | ×20 / ×4.4 |
| **15,000 (default)** | 1,396,150 | **0.6 %** | **5.4 %** | **0.8 %** | **0.4 %** | **2.9 %** | **0.9995** | **×11 / ×2.1** |
| 20,000 | 2,037,857 | 0.1 % | 0.5 % | 1.3 % | 2.5 % | 2.9 % | 0.9996 | ×5.7 / ×1.7 |
| 50,000 | 6,418,782 | 0.04 % | 0 % | 0.9 % | 0.6 % | 0.3 % | 0.9994 | ×4.0 / ×0.5 |
| 138,639 (full) | 15,091,983 | 0 | 0 | 0 | 0 | 0 | 1 | ×2.5 / ×0.4 |

Caveats we know about:

* **Speed columns are machine-specific.** They were taken on the maintainer's laptop (README: Intel Core i5-10300H,
  single core); the committed `tiers.json` carries no machine field. The error columns are intrinsic to the
  circuit and drivers.
* **The error table was re-measured when inputs changed.** Adding touch input moved the 5,000-neuron retreat
  error from 7 % to 20 % and the 15,000-neuron one from 1.6 % to 5.4 %. Early on, looming alone made 2,000 neurons
  99.9 % accurate; adding retreat and steering is what pushed the default to 15,000 (commit `b243e15`).
* **Image-driven check** (`tools/fidelity.py --image`, `data/probes/fidelity_image*.csv`): with sparse, retinotopic,
  time-varying drive at 15,000 neurons the errors are GF 3.6 %, MDN 9.2 %, steering 8.9 %, against a seed-to-seed
  noise floor of the full brain of 9.5 / 7.7 / 15.4 %. So 15,000 is **indistinguishable from the full brain on the
  image path**, while 5,000 and 10,000 are clearly worse for retreat and steering (22 % / 21 % and 23 % / 39 %).
  One seed, ten scenes; the noise floor is a single comparison. **[MEASURED]**
* **Time step** (`--dt 0.1 0.5 1.0`, `data/probes/fidelity_dt.csv`): `dt` = 0.5 ms is inside noise except for steering
  (22.7 % at full brain); `dt` = 1 ms is about 1.8 times faster but grooming error jumps to 42 %. 0.1 ms is 3.4 times
  slower with no clear gain. 0.5 ms was kept. **[MEASURED]**

## 4.4 Take-off as an event, and its latency

In a real fly one or two Giant Fiber spikes start a jump, so take-off is read as an **event**: two GF spikes (both
neurons together) within a 10 ms window switch the state to `FLY`; an 80 ms smoothed rate above 15 Hz is the second
path and the exit condition. In-brain latency, `tools/latency.py` (15,000 tier, 8 seeds): **[MEASURED]**

| Expansion rate | Rate path only | With spike event |
|---|---:|---:|
| 20 /s | 16 ms | 8 ms |
| 10 /s | 22 ms | 14 ms |
| 7 /s | 24 ms | 20 ms |
| 5 /s | 44 ms | 44 ms (first spike 18 ms) |

The threshold fell from about 5 /s to about 4 /s (9 of 12 seeds at 4 /s). Caveat: the research notes found that
`tools/latency.py` passes seeds 0 to 7 and the CPU engine reseeds on every call, so the eight "independent" seeds
are shifted copies and the spread is narrower than it looks ([§10](Problems-and-Solutions#10-problems-encountered-and-what-we-did), problem 21).
