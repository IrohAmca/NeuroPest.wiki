![NeuroPest demo](images/demo.gif)

> Türkçe: [Ana Sayfa](Ana-Sayfa)

**NeuroPest** is a desktop fly pet. Its few most important reflexes are computed by a real fruit-fly connectome (FlyWire v783, a leaky integrate-and-fire simulation); a good part of the rest is hand-written design. This wiki explains the architecture, shows the evidence behind each claim, and lists the problems we hit and what we did about them.

> **Reading rule.** NeuroPest is a *desktop pet* whose few most important reflexes are computed by a real fly
> connectome. Much of the rest is hand-written design. This document keeps the two apart on purpose, because
> the honest story is more interesting than the marketing one.

## Pages

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Processes, data flow, modules, data pipeline |
| [Neural Layers](Neural-Layers) | The layer stack, input and readout groups, the four real bridges, connectome vs design |
| [Neuron Model and Engines](Neuron-Model-and-Engines) | LIF neuron model, CPU / WebGPU engines, reduced circuits, take-off latency |
| [Behavior](Behavior) | State machine, kinematics, the left-bias story |
| [Vision](Vision) | Eye model, detectors, the negative optic-lobe result, calibration, the retreat placeholder |
| [Hunger and Metabolism](Hunger-and-Metabolism) | Energy budget, what hunger really gates |
| [Pheromone and Olfaction](Pheromone-and-Olfaction) | Odor field, antennae, the escape gate, why odor direction does not come out of the model |
| [Reinforcement Learning](Reinforcement-Learning) | Dopamine-gated associative learning on a mushroom-body layer |
| [Problems and Solutions](Problems-and-Solutions) | 28 problems with cause, fix and status, plus open questions |
| [Data and Attribution](Data-and-Attribution) | FlyWire license, citations, how to reproduce the numbers, sources |

## At a glance

1. **What it is.** A fly that lives on your Windows desktop. Its brain is a LIF simulation of the FlyWire v783
   adult *Drosophila* connectome: **138,639 neurons, 15,091,983 synaptic edges**. The default runs a **15,000-neuron
   reduced circuit** on one CPU core at about 11 times real time on average (2.1 times in the worst case) on the
   maintainer's laptop. **[MEASURED]**
2. **Only four narrow bridges are real.** The connectome computes: looming → Giant Fiber (take-off), a retreat
   input → MDN (backward walking), small-object bearing → DNa02 (turning), and head touch → aDN1/aDN2 (grooming).
   When to walk or stop, where to fly, how fast to move, freezing, hunger, odor following and learning are designed layers
   that sit at the *inputs* of those bridges. **[DESIGNED]**
3. **The reduced circuit is faithful for what we tested.** At 15,000 neurons the error against the full brain is
   0.6 % (take-off), 5.4 % (retreat), 0.8 % (steering) for group-driven protocols, and sits inside seed noise for
   image-driven scenes. **[MEASURED]**
4. **The optic lobe is not simulated.** A spiking optic lobe driven by an image showed no looming or motion
   selectivity, so two retinotopic detectors replace it and feed the projection neurons through receptive fields
   that *are* taken from the connectome. **[MEASURED] negative result**
5. **"RL" here is associative learning, not policy learning.** A dopamine-gated Kenyon-cell → MBON plasticity rule
   learns a *valence* per cue (food odor, cursor proximity, looming, touch). It is a designed rate model, with an
   opt-in mode on the real FlyWire KC/MBON/DAN/PN wiring (5,177 KCs, 96 MBONs). **[DESIGNED]**
6. **The individual connectome turns left.** One fly's wiring is asymmetric at a near-threshold node
   (AOTU041 → AOTU025), which made the pet circle left on every static desktop. We fixed the cause in the image
   path, added a left-right balanced option and a transient steering filter; circling dropped from about
   −100 °/s to −3…−10 °/s. **[MEASURED] FIXED (default brain is still "individual")**
7. **Several defaults hide the connectome's escape reflex.** With default settings (food odor on, cursor set to
   "attract") the pet did not flee a fast cursor in 18 of 18 trials. This is the largest open usability finding.
   **[MEASURED] OPEN**
8. **Smell direction does not come out of the model.** In the full brain the odor system locks into a
   self-sustaining state and direction information stops at projection neurons. Odor steering is therefore a
   designed signal injected into the steering input. **[MEASURED] OPEN**
9. **Engine reseeding trap.** The CPU engine reseeds on every `advance`, so consecutive seeds are not independent
   runs. Research probes use seeds spaced by 1,000,003. **[MEASURED] OPEN (documented)**

## How to read the evidence tags

Every non-obvious statement below is tagged.

| Tag | Meaning |
|---|---|
| **[CONNECTOME]** | The behaviour comes out of spikes in the FlyWire leaky integrate-and-fire (LIF) network. No rule is written for it. |
| **[MEASURED]** | A number produced by a tool or test in the repository, or by a project research script. Source and conditions are given. |
| **[DESIGNED]** | A hand-written rule, constant or layer. Nothing in the connectome says it. |
| **[PLACEHOLDER]** | A functional stand-in that is explicitly *not* a biological claim (for example LPC1 driving the backward-walking neuron). |
| **[LITERATURE]** | A statement attributed to a published study, as cited by the repository (`REFERENCES.md`, code comments) or by the project notes. We did not re-verify the papers for this document. |
| **[INFERRED]** | Our reading of the evidence, or something we did not test. |
| **FIXED / MITIGATED / OPEN** | Status of a problem at commit `94a2925`. |

**Where the evidence comes from.** Three streams, in decreasing order of checkability:

1. **Repository at `94a2925`**: code, tests (176 test functions in 19 files, counted by `def test_`), committed data
   tables (`data/probes/*.csv`, `data/circuits/tiers.json`) and the small circuit files (`eye.npz`, `field.npz`,
   `mushroom_flywire.npz`). Anyone can check these.
2. **Repository tools**: `tools/*.py` regenerate the tables above from the raw FlyWire files.
3. **Project research notes** (kept in the project library, not in the repository): `davranis-arastirmasi.md`
   (2026-10-04, left bias and inconsistent reactions), `agy-kontrol-741f35a.md` (2026-10-04, audit of commit `741f35a`),
   `inceleme-rapor.md` (2026-10-03, PR review), `motor-asamalari-inceleme.md` (2026-10-07, motor stages and odor).
   These are working notes, not peer-reviewed. Their numbers come from small seed counts (2 to 16, once 48) and show
   direction and size of effects, not exact rates. We cite them as **[MEASURED]** with that caveat and name the note.

## About this document

| | |
|---|---|
| **Code described** | `main` at commit `94a2925` (v0.5.2, 2026-10-08) |
| **Compiled** | 2026-10-10 from the repository, its git history, the committed probe tables and the project's earlier research notes |
| **Scope** | Architecture, layer connections, simulation engine, vision, hunger, odor, learning, the problems we hit and what we did about them, and what is still open |
| **Audience** | Readers of the project site. Written to be quoted: every claim carries an evidence tag and a source |

[Source code](https://github.com/IrohAmca/NeuroPest) · [Releases](https://github.com/IrohAmca/NeuroPest/releases) · [References](https://github.com/IrohAmca/NeuroPest/blob/main/REFERENCES.md)
