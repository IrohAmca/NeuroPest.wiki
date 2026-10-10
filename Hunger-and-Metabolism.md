# Hunger and Metabolism

The fly has an internal energy reserve (`neuropest/metabolism.py`). It is the one piece of state that is *not* a neuron: it lives in the GUI process and is sent to the brain as a single number, the hunger drive in [0, 1].

```mermaid
flowchart LR
    ST["Behavior state<br/>(stand · groom · walk · retreat · fly)"] -- "burn rate" --> EN["Energy 1.0 → 0.0"]
    FD["Feeding on an odor source<br/>+0.35 energy"] --> EN
    EN -- "hunger = 1 − energy" --> HG{"Hunger gate"}
    HG --> OLF["Odor sensitivity<br/>(drive and steering × hunger)"]
    HG --> WALK["DNp09 walking bias<br/>→ foraging"]
    HG --> RW["PAM reward<br/>(learning only when hungry)"]
```

## Energy budget

| State | Burn per second | Time to empty from full | Note |
|---|---:|---|---|
| Stand / groom | 0.005 | ≈ 200 s | Basal rate |
| Walk / retreat | 0.015 | ≈ 65 s | 3× basal |
| Fly | 0.080 | ≈ 12.5 s | **16× basal**: escape is expensive |
| Feeding | +0.35 per source | | Capped at 1.0 |

A speed multiplier (0.2× to 3.0×) in the control panel scales all burn rates.

## What hunger changes

| Layer | Satiated | Hungry |
|---|---|---|
| Olfaction | Food odor is ignored (drive × hunger = 0) | Odor pulls the fly: attraction and tropotaxis steering scale with hunger |
| Locomotion | Rests, grooms | Extra tonic drive into DNp09 → hyperactivity and foraging |
| Threat response | Normal looming escape and retreat | Food odor suppresses looming escape and retreat while the fly is chasing food |
| Learning | Feeding does not reinforce | Feeding triggers PAM reward (Krashes et al. 2009) |
| Display | Calm | Proboscis extension, emerald crop glow and floating "+Reward" on feeding |

The live hunger percentage is also shown in the tray tooltip, and the control panel has instant **Feed** and **Starve** buttons for experiments.

![Behaviour tab](images/ui-behaviour.png)

*Control panel rendered offscreen with placeholder numbers.*

## Design notes

- With metabolism switched off the module reports a constant hunger of 1.0, which is the original always-foraging behavior.
- The energy model is intentionally simple and slow (minutes, not seconds), so the pet stays alive on a desktop without constant feeding.
- Flight is deliberately costly (16× basal): repeated escapes drain the reserve quickly.
