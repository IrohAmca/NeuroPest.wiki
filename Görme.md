# Görme

> English: [Vision](Vision)

Sinek iki şekilde görebilir. Varsayılan olarak imleç, görsel sisteme göz hizasında koyu bir disk olarak gösterilir (`cursor_model="sphere"`). **Screen Capture Vision** açıldığında sinek, konnektomdan kurulmuş bir bileşik göz modeliyle masaüstünün gerçek piksellerine bakar.

```mermaid
flowchart LR
    SCR["Masaüstü pikselleri"] --> CAP["capture.py<br/>GDI BitBlt 480×480<br/>kendi penceresi hariç"]
    CUR["İmleç koyu disk olarak<br/>(varsayılan sahne)"] --> FUN
    CAP --> FUN["Huni görüşü<br/>medulla sütunu başına bir ışın<br/>(azimut, yükseklik açısı, göz yüksekliği)"]
    FUN --> DET["Retinotopik dedektörler<br/>genişleme (LPLC2 benzeri)<br/>küçük nesne (LC10 benzeri)"]
    DET --> PN["Projeksiyon nöronu hızları<br/>konnektom alıcı alanları üzerinden<br/>LPLC2 · LC4 · LPC1 · LC10"]
    PN --> NET["LIF konnektomu"]
    DET --> MBC["Mantar Gövdesi ipucu PN'leri<br/>aMe12 · MTe32 · MTe30 · LTe25 · MTe40 · aMe26 · LTe72 · MTe37"]
```

## Geometri: huni

Sinek, ayarlanabilir bir göz yüksekliğinde ekran düzleminde durur. Her medulla sütunu konnektomdan alınan bir (azimut, yükseklik açısı) yönüne bakar. Ufkun altına bakan bir yön ekranı `h / tan(−yükseklik açısı)` uzaklığında keser; yakın ekranı ince, alt ommatidyalar görür, uzak ekran ufkun hemen altındaki dar bir banda sıkışır: çok düşük eğimli bir huni.

![Görsel girdi sekmesi](images/ui-visual-input.png)

*Kontrol panelindeki Eye Height, aşağı bakan koni açısını değiştirir.*

## Yakalama hattı

| Özellik | Değer |
|---|---|
| API | Windows GDI `BitBlt`, ayrı bir alt süreçte |
| Bölge | Sineğin etrafında 480 × 480 px, uint8 gri tonlamaya dönüştürülür (Numba) |
| Maliyet | Kare başına ≈ 5 ms |
| Kare hızı | Sahne değişirken 8 fps (≈ %4 çekirdek), durağanken 2 fps (≈ %1) |
| Aktarım | Kilitsiz paylaşılan bellek (`multiprocessing.Array`) |
| Kendini dışlama | `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)`; sinek kendini asla görmez |
| Monitörler | Monitör başına DPI farkındalığı, negatif sanal ekran koordinatları dahil |

## Dedektörler

| Dedektör | Taklit ettiği | Ne hesaplar | Neyi sürer |
|---|---|---|---|
| Genişleme | LPLC2 / LC4 | Dört çeyrekte simetrik dışa doğru kenar büyümesi; LPLC2 alanı (açısal boyut), LC4 genişleme hızını okur | Giant Fiber kaçışı, MDN geri çekilmesi |
| Küçük nesne | LC10 | Çevreye göre yerel koyu ya da açık kontrast | Yön ve yönlendirme (DNa02) |

Sahne değişimi *mevcut* pozda ölçülür; bu yüzden sineğin kendi yürüyüşü yaklaşma sanılmaz.

## Kalibrasyon

- `tools/build_eye.py`, ham konnektomdan `eye.npz` (fotoreseptör yönleri) ve `field.npz` (sütunlar ve alıcı alanlar) dosyalarını, ayrıca bir `eye_map.png` doğrulama grafiğini üretir.
- `tools/vision_runner.py` gerçek işçiyi betiklenmiş imleç hareketleriyle çalıştırır; `tools/vision_calibrate.py` uygulamanın kullandığı aynı `VisionDrive` üzerinden göz yüksekliği ve hız boyunca imleç sahnelerini tarar.
- **Gövde eksenleri** (ön / sağ / yukarı) verinin kendisinden çıkarılır: fotoreseptörler sağı, tat alma → merkezi kompleks yukarıyı, Kenyon hücreleri → koku ön yönü verir. Hacim sol/sağ etiketlerine göre aynalanmıştır; model etiketli tarafları kullanır.

## Dürüst sınırlar

Görüntüyle sürülen ateşleyen bir optik lob, yaklaşma ya da hareket seçiciliği **üretmedi** (`tools/vision_experiment.py`). Bu yüzden optik lob yukarıdaki iki basit dedektörle değiştirildi ve yalnızca onların çıktıları gerçek projeksiyon nöronlarını sürer. Bkz. [Sorunlar ve Çözümler](Sorunlar-ve-Çözümler).
