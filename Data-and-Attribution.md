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
