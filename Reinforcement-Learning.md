> Türkçe: [Pekiştirmeli Öğrenme](Pekiştirmeli-Öğrenme)

## 9.1 What kind of learning this is

It is **associative (classical) conditioning with dopamine-gated plasticity** after the fly mushroom body, not
policy or value learning: there is no action selection loop being optimised. The state the fly acts on is a single
scalar **valence** per currently present cue pattern. Everything here is a **designed layer on top of the
spiking connectome**: the FlyWire LIF has no plasticity or neuromodulation (`engine/params.py`). **[DESIGNED]**

```mermaid
flowchart LR
  subgraph Cues["Cues, each 0 to 1"]
    c1["food odor x hunger"]
    c2["alarm odor"]
    c3["cursor near"]
    c4["looming"]
    c5["touch"]
  end
  Cues --> PN["PN groups<br/>4 levels per cue"] --> KC["Kenyon cells<br/>top 5 percent fire (APL)"]
  KC -->|"KC to MBON weights"| MBON["approach pool<br/>minus avoidance pool"] --> V["valence -1 to +1"]
  PAM["PAM = reward<br/>feeding x hunger"] -->|"depresses avoidance side"| KC
  PPL["PPL1 = punishment<br/>GF, MDN, touch, wall"] -->|"depresses approach side"| KC
  V -->|"prediction subtracted"| PAM
  V --> BEH["skittishness, walk drive,<br/>steering gain and sign"]
```

## 9.2 Two wirings of the same layer

| | Random model (default) | Real FlyWire model (opt-in `NEUROPEST_MB=flywire`) |
|---|---|---|
| Kenyon cells | 2,000, each reads 6 random PN levels | **5,177** (both hemispheres) from `mushroom_flywire.npz` |
| Output | two MBON pools (approach / avoidance) | **96 MBONs, 35 types**; sign from literature where known, else derived from dopamine coupling |
| PN → KC | random weights 0.5–1.5 | **24,501** real PN → KC synapse-count pairs (426 PNs) |
| Dopamine | PAM / PPL1 scalar | **331 DANs (307 PAM, 16 PPL1)**; per-MBON coupling from DAN → MBON synapses (1,045 pairs) |
| Cue → PN identity | arbitrary levels | **assumed**: food = DM1/DM2/DM3/DM4 PNs; alarm = DA2/DL5/V; cursor = aMe12, MTe32, MTe30, LTe25, MTe40; looming = aMe26, LTe72, MTe37; touch has no PN route |
| Sparse code (APL) | top 5 % | top 5 % (APL → KC counts stored but unused) |
| Memory file | `fly_memory.npz` | `fly_memory_flywire.npz`, versioned, signature-checked, only learned KC rows saved |

Real in the real-wiring mode: the cells, KC → MBON and PN → KC synapse counts, and DAN → MBON coupling. **Assumed**:
which PN type stands for which cue, the sign of MBONs without a literature value (kept in `mbon_sign_src`),
the readout, the rates, trace and forgetting. MBON → DAN feedback and KC → KC loops are not modelled.

## 9.3 Learning rule

`mushroom.py`, parameters in `MBParams`. **[DESIGNED]**

| Mechanism | Rule / value |
|---|---|
| Sparse code | PN groups with Gaussian tuning (σ 0.2) over cue level; the top 5 % most driven KCs fire |
| Eligibility trace | KC trace, τ = 2 s: a cue slightly before reinforcement still pairs |
| Depression | reward depresses the avoidance MBON's KC synapses, punishment the approach MBON's; rate `η = 0.8 /s` × dopamine × trace × remaining weight |
| Prediction error | dopamine = reinforcement − 0.8 × the valence the cue already has: a learned cue stops teaching (blocking, saturation) |
| Extinction | a predicted reinforcement that does not come recovers the memory at 0.05 /s |
| Forgetting | all weights relax to naive with τ = 1,800 s |
| Output | valence = approach − avoidance, −1…+1; a naive fly has 0 for every cue, so behaviour is unchanged |
| Step | every 50 ms |
| Persistence | saved every 60 s when changed and on exit; "Forget" resets |

## 9.4 Where reinforcement comes from

| Signal | Source in `brain._learn` |
|---|---|
| **Reward (PAM)** | at a food source (or the cursor in attract mode) × hunger; held with 0.8 s decay |
| **Punishment (PPL1)** | `max(GF / 30 Hz, MDN / 15 Hz)`, 1.0 on a GF spike event, held off during food odor or pursuit; **plus wall impacts** |
| Injection hooks | `Runner.inject_reward`, `inject_punish`, `inject_cue_food`, `inject_cue_near` for the training sandbox |

## 9.5 How valence changes behaviour

| Effect | Formula |
|---|---|
| Skittishness | × `(1 + 0.8 × fear)`, fear = max(0, −valence); also × `(1 + 0.5 × arousal)` |
| Walking drive | `+ 0.4 × desire`, desire = max(0, valence) |
| Steering | gain `clip(1 + 1.5 v, −1, 2.5)`; a negative gain **swaps the driven sides** (aversion turns away) |
| Pursuit urge | `pull × (1 + desire)` |
| V_motor readout | `threat + desire + pursuit urge` and a stand / walk / fly-short / fly-long "gear", for display |

**Defensive arousal** is a separate slow state (τ = 30 s): +0.5 on take-off, +0.05 on retreat, +0.02 on freeze;
it raises skittishness by up to 50 % and walking drive by up to 30 %, after Gibson et al. 2015 (**[LITERATURE]**).
Measured: for an approach just at threshold (3.83 /s, 48 seeds) take-off probability went 28/48 → **47/48** within
5 s of a first flight, and 42/48 after 20 s. **[MEASURED]**

## 9.6 Visual cues and the viewer

With vision on, the cursor and looming cues are not built from numbers. The visual PNs that reach Kenyon cells are
driven by the same detectors through their own connectome receptive fields (`VisionDrive.mb_cue`). Most of those
cells are not in the 15 k tier, so their spikes are not forced in the engine: only the cue level is computed.
(Assumed: the cursor group behaves like LC10, the looming group like LC4.) A live 3D viewer (`mb_view3d.py`)
shows Kenyon cells, MBONs, PAM/PPL1 activity, sparse firing and valence over a brain wireframe. **[DESIGNED]**

## 9.7 What the audit found about learning

1. **Punishment is partly self-referential.** PPL1 is fed by the fly's *own* escape response (GF / MDN rate). A strong
   escape therefore teaches strong fear; in real conditioning the punishment is an external noxious stimulus.
2. **Wall impacts teach fear of the cursor.** In 90 s at default wall pain, 12–16 impacts produced no backward
   steps, but the learned value for a nearby cursor fell to **−0.41 / −0.42**; with wall pain 0 it stayed 0.
   The README claims this trains the fly to avoid borders; what it measurably does is bind pain to *whichever cue is
   present*. Biologically, flies prefer edges (thigmotaxis) and contact is not nociception. **[MEASURED] OPEN**
3. **Default cursor = food.** In attract mode the fly "feeds" on the cursor every 3 s, which writes PAM reward to
   the cursor cue; steering gain toward it can reach 2.5 times. The default pet is a cursor-chaser, not a
   cursor-avoider. **[MEASURED] OPEN** (owner decision pending: "should the default be startled or chasing?")
4. **MBON → behaviour links are designed.** Real MBONs reach premotor regions (LAL, central complex); that mapping is
   not built and the code says so.

Test coverage: `tests/test_mushroom.py` (17), `test_mushroom_flywire.py` (19, on a tiny fake dataset),
`test_mb_vision.py` (6), `test_metabolism.py` (5), `test_pheromone.py` (9).


## Screenshots

![Learning and memory page](images/ui-learning.png)

*Control panel rendered offscreen with a fake engine: the layout is real, the numbers are placeholders.*

![3D mushroom body, anatomy mode](images/mushroom-body-3d-anatomy.png)

*The built-in 3D viewer in anatomy mode: Kenyon cells, MBON terminals and dopamine clusters from the FlyWire data.*

![3D mushroom body, valence mode](images/mushroom-body-3d-valence.png)

*Valence mode, drawn with synthetic illustrative KC weights. This is not a trained memory.*
