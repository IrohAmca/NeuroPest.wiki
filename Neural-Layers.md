> Türkçe: [Katmanlar](Katmanlar)

## 3.1 The layer cake

| Layer | What happens | Nature |
|---|---|---|
| **L0 World** | Cursor position and speed, screen pixels, odor field, monitor edges, energy store | environment |
| **L1 Sensory encoding** | World quantities → Poisson spike rates (or forced rates from image detectors) on *named neuron groups* | **[DESIGNED]** gains and caps |
| **L2 Connectome** | LIF spiking network, FlyWire v783 wiring, signed weight = sign × synapse count × 0.275 mV | **[CONNECTOME]** |
| **L3 Readout** | Spike counts of anchor descending neurons → 80 ms exponentially smoothed rates; GF spikes also kept as a 10 ms event window | **[DESIGNED]** thresholds |
| **L4 Decision** | Priority state machine with hysteresis and minimum dwell times | **[DESIGNED]** |
| **L5 Body** | Speed per state, turning from DNa02 difference, wall physics | **[DESIGNED]** |
| **L6 Modulators** | Mushroom-body valence, defensive arousal, hunger gates, V_motor readout | **[DESIGNED]** |

L6 never writes motor commands directly. It scales or gates the *inputs* of L1 (skittishness, walking drive,
steering gain and sign), which is why the "bridges" below remain connectome-computed.

## 3.2 Input groups (L1 → L2)

Groups are built in `flywire.make_groups` from the annotation table. Counts are cell counts in the full connectome
from the committed probe tables.

| Group | FlyWire cells | n | Drive (cursor mode, `FLYWIRE` spec) |
|---|---|---:|---|
| `LOOM` | LPLC2 ∪ LC4 | 210 + 104 | `min(150, 3.0 × expansion)` Hz, where expansion = closing speed / max(distance, 30 px) × skittishness |
| `RETREAT_IN` | LPC1 **[PLACEHOLDER]** | 164 | `min(20, 8.0 × expansion + 8 × alarm odor)` Hz; a wall bump forces 16 Hz × bump |
| `LC10_L`, `LC10_R` | LC10a, LC10c-2, LC10d by side | 263 / 260 | `20 Hz × (1 − distance/700 px)` split by `sin(bearing)`, × \|valence gain\|, plus odor steering |
| `TOUCH_L`, `TOUCH_R` | head bristles `BM_*` (taste excluded) + Johnston's organ C/E | by side | `120 Hz × touch` on the side of the bearing |
| `WALK` current | DNp09 (P9) | 4 | Poisson current events, `650 Hz × walk bias` of 3 mV each |

In image mode the first three groups are driven by detector outputs instead ([§6](Vision)).

## 3.3 Readout groups (L2 → L3)

| Name | Cells | Used for |
|---|---|---|
| `GF` | DNp01, the Giant Fiber (2 neurons) | take-off |
| `MDN` | MDN, the "moonwalker" | backward walking |
| `DNa02_L/R` | DNa02 (one neuron per side) | steering: `steer = DNa02_R − DNa02_L` |
| `WALK` | DNp09 (P9, 4 neurons) | walking decision, 400 ms smoothed |
| `GROOM` | DNg62 (aDN1), DNge078 (aDN2) | grooming |
| `DNa01_L/R` | DNa01 | ranking anchor only; **never fires in any test** |

## 3.4 The four bridges

```mermaid
flowchart LR
  LOOM["LPLC2 + LC4<br/>looming size + speed"] --> GF["DNp01 Giant Fiber"] --> FLY["take-off"]
  LPC1["LPC1<br/>placeholder retreat input"] --> MDN --> RET["backward walk"]
  LPC1 -. suppresses .-> GF
  LC10["LC10a / c-2 / d<br/>same side"] --> AOTU["AOTU025 (excites)<br/>AOTU019 (inhibits other side)"] --> DNA["DNa02"] --> TURN["turn"]
  TOUCH["head bristles +<br/>Johnston's organ C/E"] --> AD["aDN1 / aDN2"] --> GRM["groom"]
  TOUCH -. suppresses .-> GF
```

Which input drives which output was **read from the model**, not assumed from the literature
(`tools/probe_inputs.py`, `probe_side.py`, `probe_combo.py`, `probe_touch.py`). Response curves at the 15,000-neuron
tier, from the measurements quoted in `brain.py`: **[MEASURED]**

| Bridge | Input rate → output rate |
|---|---|
| LPLC2 + LC4 → GF | 6 Hz → 15 Hz · 20 Hz → 63 Hz · 80 Hz → 200 Hz |
| LPC1 → MDN | up to 12 Hz → about 0 · 20 Hz → 15 Hz · 30 Hz → 26 Hz |
| LC10 (one side) → same-side DNa02 | 10 Hz → 24 Hz · 20 Hz → 79 Hz (see [§5.3](Behavior#53-the-left-bias-finding-cause-fixes): the two sides are not equal) |
| LPC1 → GF (suppression) | at 20 Hz of LPC1, take-off needs 20 Hz or more of LPLC2/LC4 |
| Touch → aDN1/aDN2 | 25 Hz → about 0 · 50 Hz → about 5 Hz · 100 Hz → 25–40 Hz; also suppresses GF |

Consequence: retreat input saturates at 20 Hz, so **retreat starts from roughly 2 /s of expansion and take-off
wins only when looming is strong (reliably from about 7 /s; the spike-event path starts to fire near 4 /s)**.

## 3.5 What is connectome and what is design

Assessment at `94a2925`, extending the motor-stage review of 2026-10-07. **B** = computed by spikes,
**D** = hand-written, **M** = mixed (design input, connectome propagation).

| Action | Input | In the circuit | Decision / readout | Body |
|---|---|---|---|---|
| Start walking | **D** constant Poisson current into DNp09 × "Motility", plus odor and learned desire | **B** only adds fluctuation | **D** 400 ms mean, 3.5 / 2.0 Hz hysteresis, 600 ms dwell | **D** 70 px/s |
| Stop | none: no stop neuron in the model | none | **D** | speed 0 |
| Turn | **M** cursor bearing and odor difference into LC10 | **B** LC10 → AOTU025/AOTU019 → DNa02 | **B** `R − L` | **D** 0.02 rad/s per Hz, transient filter, random wander |
| Random wander | none | none (no spontaneous activity in the model) | none | **D** random numbers |
| Backward walk | **D** expansion × 8 Hz into LPC1 **[PLACEHOLDER]**; wall bumps | **B** LPC1 → MDN | **D** MDN > 5 Hz on, < 2 Hz off | **D** −45 px/s |
| Freeze | **D** looming expansion | not read from the circuit | **D** smoothed expansion > 0.7 /s | speed 0 |
| Take-off (escape) | **D** expansion × 3 Hz into LPLC2/LC4 | **B** → GF | **B + D** 2 GF spikes in 10 ms, or rate > 15 Hz | **D** 420 px/s |
| Take-off (food, "long mode") | **D** pursuit urge ≥ 1 injects 80 Hz into LPLC2/LC4 | **B** same GF path | **D** | **D** |
| Flight direction | **M** LC10 drive | **B** DNa02 | **B** | **D** 0.03 rad/s per Hz |
| Landing | none | none | **D** ≥ 180 ms and GF < 3 Hz and looming < 0.3, or 4.5 s fatigue | |
| Groom | **D** cursor on the fly → 120 Hz into head touch cells | **B** → aDN1/aDN2 | **D** > 8 Hz, 800 ms | speed 0 |
| Odor following | **D** antenna difference × 180 Hz into LC10 | **B** LC10 → DNa02 | **B** | as above |
| Hunger | **D** energy counter | none | **D** odor and reward multiplier | |
| Learning | **D** cues | **D** rate model (or real MB wiring) | **D** valence −1…+1 | via skittishness, walk drive, steering gain |
