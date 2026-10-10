# Data and Attribution

## What is in the repository, what is not

| Item | In git? | How you get it |
|---|---|---|
| NeuroPest code | Yes | [github.com/IrohAmca/NeuroPest](https://github.com/IrohAmca/NeuroPest) |
| Raw FlyWire files (`data/raw/`) | **No** | Downloaded from the sources below |
| Built circuits (`flywire_v783.npz`, tiers) | **No** | Built locally (`tools/build_flywire.py`) or via the first-launch setup dialog / `uv run neuropest-download` |
| Small derived files (eye model, Mushroom Body) | Partly | `tools/build_eye.py`, `tools/build_mushroom.py` |
| This wiki | Separate repository | Contains only text and screenshots, **no connectome data** |

## Sources

| File | Source | Size |
|---|---|---|
| `Connectivity_783.parquet` | [philshiu/Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model) | 100.8 MB |
| `Completeness_783.csv` | same repository | 3.3 MB |
| `Supplemental_file1_neuron_annotations.tsv` | [flyconnectome/flywire_annotations](https://github.com/flyconnectome/flywire_annotations) (`supplemental_files/`) | 31.7 MB |

The README lists the git blob SHA-1 of each file so a download can be verified with `git hash-object`.

## Licenses

- **NeuroPest code:** [PolyForm Noncommercial License 1.0.0](https://github.com/IrohAmca/NeuroPest/blob/main/LICENSE).
- **FlyWire connectome data:** **CC BY-NC 4.0**. Attribution is required and use is non-commercial only; see [flywire.ai/guidelines](https://flywire.ai/guidelines). Commercial use needs permission from FlyWire.
- **Upstream LIF model:** Shiu et al. (2024), MIT license.
- **Qt / PySide6:** LGPLv3.

NeuroPest is distributed for non-commercial research and educational use.

## Please cite

- Dorkenwald S. *et al.* (2024). Neuronal wiring diagram of an adult brain. *Nature* 634:124–138. [doi:10.1038/s41586-024-07558-y](https://doi.org/10.1038/s41586-024-07558-y)
- Schlegel P. *et al.* (2024). Whole-brain annotation and multi-connectome cell typing of *Drosophila*. *Nature* 634:139–152. [doi:10.1038/s41586-024-07686-5](https://doi.org/10.1038/s41586-024-07686-5)
- Shiu P. K. *et al.* (2024). A *Drosophila* computational brain model reveals sensorimotor processing. *Nature* 634:210–219. [doi:10.1038/s41586-024-07763-9](https://doi.org/10.1038/s41586-024-07763-9)

Behavioral and circuit mappings:

| Topic | Reference |
|---|---|
| MDN backward walking | Bidaye *et al.* 2014, *Science* 344:97–101 |
| DNp09 forward walking drive | Bidaye *et al.* 2020, *Neuron* 108:694–707 |
| DNa02 steering | Rayshubskiy *et al.* 2025, *eLife* 14:RP103565 |
| Mushroom Body architecture and MBON valence | Aso *et al.* 2014, *eLife* 3:e04577 |
| Dopamine-dependent plasticity | Hige *et al.* 2015, *Neuron* 88:985–998 |
| Hunger gating of dopamine memory | Krashes *et al.* 2009, *Cell* 139:416–427 |

The complete bibliography with BibTeX is in [REFERENCES.md](https://github.com/IrohAmca/NeuroPest/blob/main/REFERENCES.md); citation metadata for the software is in [CITATION.cff](https://github.com/IrohAmca/NeuroPest/blob/main/CITATION.cff).

<!-- generated-from-findings -->

## 12. Reproducing the numbers

```bash
uv sync
uv run neuropest-download                          # connectome (~135 MB) and builds
uv run python tools/fidelity.py                    # tiers.json (≈5 min)
uv run python tools/fidelity.py 5000 15000 30000 --dt 0.1 0.5 1.0   # time-step study
uv run python tools/fidelity.py --image            # image-driven check
uv run python tools/probe_retreat.py               # which VPN types drive MDN
uv run python tools/probe_escape.py                # DNp02/DNp11 vs bearing
uv run python tools/vision_calibrate.py --grid     # scene -> behaviour calibration
uv run python tools/vision_experiment.py           # spiking optic lobe (negative result)
uv run python tools/latency.py --seeds 8           # take-off latency (see seed caveat)
uv run python tools/probe_mb_vision.py             # does the fly learn the cursor from the image?
uv run pytest                                      # 176 test functions
```

Hardware used for committed tables: the `fidelity_*` and `steer_symmetry` tables in `data/probes/` carry a machine
column, a Linux Xeon @ 2.10 GHz (CPU only); the speed columns of `tiers.json` and the GPU table come from the
maintainer's Windows machines (README: i5-10300H, GTX 1650, Intel UHD).

**Limits of this document.** We did not run the simulator for it; all numbers are quoted from the repository's
committed tables, tool docstrings and the project research notes, and the circuit counts were read from the
committed `.npz` files. The research-note experiments ran in the cloud on Linux without Windows capture, Qt drawing,
DPI or real timing.

## Appendix B. Sources

**Repository.** `neuropest/brain.py`, `flywire.py`, `fly.py`, `vision.py`, `visual.py`, `visionparams.py`,
`eyebuild.py`, `mushroom.py`, `metabolism.py`, `pheromone.py`, `runner.py`, `app.py`, `preferences.py`,
`engine/*`; `tools/*`; `data/probes/*.csv`; `data/circuits/tiers.json`; `README.md` (current and at `741f35a`),
`REFERENCES.md`, `VERSIONING.md`; git history (commit hashes inline).

**Project research notes.** `neuropest/davranis-arastirmasi.md` (2026-10-04), `agy-kontrol-741f35a.md` (2026-10-04),
`inceleme-rapor.md` (2026-10-03), `motor-asamalari-inceleme.md` (2026-10-07) in the project library, with the probe
scripts and raw outputs in `neuropest/*-probes/`.

**Literature as cited by the project** (full citations and DOIs in `REFERENCES.md`): Dorkenwald et al. 2024 and
Schlegel et al. 2024 (FlyWire connectome and cell types); Shiu et al. 2024 (LIF model); Card & Dickinson 2008;
von Reyn et al. 2014, 2017; Ache et al. 2019 (escape and Giant Fiber); Bidaye et al. 2014, 2020 (MDN, P9);
Rayshubskiy et al. 2025 (DNa02); Hampel et al. 2015 (grooming); Zacarias et al. 2018 (freezing); Gibson et al.
2015 (defensive arousal); Aso et al. 2014, Hige et al. 2015, Li et al. 2020 (mushroom body); Krashes et al. 2009
(hunger gating); Isaacson et al. 2023 and Sen et al. 2017 (LPC1, LC16 and MDN); Buchanan et al. 2015 and
Linneweber et al. 2020 (individuality); Olsen & Wilson 2008 and Álvarez-Salvado et al. 2018 (olfaction).
Data licence: FlyWire release data CC BY-NC 4.0 (flywire.ai/guidelines).
