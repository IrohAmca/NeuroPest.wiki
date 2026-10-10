# Pheromone and Olfaction

NeuroPest gives the fly a sense of smell with two ingredients: an invisible odor field over the desktop, and two antennae that sample it a few pixels apart (`neuropest/pheromone.py`). The fly turns toward the stronger side, which is **tropotaxis**.

```mermaid
flowchart LR
    SRC["Food sources<br/>(7 invisible Gaussians on the desktop)"] --> FLD["Odor field<br/>c(x, y)"]
    CUR["Cursor scent<br/>attract · repel · none"] --> FLD
    BRD["Border repulsion<br/>thin invisible margin"] --> FLD
    FLD --> AL["Left antenna<br/>(heading − 0.55 rad, 12 px)"]
    FLD --> AR["Right antenna<br/>(heading + 0.55 rad, 12 px)"]
    AL --> D["Δ = right − left"]
    AR --> D
    D -- "× hunger" --> ST["LC10 / DNa02 steering bias (Hz)"]
    AL --> T["mean concentration"]
    AR --> T
    T -- "× hunger" --> WK["walking drive (DNp09)"]
```

## The field

- Each source is a **Gaussian blob** with a finite cut-off at 2.5 σ, so far-away flies pay nothing.
- Sources are **invisible**: you only see the fly walking up to a spot and feeding.
- When the fly reaches a source it **eats it**: the source disappears and a new one spawns elsewhere on the screen, keeping a population of about seven.
- The cursor can be a scent source too (Pheromones & Odor tab): *attractive* (the fly follows and lands on it), *repulsive* (it runs away), or *none*.
- A thin, invisible **border repulsion** margin keeps the fly from drifting off-screen.

![Pheromones and odor tab](images/ui-pheromones.png)

*Control panel rendered offscreen with placeholder numbers.*

## From concentration to steering

1. Sample the field at both antenna tips: `al`, `ar` (attractive and repulsive components each).
2. `phero_steer = Δattract × 180 − Δrepel × 220` (Hz, positive turns right).
3. `phero_drive` is the mean attractive concentration, `phero_repel` the mean repulsive one.
4. In the brain both are multiplied by **hunger**, so a satiated fly ignores food odor.
5. Steering feeds the same ipsilateral LC10 → DNa02 pathway the cursor bearing uses, so odor and vision share one steering circuit.

## Interaction with other layers

| Situation | Result |
|---|---|
| Hungry + food odor present | Walk bias up, looming escape and retreat suppressed while approaching food |
| Reached a source | Proboscis extension, feeding (+0.35 energy), PAM reward if hungry |
| Strong repulsive scent (> 0.6) | Treated as chemical alarm: drives the Giant Fiber pathway (takeoff) |
| Learned valence ≠ 0 | Scales steering gain: toward what it learned to want, away from what it learned to fear |

## Honest limits

Real olfaction goes through ORNs, the antennal lobe and the lateral horn. Here the odor field enters the connectome through the same input groups as vision and steering. It is a behavioral model of tropotaxis, not a simulation of the olfactory pathway.
