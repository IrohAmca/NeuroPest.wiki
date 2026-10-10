# Veri ve Atıf

> English: [Data and Attribution](Data-and-Attribution)

## Depoda ne var, ne yok

| Öğe | Git'te mi? | Nasıl edinilir |
|---|---|---|
| NeuroPest kodu | Evet | [github.com/IrohAmca/NeuroPest](https://github.com/IrohAmca/NeuroPest) |
| Ham FlyWire dosyaları (`data/raw/`) | **Hayır** | Aşağıdaki kaynaklardan indirilir |
| Kurulmuş devreler (`flywire_v783.npz`, katmanlar) | **Hayır** | Yerelde kurulur (`tools/build_flywire.py`) ya da ilk açılış kurulum penceresi / `uv run neuropest-download` ile |
| Küçük türetilmiş dosyalar (göz modeli, Mantar Gövdesi) | Kısmen | `tools/build_eye.py`, `tools/build_mushroom.py` |
| Bu wiki | Ayrı depo | Yalnızca metin ve ekran görüntüleri içerir, **konnektom verisi içermez** |

## Kaynaklar

| Dosya | Kaynak | Boyut |
|---|---|---|
| `Connectivity_783.parquet` | [philshiu/Drosophila_brain_model](https://github.com/philshiu/Drosophila_brain_model) | 100,8 MB |
| `Completeness_783.csv` | aynı depo | 3,3 MB |
| `Supplemental_file1_neuron_annotations.tsv` | [flyconnectome/flywire_annotations](https://github.com/flyconnectome/flywire_annotations) (`supplemental_files/`) | 31,7 MB |

README her dosyanın git blob SHA-1 değerini listeler; indirme `git hash-object` ile doğrulanabilir.

## Lisanslar

- **NeuroPest kodu:** [PolyForm Noncommercial License 1.0.0](https://github.com/IrohAmca/NeuroPest/blob/main/LICENSE).
- **FlyWire konnektom verisi:** **CC BY-NC 4.0**. Atıf zorunludur, kullanım yalnızca ticari olmayan amaçlıdır; bkz. [flywire.ai/guidelines](https://flywire.ai/guidelines). Ticari kullanım için FlyWire'dan izin gerekir.
- **Üst akış LIF modeli:** Shiu ve ark. (2024), MIT lisansı.
- **Qt / PySide6:** LGPLv3.

NeuroPest ticari olmayan araştırma ve eğitim amaçlı dağıtılır.

## Lütfen atıf yapın

- Dorkenwald S. *ve ark.* (2024). Neuronal wiring diagram of an adult brain. *Nature* 634:124–138. [doi:10.1038/s41586-024-07558-y](https://doi.org/10.1038/s41586-024-07558-y)
- Schlegel P. *ve ark.* (2024). Whole-brain annotation and multi-connectome cell typing of *Drosophila*. *Nature* 634:139–152. [doi:10.1038/s41586-024-07686-5](https://doi.org/10.1038/s41586-024-07686-5)
- Shiu P. K. *ve ark.* (2024). A *Drosophila* computational brain model reveals sensorimotor processing. *Nature* 634:210–219. [doi:10.1038/s41586-024-07763-9](https://doi.org/10.1038/s41586-024-07763-9)

Davranış ve devre eşlemeleri:

| Konu | Kaynak |
|---|---|
| MDN geri yürüme | Bidaye *ve ark.* 2014, *Science* 344:97–101 |
| DNp09 ileri yürüme sürücüsü | Bidaye *ve ark.* 2020, *Neuron* 108:694–707 |
| DNa02 yönlendirme | Rayshubskiy *ve ark.* 2025, *eLife* 14:RP103565 |
| Mantar Gövdesi mimarisi ve MBON değerliği | Aso *ve ark.* 2014, *eLife* 3:e04577 |
| Dopamine bağımlı plastisite | Hige *ve ark.* 2015, *Neuron* 88:985–998 |
| Dopamin belleğinin açlıkla kapılanması | Krashes *ve ark.* 2009, *Cell* 139:416–427 |

BibTeX'li tam kaynakça [REFERENCES.md](https://github.com/IrohAmca/NeuroPest/blob/main/REFERENCES.md) dosyasındadır; yazılım atıf üst verisi [CITATION.cff](https://github.com/IrohAmca/NeuroPest/blob/main/CITATION.cff) içindedir.
