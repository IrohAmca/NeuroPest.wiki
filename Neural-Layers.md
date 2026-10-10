# Neural Layers

The brain is a stack of layers. Each layer only talks to its neighbours, which is what makes every piece testable on its own.

```mermaid
flowchart TB
    L0["<b>0 · World</b><br/>cursor position and speed · screen pixels · food odor · walls · hunger"]
    L1["<b>1 · Sensory encoding</b> (brain.py, visual.py)<br/>stimulus → Poisson spike rates on named neuron groups"]
    L2["<b>2 · Projection neurons</b><br/>LPLC2 · LC4 · LPC1 · LC10 · BM_* / JO-C/E · olfactory"]
    L3["<b>3 · Connectome</b> (engine/)<br/>FlyWire v783 LIF network, 15 k-neuron tier by default"]
    L4["<b>4 · Descending neurons</b><br/>DNp01 GF · MDN · DNa02 · DNp09 · aDN1/aDN2"]
    L5["<b>5 · Behavior state machine</b> (brain.py)<br/>FLY › RETREAT › FREEZE › GROOM › WALK / STAND"]
    L6["<b>6 · Body</b> (fly.py, render.py)<br/>heading, speed, gait, wall bounce, sprite"]
    MB["<b>Mushroom Body</b> (mushroom.py)<br/>KC → MBON, dopamine-gated plasticity → valence"]
    L0 --> L1 --> L2 --> L3 --> L4 --> L5 --> L6
    L6 -. "wall hit = punishment<br/>feeding = reward" .-> MB
    MB -. "valence biases drive" .-> L1
    L3 -. "threat / desire read-out" .-> MB
```

## Sensory → motor wiring

| Cursor / world stimulus | Sensory neurons | Motor read-out | Behavior | Reference |
|---|---|---|---|---|
| Approach speed (looming) | LPLC2 (size) + LC4 (velocity) | DNp01 (Giant Fiber) | Escape takeoff | Ache 2019; von Reyn 2017 |
| Approach speed (gentle) | LPC1 (functional surrogate) | MDN | Backward walking | Bidaye 2014 |
| Bearing and proximity | LC10a/c-2/d (ipsilateral) | DNa02 (ipsilateral) | Steering turn | Rayshubskiy et al. 2025 |
| Motility slider | Tonic current | DNp09 / P9 | Forward walking | Bidaye 2020 |
| Head hover / touch | Cephalic bristles (BM_*) + JO-C/E | DNg62 (aDN1) + DNge078 (aDN2) | Head and antenna grooming | Hampel 2015; Shiu 2024 |
| Hunger | Metabolic deficit, tonic drive | DNp09 | Hyperactivity, foraging | Krashes 2009 |
| Wall collision | Border impact | PPL1 dopaminergic cluster | Aversive conditioning | Claridge-Chang 2009 |

Synaptic weights are `sign × synapse count × 0.275 mV`, the constants of the Shiu et al. (2024) whole-brain LIF model; neurons integrate with exact exponential decay and a 1.8 ms synaptic delay.

## Motor decoding

- **Takeoff is an event, not a rate.** In the real fly one or two Giant Fiber spikes trigger a jump. Two GF spikes inside a 10 ms window (`BrainSpec.gf_event_spikes`) switch the state to `FLY` immediately; an 80 ms exponentially filtered rate acts as the exit condition.
- **Freezing is an engineered rule**, not a neuron: if looming exceeds 0.7/s without triggering escape or retreat, the fly freezes for at least 1.2 s until expansion falls under 0.3/s.
- **Escape direction** is directed away from the cursor heading (DNp02 / DNp11 encode the lateral LC4 gradient).
- **Left–right symmetrization** is available (Circuit tab): FlyWire is a single brain with real asymmetries, and symmetric mode averages left and right weights.

Measured takeoff latency on the 15 k tier (`tools/latency.py`, 8 seeds): 8 ms at 20/s expansion, 14 ms at 10/s, threshold near 4/s.

## Reduced connectome tiers

A running brain is mostly silent, so neurons that never fire under any training protocol can be dropped without changing the output. Neurons are ranked by total spike count over the training inputs (input and anchor neurons are always kept); tier *N* keeps the top *N*.

Benchmarked on an Intel Core i5-10300H, single core, dt = 0.5 ms, error against the full 138,639-neuron connectome:

| Neurons | Takeoff (GF) err. | Retreat (MDN) err. | Steering (DNa02) err. | DN correlation | Speed avg / worst |
|---:|---:|---:|---:|---:|---:|
| 2,000 | 29 % | 75 % | 98 % | 0.743 | ×65 / ×28 |
| 5,000 | 13 % | 20 % | 23 % | 0.993 | ×27 / ×7.0 |
| 10,000 | 9 % | 6 % | 10 % | 0.997 | ×20 / ×4.4 |
| **15,000 (default)** | **0.6 %** | **5.4 %** | **0.8 %** | **0.999** | **×11 / ×2.1** |
| 20,000 | 0.1 % | 0.5 % | 1.2 % | 1.000 | ×5.7 / ×1.7 |
| 50,000 | 0 % | 0 % | 0.9 % | 0.999 | ×4.0 / ×0.5 |
| 138,639 (full) | 0 % | 0 % | 0 % | 1.000 | ×2.5 / ×0.4 |

Speed columns are machine specific; `tools/fidelity.py` re-measures them for your CPU.

## Simulation engines

| Engine | Where | Notes |
|---|---|---|
| `LIFEngine` | CPU, Numba | Event-driven: cost scales with active spikes, not network size |
| `ReferenceEngine` | CPU, NumPy | Dense oracle used in unit tests |
| `WGPUEngine` | GPU, WebGPU | Vulkan / Metal / DirectX, no CUDA needed |

Real-time factor on the full connectome (higher is better):

| Input load | CPU (Numba) | GTX 1650 (Vulkan) | Intel UHD (Vulkan) |
|---|---:|---:|---:|
| 10 % retina @ 20 Hz | ×9–11 | ×12.8 | ×3.4 |
| 50 % retina @ 20 Hz | ×1.9 | ×13.7 | ×3.0 |
| 100 % retina @ 50 Hz | ×0.5 | ×9.1 | ×2.5 |
| 100 % retina @ 100 Hz | ×0.2–0.3 | ×7.0 | ×2.1 |
