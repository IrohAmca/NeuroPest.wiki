> Türkçe: [Davranış](Davranış)

## 5.1 State machine

Six states, in priority order: `FLY` > `RETREAT` > `FREEZE` > `GROOM` > `WALK` / `STAND`. A higher state
interrupts a lower one at once; leaving a state needs its hysteresis and minimum duration. **[DESIGNED]**

| Transition | Rule |
|---|---|
| Enter FLY | 2 GF spikes in 10 ms, or smoothed GF > 15 Hz |
| Leave FLY | after ≥ 180 ms (a literal in `brain.py`, so `BrainSpec.min_fly_ms = 300` is unused): at target, or GF < 3 Hz and alarm odor < 0.25 and looming < 0.3 and pursuit urge ≤ 0.2; hard stop after 4.5 s |
| Enter / leave RETREAT | MDN > 5 Hz on, < 2 Hz off, minimum 400 ms |
| Enter / leave FREEZE | smoothed expansion > 0.7 /s (and no retreat or take-off); leave below 0.3 /s after at least 1.2 s |
| Enter / leave GROOM | aDN1/aDN2 mean > 8 Hz on, < 3 Hz off, minimum 800 ms |
| WALK / STAND | 400 ms smoothed DNp09 rate: walk above 3.5 Hz (and 1.2 × REST), stop below 2.0 Hz; minimum 600 ms |

**Freezing is a designed rule, not a circuit readout**: the model has no neuron that stops the fly. It reproduces
"weak looming makes a walking fly stop" (most walking flies freeze to a loom and few jump, Zacarias et al. 2018,
**[LITERATURE]**). It does not reproduce the speed-dependence of that choice.

**Grooming sits below retreat** since commit `4f6d47a`; before that a touched fly never walked backwards.
A *moving* cursor over the head (about 60 px/s) retreats the fly; a still hover grooms it, and touch keeps
suppressing the Giant Fiber. Touch grooming is **off by default** (`Preferences.touch_groom_enabled = False`), so
most users never see this bridge unless they tick "Groom on Cursor Touch". The touch radius is 14 px × fly scale
around the body centre, because the overlay is click-through and there is no real contact. **[MEASURED]**

## 5.2 Kinematics

| State | Speed | Turning |
|---|---|---|
| Walk | +70 px/s | random wander (±0.75 rad/s, 0.3–1.2 s segments) attenuated by active steering, plus `steer_eff × 0.02` rad/s per Hz |
| Retreat | −45 px/s | keeps facing the stimulus: `steer_eff × 0.02` |
| Fly | 420 px/s | `steer_eff × 0.03` rad/s per Hz only; no flee-direction rule ([§10](Problems-and-Solutions#10-problems-encountered-and-what-we-did), problem 17) |
| Stand | 0 | turn in place when \|steer\| > 0.8 Hz |
| Groom, Freeze | 0 | none |

`steer_eff = steer − α · EMA(steer, 0.4 s)`: a transient filter modelled on the biphasic response of DNa02
(Rayshubskiy et al. 2025, **[LITERATURE]**). α is 0.4 (it was 0.8 at `741f35a`; see problem 14).

Wall physics (`fly.py`): the fly keeps a 24 px margin from the edge of the available area, reflects its heading
elastically, with a minimum inward component so it cannot graze along an edge; portals join adjacent monitors.
Each impact sets a one-frame `hit_wall` flag ([§9.5](Reinforcement-Learning#95-how-valence-changes-behaviour)).

## 5.3 The left bias: finding, cause, fixes

**Symptom.** With the screen-capture eye on, the pet walked in a tight left circle (about −100 °/s, radius
≈ 40 px) on any static desktop. **[MEASURED]** (`davranis-arastirmasi.md` §1.1, closed loop, 60 s runs)

**Cause, found in the full brain.** The main excitatory interneuron from LC10 to DNa02, **AOTU025**, receives
essentially the same LC10 excitation on both sides (≈13.9 k vs 13.5 k mV/s) but the right one gets 1.56 times more
feed-forward inhibition from **AOTU041** (297 vs 190 synapses). Driving one LC10 side at 15.7 Hz: left LC10 →
left DNa02 **68 Hz**, right LC10 → right DNa02 **27 Hz**; the left AOTU025 fires at 30 Hz, the right at 0 Hz.
With both sides driven, AOTU019 inhibits the opposite DNa02 more strongly from the left (216 vs 121 synapses) and
the circuit locks left (52 vs 12 Hz at 20 Hz each). Total two-hop excitatory weight is nearly equal
(932 k vs 922 k units): the asymmetry sits in the inhibition at a near-threshold node, which the LIF threshold
turns into all-or-nothing. **[MEASURED]**; the committed mirror test
(`data/probes/steer_symmetry.csv`) shows 83 Hz vs 20.5 Hz at 18 Hz drive and 184 vs 76.5 Hz at 75 Hz.

**Is it biology?** FlyWire is *one* fly. Individual animals do have handedness, so a small asymmetry is plausible
(Buchanan et al. 2015; Linneweber et al. 2020, **[LITERATURE]**). The *size* comes from the model: 0 Hz baseline
and a hard threshold turn a 1.5-fold difference into "one side on, one off". A pet that circles at 100 °/s on every
static scene is not a realistic "left-handed fly". **[INFERRED]**

**Fixes (all at commit `741f35a`):**

| Fix | What | Effect |
|---|---|---|
| **A1** small-object channel made temporal | The LC10-like detector used to respond to static centre-surround contrast (every icon and text line). It now uses frame-to-frame change and a 3 s habituation. | Static desktop: −100…−103 °/s → −3…−10 °/s; the remaining value is scripted wandering and wall pushes, not the brain. |
| **A2** left-right symmetric connectome option | Scale each (pre type, post type, same/opposite side, sign) group so its left and right copies equal their mean; clip 0.2 to 5; no edges added or removed. | Single-side LC10 at 15.7 Hz → DNa02 left/right 68/27 Hz becomes 36/44 Hz. **84 % of edges** (12.6 M of 15.1 M) change. Take-off barely moves (GF 69.5 → 68.5 Hz full brain, 69.5 → 65.5 Hz at 15 k) but retreat responds differently (MDN 11.5 → 14.8 Hz full brain, 10.2 → 18.0 Hz at 15 k). |
| **A3** transient steering filter | `steer_eff = steer − α·EMA(steer)` ([§5.2](Behavior#52-kinematics)). | Realism; hides rather than removes the asymmetry. Side effect: stationary-cursor visits fell (problem 14). |

The default stays **"individual"**: it is the more faithful connectome, and A1 already ended the circling.
The control window notes that the individual brain turns left more readily (commit `3411da5`). These numbers were
taken at `741f35a`; the later commit `5c2221e` changed the scaling and sign handling and was not re-measured.
`fidelity.py` was **not** re-run for the symmetric tiers, and the MDN response of the 15 k symmetric tier is 22 %
higher than that of the full symmetric brain. **[MEASURED] [OPEN]**


## Screenshot

![Behaviour page](images/ui-behaviour.png)

*Control panel rendered offscreen with a fake engine: the layout is real, the numbers are placeholders.*
