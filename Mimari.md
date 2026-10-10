> English: [Architecture](Architecture)

## 2.1 Süreçler ve veri akışı

NeuroPest, birlikte çalışan üç süreçtir. Arayüz beyni asla beklemez.

```mermaid
flowchart LR
  subgraph GUI["Arayüz süreci (Qt, yaklaşık 60 Hz)"]
    OV["Saydam, tıklamayı geçiren katman"]
    PH["Koku alanı ve antenler"]
    ME["Metabolizma: enerji ve açlık"]
    FL["Sinek gövdesi: konum, yön, duvarlar"]
  end
  subgraph CAP["Yakalama süreci"]
    BB["GDI BitBlt, sineğin çevresinde 480x480"]
  end
  subgraph ENG["Motor işçi süreci (4 ms parçalar)"]
    EN["Duyusal kodlama: Poisson sürücü"]
    NET[("LIF ağı, 15 bin ile 138 bin nöron")]
    RD["Okuma: 80 ms yumuşatılmış DN hızları ve GF spike olayı"]
    SM["Durum makinesi"]
    MB["Mantar cisim değer katmanı, 50 ms adım"]
    EY["Görme dedektörleri, 20 ms kareler"]
  end
  OV --> FL
  PH --> EN
  ME --> EN
  FL -->|"poz, imleç, zaman damgası"| EN
  BB -->|"paylaşımlı bellek"| EY
  EY --> EN
  EN --> NET --> RD --> SM
  SM -->|"durum, yön, telemetri"| FL
  RD --> MB
  MB -->|"valence"| EN
```

| Parça | Nerede | Bilgi |
|---|---|---|
| Katman (overlay) | `neuropest/app.py` | Çerçevesiz, yarı saydam, tıklamayı geçiren, hep üstte; Windows onu tam ekran uygulama sanıp görev çubuğunu geri plana atmasın diye 1 px içeri alınmıştır (v0.5.2'de düzeltildi). `SetWindowDisplayAffinity(0x11)` ile ekran yakalamadan dışlanır, yani sinek kendini görmez. |
| Tik | `app.py` `Overlay.tick` | 16 ms zamanlayıcı; fizik `dt`'si 50 ms ile sınırlı. |
| İşçiye girdi | `runner.py` | 28 double'lık paylaşımlı dizi, *son değer kazanır*. Her kare bir `perf_counter` damgası taşır; imlecin yaklaşma hızını işçi kendisi ölçer. |
| İşçiden çıktı | `runner.py` | 36 double'lık paylaşımlı dizi: durum indeksi, DN hızları, valence, dopamin, gerçek zaman çarpanı, CPU, gecikme. |
| Parça boyu | `runner.py` | 4 ms (CPU) ya da 12 ms (GPU: bir geri okuma boyuttan bağımsız yaklaşık 1 ms tutar). |
| Hızlanma | `runner.py` | Duvar saatine bağlı; devre fazla ağırsa geride kalır, `lag_ms` bildirir ve 0,25 sn'yi aşan birikimi atar (yetişmek yerine ağır çekim). |
| Yeniden başlatma | `runner.py` | Devre, boyut, `dt` ya da donanım değişince işçi yardımcı iş parçacığında değiştirilir; her başlangıç yeni paylaşımlı diziler alır. |
| Yakalama | `capture.py` | Kendi süreci, kilitsiz paylaşımlı bellek; sahne değişirken 8 fps, durağanken 2 fps; kare başına ≈5 ms; monitör başına DPI farkında. |
| Kontrol penceresi | `control.py` | Yedi sayfa: Live Telemetry, Behaviour, Visual Input, Pheromones & Odor, Circuit & Hardware, Appearance, Learning & Memory. |

## 2.2 Modüller

| Modül | Rolü |
|---|---|
| `brain.py` | Yapıştırıcı: uyaran → adlandırılmış gruplara Poisson sürücü; spike'lar → hızlar → davranış durumu. `BrainSpec` (devre başına kazanç ve eşikler), uyarılma, valence kancaları ve V_motor burada. |
| `flywire.py` | FlyWire yükleyici, adlandırılmış nöron grupları, ilgililik sıralaması, katmanlar (tier), sağ-sol simetrileştirme. |
| `engine/` | `LIFEngine` (olay tabanlı Numba CPU), `ReferenceEngine` (yoğun NumPy, test kâhini), `WGPUEngine` (WebGPU), `Network`, `LIFParams`. |
| `vision.py`, `visual.py`, `visionparams.py`, `eyebuild.py`, `capture.py` | Görsel ön uç ([§6](Görme)). |
| `mushroom.py` | Öğrenme katmanı ([§9](Pekiştirmeli-Öğrenme)): rastgele model ve gerçek kablolama modeli. |
| `metabolism.py`, `pheromone.py` | Açlık ([§7](Açlık-ve-Metabolizma)) ve koku alanı ([§8](Feromon-ve-Koku)). |
| `fly.py` | Kinematik, duvar fiziği, çok monitörlü oyun alanı. |
| `render.py`, `theme.py`, `tray.py`, `mb_view3d.py`, `mb_geometry.py` | Sprite ve kostümler, arayüz teması, tepsi simgesi, 3B mantar cisim görüntüleyici. |
| `toy_circuit.py` | Bağlantı haritası kurulu değilken kullanılan, elle kurulmuş 146 nöronluk yedek (LOOM 40, VIS 40, GF 6, WALK 30, REST 30). |

## 2.3 Veri hattı

Ham dosyalar (git'te yok): Shiu ve ark. paketlemesinden `Connectivity_783.parquet` (100,8 MB) ve
`Completeness_783.csv`, ayrıca `Supplemental_file1_neuron_annotations.tsv` (Schlegel ve ark.).
`tools/build_flywire.py`, `data/circuits/flywire_v783.npz` (≈125 MB) ve katman başına önbellek yazar; `build_eye.py`,
`build_mushroom.py`, `fidelity.py` göz, mantar cisim ve katman tablolarını yazar. Paketlenmiş Windows uygulaması ilk
açılışta bağlantı haritasını indirip kurar (yaklaşık 135 MB). Katman başına `.npz` dosyaları, tam önbellekten
kesmek için gereken 0,8 sn yerine yaklaşık 20 ms'de yüklenir. **[ÖLÇÜLDÜ]**, `53f1d0d` kaydı.

## 2.4 Yazılım yığını

Python 3.13 (sabitlendi: tüm Numba ölçümleri onda alındı), PySide6, NumPy/SciPy, Numba, `wgpu`; `uv` ile kurulur;
Windows sürümü için PyInstaller; CI, pytest takımını Windows'ta koşar. Kod lisansı PolyForm Noncommercial 1.0.0;
FlyWire verisi **CC BY-NC 4.0** (önceki bir README CC BY 4.0 yazıyordu, `bb00fea`'da düzeltildi).


## Ekran görüntüleri

![Canlı telemetri sayfası](images/ui-live-telemetry.png)

*Kontrol paneli sahte bir motorla ekran dışında çizildi: yerleşim gerçek, sayılar yer tutucudur.*

![Devre ve donanım sayfası](images/ui-circuit.png)

*Kontrol paneli sahte bir motorla ekran dışında çizildi: yerleşim gerçek, sayılar yer tutucudur.*

![Tepsi menüsü](images/ui-tray-menu.png)

*Tepsi menüsü.*
