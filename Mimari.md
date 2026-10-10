# Mimari

> English: [Architecture](Architecture)

NeuroPest üç işletim sistemi sürecine bölünmüştür; böylece ağır bir beyin simülasyonu masaüstündeki şeffaf katmanı asla dondurmaz.

```mermaid
flowchart LR
    subgraph GUI["GUI süreci (PySide6 / Qt)"]
        APP["app.py<br/>katman · imleç · duvar fiziği"]
        FLY["fly.py<br/>kinematik · yürüyüş"]
        MET["metabolism.py<br/>enerji · açlık"]
        PHE["pheromone.py<br/>koku alanı · antenler"]
        CTL["control.py · tray.py<br/>kontrol paneli · tepsi"]
        REN["render.py<br/>vektör sinek · görünümler"]
    end
    subgraph SIM["Motor işçi süreci (runner.py)"]
        BRN["brain.py<br/>uyaran → ateşleme<br/>ateşleme → davranış"]
        ENG["engine/<br/>LIF: Numba CPU · WebGPU · NumPy ref"]
        MBL["mushroom.py<br/>değerlik öğrenmesi"]
        VIS["visual.py · vision.py<br/>retinotopik dedektörler"]
    end
    subgraph CAP["Yakalama işçisi (capture.py)"]
        BLT["GDI BitBlt<br/>480 × 480 gri tonlama"]
    end
    APP -- "uyaran yuvaları<br/>(paylaşılan double dizisi)" --> BRN
    PHE --> APP
    MET --> APP
    BRN -- "durum + telemetri<br/>(paylaşılan dizi)" --> APP
    BLT -- "kare<br/>(paylaşılan bellek)" --> VIS
    VIS --> BRN
    BRN <--> ENG
    BRN <--> MBL
    APP --> FLY --> REN
```

## Neden ayrı süreçler

| Süreç | Sahip olduğu | Diğerleriyle nasıl konuşur |
|---|---|---|
| **GUI** | Qt olay döngüsü, şeffaf katman, imleç örnekleme, sinek fiziği, açlık, koku alanı, kontrol paneli, tepsi | Girdi yuvalarından oluşan paylaşılan bir double dizisi (son değer kazanır) ve telemetri için bir dizi |
| **Motor işçisi** | Beyin: uyaran kodlama, LIF motoru, Mantar Gövdesi, görme sürücüsü, motor çözümleme | Paylaşılan diziler; duvar saatine göre kendi hızını ayarlar |
| **Yakalama işçisi** | Ekran yakalama (yalnızca *Screen Capture Vision* açıkken) | Kilitsiz paylaşılan bellek karesi + üst veri |

İşçi duvar saatine göre hızını ayarlar. Devre makine için fazla ağırsa geride kalır ve telemetride `lag_ms` ile `rt` (gerçek zaman çarpanı) değerlerini bildirir; arayüz kilitlenmek yerine sinek ağır çekimde hareket eder.

## Modül haritası

| Modül | Rol |
|---|---|
| `app.py` | Katman penceresi, kare başı döngü, duvardan sekme, beslenme, GUI ↔ işçi bağlantısı |
| `brain.py` | `BrainSpec` uyaran→hız eşlemeleri, adlandırılmış nöron gruplarına Poisson sürücü, davranış durum makinesi |
| `engine/` | `LIFEngine` (olay güdümlü Numba), `ReferenceEngine` (yoğun NumPy referansı), `WGPUEngine` (WebGPU) |
| `flywire.py` | Konnektom yükleyici, önem sıralaması, indirgenmiş katmanlar, simetrileştirme |
| `mushroom.py` | Dopamin kapılı plastisiteyle Kenyon hücreleri → MBON (RL katmanı) |
| `vision.py` / `visual.py` / `eyebuild.py` | Huni görüşü, retinotopik dedektörler, projeksiyon nöronu alıcı alanları |
| `capture.py` | Yalıtılmış ekran yakalama işçisi |
| `metabolism.py` | Enerji bütçesi ve açlık dürtüsü |
| `pheromone.py` | Koku kaynakları, imleç kokusu, çift anten örnekleme |
| `fly.py` · `render.py` · `theme.py` | Kinematik ve ekran kenarı fiziği, prosedürel sprite ve görünümler, koyu arayüz teması |
| `states.py` | Davranış durumu sabitleri (sona ekle, sırayı bozma: işçi *indeksi* geçirir) |

## Davranış durumları ve öncelik

Üst durumlar alt durumları anında keser; geçişlerde titremeyi önlemek için asgari süre ve histerezis vardır.

1. **FLY** (kaçış kalkışı)
2. **RETREAT** (geri yürüme)
3. **FREEZE**
4. **GROOM**
5. **WALK** / **STAND**

## Devre seçenekleri

- **Oyuncak devre** (146 nöron): elle kurulmuş, her yerde çalışır, indirme gerekmez.
- **FlyWire v783 katmanları**: 138.639 nöronluk konnektom, etkinlik sıralamasındaki ilk *N* nörona indirgenir. Varsayılan **15.000 nöron**dur ve tam beyne çok yakındır ([ayrıntı](Katmanlar#indirgenmiş-konnektom-katmanları)).
- **Hesaplama**: Auto / CPU / GPU. *Auto*, 50.000+ nöronluk devreleri GPU'ya verir, küçükleri CPU'da tutar.

![Devre ve donanım ayarları](images/ui-circuit.png)

*Kontrol paneli, sahte bir motorla ekran dışında çizildi: sayılar yer tutucudur, yerleşim gerçektir.*
