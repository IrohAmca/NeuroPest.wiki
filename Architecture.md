# Architecture

NeuroPest is split into three operating-system processes so that a heavy brain simulation can never freeze the transparent overlay on your desktop.

```mermaid
flowchart LR
    subgraph GUI["GUI process (PySide6 / Qt)"]
        APP["app.py<br/>overlay · cursor · wall physics"]
        FLY["fly.py<br/>kinematics · gait"]
        MET["metabolism.py<br/>energy · hunger"]
        PHE["pheromone.py<br/>odor field · antennae"]
        CTL["control.py · tray.py<br/>control panel · tray icon"]
        REN["render.py<br/>vector fly · skins"]
    end
    subgraph SIM["Engine worker process (runner.py)"]
        BRN["brain.py<br/>stimulus → spikes<br/>spikes → behavior"]
        ENG["engine/<br/>LIF: Numba CPU · WebGPU · NumPy ref"]
        MBL["mushroom.py<br/>valence learning"]
        VIS["visual.py · vision.py<br/>retinotopic detectors"]
    end
    subgraph CAP["Capture worker (capture.py)"]
        BLT["GDI BitBlt<br/>480 × 480 grayscale"]
    end
    APP -- "stimulus slots<br/>(shared double array)" --> BRN
    PHE --> APP
    MET --> APP
    BRN -- "state + telemetry<br/>(shared array)" --> APP
    BLT -- "frame<br/>(shared memory)" --> VIS
    VIS --> BRN
    BRN <--> ENG
    BRN <--> MBL
    APP --> FLY --> REN
```

## Why separate processes

| Process | Owns | Talks to the others through |
|---|---|---|
| **GUI** | Qt event loop, transparent overlay, cursor sampling, fly physics, hunger, odor field, control panel, tray | A shared double array of input slots (latest value wins) and one for telemetry |
| **Engine worker** | Brain: stimulus encoding, LIF engine, Mushroom Body, vision drive, motor decoding | Shared arrays; paces itself to wall-clock time |
| **Capture worker** | Screen capture (only when *Screen Capture Vision* is on) | Zero-lock shared memory frame + metadata |

The worker paces itself to wall-clock time. If the circuit is too heavy for the machine it falls behind and reports `lag_ms` and `rt` (real-time factor) in the telemetry; the fly then moves in slow motion instead of the UI hanging.

## Module map

| Module | Role |
|---|---|
| `app.py` | Overlay window, per-frame loop, wall bounce, feeding, wiring GUI ↔ worker |
| `brain.py` | `BrainSpec` stimulus→rate maps, Poisson drive on named neuron groups, behavior state machine |
| `engine/` | `LIFEngine` (event-driven Numba), `ReferenceEngine` (dense NumPy oracle), `WGPUEngine` (WebGPU) |
| `flywire.py` | Connectome loader, relevance ranking, reduced tiers, symmetrization |
| `mushroom.py` | Kenyon cells → MBONs with dopamine-gated plasticity (RL layer) |
| `vision.py` / `visual.py` / `eyebuild.py` | Funnel view, retinotopic detectors, projection-neuron receptive fields |
| `capture.py` | Isolated screen capture worker |
| `metabolism.py` | Energy budget and hunger drive |
| `pheromone.py` | Odor sources, cursor scent, bilateral antennae sampling |
| `fly.py` · `render.py` · `theme.py` | Kinematics and screen-edge physics, procedural sprites and skins, dark UI theme |
| `states.py` | Behavior state constants (append, never reorder: the worker passes the *index*) |

## Behavior states and precedence

Higher states interrupt lower ones immediately; transitions have minimum durations and hysteresis to avoid jitter.

1. **FLY** (escape takeoff)
2. **RETREAT** (backward walking)
3. **FREEZE**
4. **GROOM**
5. **WALK** / **STAND**

## Circuit choices

- **Toy circuit** (146 neurons): hand-built, runs anywhere, no download.
- **FlyWire v783 tiers**: the full 138,639-neuron connectome reduced to the top *N* neurons by activity ranking. The default tier is **15,000 neurons**, which matches the full brain closely ([details](Neural-Layers#reduced-connectome-tiers)).
- **Compute**: Auto / CPU / GPU. *Auto* sends circuits of 50,000+ neurons to the GPU and keeps smaller ones on the CPU.

![Circuit and hardware settings](images/ui-circuit.png)

*The control panel, rendered offscreen with a fake engine: the numbers are placeholders, the layout is real.*
