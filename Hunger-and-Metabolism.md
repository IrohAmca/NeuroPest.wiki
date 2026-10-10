> Türkçe: [Açlık ve Metabolizma](Açlık-ve-Metabolizma)

`metabolism.py`, a counter in the GUI process. **[DESIGNED]**

| Item | Value |
|---|---|
| Energy | 0 (starved) … 1 (satiated); start 0.65, so hunger starts at 0.35 |
| Burn at rest / groom / freeze | 0.005 /s (≈ 200 s from full) |
| Burn while walking or retreating | 0.015 /s (≈ 67 s) |
| Burn in flight | 0.080 /s (≈ 12.5 s; 16 times rest) |
| Feeding | +0.35 per food source eaten |
| Rate multiplier | 0.2 to 3.0 (UI) |
| Hunger | `1 − energy`; if metabolism is off, hunger is a constant 1 ("legacy perpetual hunger") |

Time to empty is arithmetic from the constants. Real flies take days, so this is a deliberate pet-timescale
speed-up. **[INFERRED]**

**What hunger actually does** (`brain._drive`, `_learn`):

1. **Gates odor.** Effective odor drive = odor × hunger; a satiated fly ignores odor.
2. **Gates reward.** The dopamine reward to the mushroom body is `at_target × hunger` (after Krashes et al. 2009,
   **[LITERATURE]**), so a full fly learns nothing from feeding.
3. **Raises walking drive only through odor:** `walk bias + 0.65 × odor × hunger + 0.4 × learned desire`. Hunger
   itself does not make the pet walk more. The README's "starvation drives DNp09 hyperactivity" is true only in
   the presence of an odor. **[MEASURED]** (`motor-asamalari-inceleme.md`, `p_bouts.py`)
4. **Suppresses escape when odor is present** ([§8.4](Pheromone-and-Olfaction#84-the-escape-gate-and-its-footprint)), which is the biggest side effect.

Feeding: a consumed source gives +0.35 energy, a floating "+Reward" and an emerald crop glow. The tray icon
carries the hunger percentage; Feed and Starve buttons exist in the control window.

Observation from the audit: with 16-fold burn in flight and flights that overshoot food ([§10](Problems-and-Solutions#10-problems-encountered-and-what-we-did), problem 18) the pet
can spend its energy flying and starve. **[MEASURED]** (4 of 4 trials: no meal in 20 s, energy 0.00)


## Screenshot

![Behaviour page with hunger controls](images/ui-behaviour.png)

*Control panel rendered offscreen with a fake engine: the layout is real, the numbers are placeholders.*
