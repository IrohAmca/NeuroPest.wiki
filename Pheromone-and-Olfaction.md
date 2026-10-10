> Türkçe: [Feromon ve Koku](Feromon-ve-Koku)

## 8.1 What it is

`pheromone.py` is a **synthetic food-odor field**, not a pheromone model: Gaussian sources with finite cut-off,
sampled by two virtual antennae. The name is historical. **[DESIGNED]**

| Item | Value |
|---|---|
| Sources | 7 invisible food sources, random on the usable screen area (80 px margin) |
| Source shape | `strength × exp(−d² / (2 · 0.4 · R²))`, R random 190–250 px, cut at 2.5 R |
| Consumption | within 28 px × fly scale the source is eaten; a new one spawns elsewhere whenever fewer than 6 remain |
| Antennae | two sample points 12 px × scale from the body, ±0.55 rad from the heading |
| Cursor | an extra source of radius 200 px: **attract** (default), repel, or none |
| Border | an optional repulsion band of 30 px × scale, strength 0.4 |
| Steering | `phero_steer = ΔC_attract × 180 − ΔC_repel × 220` Hz, added to the **LC10** drive (`ph_r`, `ph_l`) |

## 8.2 How odor reaches the circuit

There is no olfactory pathway in the loop. The right-minus-left concentration difference is added to the
LC10 steering input, so smell steering travels the visual small-object route LC10 → AOTU → DNa02. In the animal,
odor does not go through LC10. **[DESIGNED]**, `brain.py` `_drive`. Learned valence multiplies both cursor and
odor steering and flips its sign when negative.

## 8.3 What the odor does elsewhere

* Mean concentration × hunger → walking bias, pursuit urge (long-mode flight) and mushroom-body food cue.
* Repellent concentration → retreat input (8 Hz per unit) and, above 0.6, a direct take-off drive
  (`(repel − 0.6) × 200` Hz into LPLC2/LC4).
* A pursuit urge that builds while the fly walks toward a wanted goal (odor × hunger > 0.25, not at target, no
  threat) reaching 1 injects **80 Hz into LPLC2/LC4**: "voluntary" flight reuses the Giant Fiber escape pathway.

## 8.4 The escape gate and its footprint

When odor × hunger > 0.05 the code zeroes the looming drive, the closing-speed term of the retreat drive and the
freeze input (only the alarm-odor part of retreat survives). The idea: an object at the food source is not a
predator. **[DESIGNED]** The measured footprint: **[MEASURED]**
(`p_coverage.py`, 1920 × 1040 screen, 7 sources, 200 random layouts)

| Hunger | Share of the screen where escape is disabled (mean, min–max) |
|---|---|
| 0.20 | 50 % (34–65) |
| 0.35 (start) | 59 % (38–79) |
| 0.60 | 66 % (41–88) |
| 1.00 | 71 % (43–93) |

Combined with the default cursor mode ("attract", which also sends closing speed 0), default settings made the pet
**not flee in 18 of 18 trials** at 400, 800 and 1,500 px/s, whereas with odor off all trials took off
(`p_escape_defaults.py`, 6 seeds per cell). Whether real flies suppress escape near food is unclear; the audit
found no source for "removed entirely" (**[INFERRED]**, not searched). **[OPEN]**

## 8.5 Can odor direction come from the model? A negative result

Test: full brain (138,639 neurons, individual, CPU), driving real food-odor receptor neurons ORN_DM1–DM4 (116 left,
107 right). **[MEASURED]** (`motor-asamalari-inceleme.md` §4c; scripts `p_olf*.py` in the project library)

1. **The odor system locks.** Silent without input; a 2 Hz odor on one antenna drives food PNs to about 250 Hz,
   about 9,500 neurons and 163–167 descending neurons. 2 Hz and 80 Hz look alike (intensity vanishes). A
   0.3 s pulse at 5 Hz is still active 1.5 s later (9,549 neurons): a self-sustaining loop in and beyond the antennal
   lobe. Weakening ORN output synapses 0.2–0.5 times does not help.
2. **Direction is present at PNs and the lateral horn but not in descending neurons.** PNs on the odor side fire
   12–14 % faster (248 vs 216 Hz), consistent with ORNs projecting to both sides. None of 1,299 descending types tracks
   the odor side consistently; DNa02 stays left-locked (≈55 Hz vs 0) regardless of the odor side.
3. **Adding adaptation helps partly, not the direction.** Spike-frequency adaptation (+2 mV / 300 ms) plus short-term ORN → PN depression
   leaves the lock-in. Strong adaptation (+5 mV, 1 s) ends the lock-in and gives a brief onset response
   (PN 98 Hz, fading in 200 ms) — "odor increased" can come from neurons — but still no consistent descending
   side information.

**Conclusion.** With this wiring and this neuron model, odor direction does not emerge. The wiring is not the
problem (direction reaches PNs); the neuron model lacks the mechanisms that keep the antennal lobe in balance:
adaptation, synaptic depression and inhibitory gain control (Olsen & Wilson 2008, **[LITERATURE]**). Odor
steering stays a designed input. **[OPEN]**

## 8.6 Why odor following was weak, and what fixed it in experiments

Single food 300 px away, 25 s, 6 seeds: **0 of 6 ate** from the left or right at either energy level. Causes: the
two antennae are only 12 px apart so the left-right difference is 1–3 Hz at LC10 (below what DNa02 notices); the
hunger multiplier shrinks it further (× 0.35 at start); random wander turns (±0.75 rad/s) swamp it; and the
"pursuit" flight (via GF) overshoots food by 580–775 px. Real flies at distance mostly compare concentration over
time and use wind, not two antennae (Álvarez-Salvado et al. 2018, **[LITERATURE]**). **[MEASURED]**

Experimental rules (measurement script only, repository unchanged), food from 4 directions, 6 seeds each (/24 ate):

| Change | Individual brain |
|---|---:|
| Current | 1 |
| Left-right ratio, 15 Hz | 1 |
| Left-right ratio 60 Hz, pursuit flight off | 3 |
| **Temporal rule** (wander × 0.3 while odor rises, × 1.5 while it falls) | 12 |
| Temporal rule + pursuit flight off | **24** (median 4.4–11 s) |

The rule that works is **designed** and does not pass through the connectome; it is not merged. **[OPEN]**


## Screenshot

![Pheromones and odor page](images/ui-pheromones.png)

*Control panel rendered offscreen with a fake engine: the layout is real, the numbers are placeholders.*
