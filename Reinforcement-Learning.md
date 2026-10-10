# Reinforcement Learning

The FlyWire circuit has **no plasticity and no neuromodulation**, so learning cannot come out of the connectome itself. NeuroPest adds it as a small, deliberately designed layer with the structure of the fly Mushroom Body (`neuropest/mushroom.py`). Only its output, a *valence* between −1 and +1, is handed back to the brain.

```mermaid
flowchart LR
    CUE["Cues<br/>food odor · cursor near · looming · touch"] --> PN["Projection neurons"]
    PN -- "~6 random PNs per KC" --> KC["Kenyon cells<br/>sparse code (APL keeps top few %)"]
    KC -- "plastic synapses" --> APP["Approach MBON"]
    KC -- "plastic synapses" --> AV["Avoidance MBON"]
    APP --> VAL(("valence<br/>= approach − avoidance"))
    AV --> VAL
    REW["Reward (PAM)<br/>feeding while hungry"] -- "depresses KC→avoid" --> AV
    PUN["Punishment (PPL1)<br/>wall hit · threat"] -- "depresses KC→approach" --> APP
    VAL -- "prediction error:<br/>reinforcement − valence" --> REW
    VAL --> BRAIN["Brain drive<br/>walk bias · steering sign · skittishness"]
```

## How it learns

| Mechanism | What it does | Source |
|---|---|---|
| **Sparse coding** | A global inhibitory unit (APL) keeps only the top few percent of Kenyon cells active, so each cue gets its own code | Turner 2008; Caron 2013 |
| **Three-factor plasticity** | A dopamine neuron depresses KC→MBON synapses only for KCs that were active shortly before (eligibility trace) | Aso 2014; Hige 2015 |
| **Opposite compartments** | Reward (PAM) depresses the avoidance MBON, punishment (PPL1) the approach MBON | Aso 2014 |
| **Prediction error** | The dopamine signal is *reinforcement minus the valence the cue already has*; a fully anticipated outcome teaches nothing (blocking, saturation) | MBON → DAN feedback role |
| **Extinction** | An expected reinforcement that does not arrive actively undoes the memory (`eta_ext`), on top of slow forgetting | |
| **Hunger gating** | Reward is gated by hunger: a satiated fly does not learn from food | Krashes 2009 |

## What valence does

| Valence | Effect |
|---|---|
| **V > 0** (desire) | More forward-walking drive and attraction toward the cue |
| **V < 0** (fear) | Higher skittishness, steering away from the cue, defensive takeoff |
| **V = 0** (naive) | Behavior is unchanged: a fly with no experience acts exactly like the plain connectome |

## Two wiring modes

- **Random (default):** about 2,000 Kenyon cells with random PN wiring, which is what the calyx looks like in the connectome. One 50 ms step costs tens of microseconds.
- **Real FlyWire wiring (opt-in, `NEUROPEST_MB=flywire`):** 5,177 Kenyon cells, 96 MBONs (35 types), and the real PAM / PPL1 innervation, built by `tools/build_mushroom.py`.

When vision is active, the visual projection neurons that actually reach the Kenyon cells (aMe12, MTe32, MTe30, LTe25, MTe40 for the cursor; aMe26, LTe72, MTe37 for looming) are driven from the same retinotopic detectors through their connectome receptive fields. What these cells encode is poorly known, so this mapping is an explicit assumption.

## Memory and tools

- Learned weights persist between launches in `data/memory/fly_memory.npz` (`fly_memory_flywire.npz` in FlyWire mode).
- The **Learning & Memory** tab lets you inject reward / punishment, play a food or cursor cue, watch valence, and *Reset Memory (Amnesia)*.

![Learning and memory tab](images/ui-learning.png)

*Control panel rendered offscreen with placeholder numbers.*

## 3D Mushroom Body view

The built-in 3D viewer places the real cells of the FlyWire Mushroom Body (Kenyon cell somas and axon tracts, MBON terminals, dopamine clusters) in space and colors them by learned valence, plasticity, anatomy or live activity.

![3D Mushroom Body, anatomy mode](images/mushroom-body-3d-anatomy.png)

![3D Mushroom Body, valence mode with illustrative weights](images/mushroom-body-3d-valence.png)

*Valence mode shown with synthetic, illustrative KC weights, not a trained memory.*

## Not modelled (yet)

KC→KC loops and second-order conditioning; separate time scales per compartment.
