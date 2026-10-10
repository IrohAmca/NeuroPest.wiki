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

<!-- generated-from-findings -->

## 12. Sayıları yeniden üretmek

```bash
uv sync
uv run neuropest-download                          # bağlantı haritası (~135 MB) ve kurulumlar
uv run python tools/fidelity.py                    # tiers.json (≈5 dk)
uv run python tools/fidelity.py 5000 15000 30000 --dt 0.1 0.5 1.0   # zaman adımı çalışması
uv run python tools/fidelity.py --image            # görüntü sürücülü kontrol
uv run python tools/probe_retreat.py               # hangi VPN tipleri MDN'yi sürer
uv run python tools/probe_escape.py                # DNp02/DNp11 ve yön
uv run python tools/vision_calibrate.py --grid     # sahne -> davranış kalibrasyonu
uv run python tools/vision_experiment.py           # spike'lı optik lob (olumsuz sonuç)
uv run python tools/latency.py --seeds 8           # kalkış gecikmesi (tohum çekincesine bakın)
uv run python tools/probe_mb_vision.py             # sinek imleci görüntüden öğreniyor mu?
uv run pytest                                      # 176 test fonksiyonu
```

Kaydedilmiş tablolar için donanım: `data/probes/` içindeki `fidelity_*` ve `steer_symmetry` tablolarında makine
sütunu vardır: Linux Xeon @ 2,10 GHz (yalnız CPU); `tiers.json` hız sütunları ve GPU tablosu bakımcının Windows
makinelerinden gelir (README: i5-10300H, GTX 1650, Intel UHD).

**Bu belgenin sınırları.** Bunun için simülatörü çalıştırmadık; tüm sayılar deponun tablolarından, araç
açıklamalarından ve proje araştırma notlarından alıntılanmıştır; devre sayıları depodaki `.npz` dosyalarından
okundu. Araştırma notlarındaki deneyler bulutta, Windows yakalaması, Qt çizimi, DPI ya da gerçek zamanlama olmadan
Linux'ta koşuldu.

## Ek B. Kaynaklar

**Depo.** `neuropest/brain.py`, `flywire.py`, `fly.py`, `vision.py`, `visual.py`, `visionparams.py`, `eyebuild.py`,
`mushroom.py`, `metabolism.py`, `pheromone.py`, `runner.py`, `app.py`, `preferences.py`, `engine/*`; `tools/*`;
`data/probes/*.csv`; `data/circuits/tiers.json`; `README.md` (güncel ve `741f35a`'daki), `REFERENCES.md`,
`VERSIONING.md`; git geçmişi (kayıt özetleri metin içinde).

**Proje araştırma notları.** Proje kitaplığında `neuropest/davranis-arastirmasi.md` (2026-10-04),
`agy-kontrol-741f35a.md` (2026-10-04), `inceleme-rapor.md` (2026-10-03), `motor-asamalari-inceleme.md` (2026-10-07);
ölçüm betikleri ve ham çıktılar `neuropest/*-probes/` altında.

**Projenin andığı literatür** (tam atıflar ve DOI'ler `REFERENCES.md`'de): Dorkenwald ve ark. 2024 ile Schlegel ve ark.
2024 (FlyWire bağlantı haritası ve hücre tipleri); Shiu ve ark. 2024 (LIF modeli); Card ve Dickinson 2008; von Reyn ve
ark. 2014, 2017; Ache ve ark. 2019 (kaçış ve Giant Fiber); Bidaye ve ark. 2014, 2020 (MDN, P9); Rayshubskiy ve ark.
2025 (DNa02); Hampel ve ark. 2015 (temizlenme); Zacarias ve ark. 2018 (donma); Gibson ve ark. 2015 (savunma
uyarılması); Aso ve ark. 2014, Hige ve ark. 2015, Li ve ark. 2020 (mantar cisim); Krashes ve ark. 2009 (açlık
kapısı); Isaacson ve ark. 2023 ile Sen ve ark. 2017 (LPC1, LC16 ve MDN); Buchanan ve ark. 2015 ile Linneweber ve ark.
2020 (bireysellik); Olsen ve Wilson 2008 ile Álvarez-Salvado ve ark. 2018 (koku). Veri lisansı: FlyWire sürüm verisi
CC BY-NC 4.0 (flywire.ai/guidelines).
