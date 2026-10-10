# Katmanlar

> English: [Neural Layers](Neural-Layers)

Beyin, üst üste dizilmiş katmanlardan oluşur. Her katman yalnızca komşusuyla konuşur; bu da her parçanın tek başına test edilebilmesini sağlar.

```mermaid
flowchart TB
    L0["<b>0 · Dünya</b><br/>imleç konumu ve hızı · ekran pikselleri · yemek kokusu · duvarlar · açlık"]
    L1["<b>1 · Duyusal kodlama</b> (brain.py, visual.py)<br/>uyaran → adlandırılmış nöron gruplarında Poisson hızları"]
    L2["<b>2 · Projeksiyon nöronları</b><br/>LPLC2 · LC4 · LPC1 · LC10 · BM_* / JO-C/E · koku"]
    L3["<b>3 · Konnektom</b> (engine/)<br/>FlyWire v783 LIF ağı, varsayılan 15 bin nöronluk katman"]
    L4["<b>4 · İnen nöronlar</b><br/>DNp01 GF · MDN · DNa02 · DNp09 · aDN1/aDN2"]
    L5["<b>5 · Davranış durum makinesi</b> (brain.py)<br/>FLY › RETREAT › FREEZE › GROOM › WALK / STAND"]
    L6["<b>6 · Gövde</b> (fly.py, render.py)<br/>yön, hız, yürüyüş, duvardan sekme, sprite"]
    MB["<b>Mantar Gövdesi</b> (mushroom.py)<br/>KC → MBON, dopamin kapılı plastisite → değerlik"]
    L0 --> L1 --> L2 --> L3 --> L4 --> L5 --> L6
    L6 -. "duvara çarpma = ceza<br/>beslenme = ödül" .-> MB
    MB -. "değerlik sürücüyü etkiler" .-> L1
    L3 -. "tehdit / istek okuması" .-> MB
```

## Duyudan motora bağlantılar

| İmleç / dünya uyaranı | Duyu nöronları | Motor çıktısı | Davranış | Kaynak |
|---|---|---|---|---|
| Yaklaşma hızı (looming) | LPLC2 (boyut) + LC4 (hız) | DNp01 (Giant Fiber) | Kaçış kalkışı | Ache 2019; von Reyn 2017 |
| Yaklaşma hızı (yumuşak) | LPC1 (işlevsel vekil) | MDN | Geri yürüme | Bidaye 2014 |
| Yön ve yakınlık | LC10a/c-2/d (aynı taraf) | DNa02 (aynı taraf) | Yönlendirme dönüşü | Rayshubskiy ve ark. 2025 |
| Hareketlilik kaydırıcısı | Tonik akım | DNp09 / P9 | İleri yürüme | Bidaye 2020 |
| Baş üzerinde gezinme / dokunma | Baş kılları (BM_*) + JO-C/E | DNg62 (aDN1) + DNge078 (aDN2) | Baş ve anten temizliği | Hampel 2015; Shiu 2024 |
| Açlık | Metabolik açık, tonik sürücü | DNp09 | Aşırı hareketlilik, yiyecek arama | Krashes 2009 |
| Duvar çarpması | Kenar etkisi | PPL1 dopaminerjik küme | Caydırıcı koşullanma | Claridge-Chang 2009 |

Sinaptik ağırlıklar `işaret × sinaps sayısı × 0,275 mV` şeklindedir (Shiu ve ark. 2024 tüm-beyin LIF modelinin sabitleri); nöronlar tam üstel sönümle ve 1,8 ms sinaptik gecikmeyle bütünleştirir.

## Motor çözümleme

- **Kalkış bir olaydır, hız değil.** Gerçek sinekte bir ya da iki Giant Fiber ateşlemesi sıçramayı tetikler. 10 ms'lik pencerede iki GF ateşlemesi (`BrainSpec.gf_event_spikes`) durumu hemen `FLY`'a çevirir; 80 ms'lik üstel süzülmüş hız çıkış koşulu olarak çalışır.
- **Donma mühendislik kuralıdır**, bir nöron değil: yaklaşma 0,7/s'yi aşar ama kaçış ya da geri çekilme tetiklenmezse sinek, genişleme 0,3/s altına inene kadar en az 1,2 s donar.
- **Kaçış yönü** imleç yönünün tersidir (DNp02 / DNp11 yanal LC4 eğimini kodlar).
- **Sol–sağ simetrileştirme** Devre sekmesinden açılabilir: FlyWire gerçek asimetrileri olan tek bir beyindir; simetrik mod sol ve sağ ağırlıkların ortalamasını alır.

15 bin katmanda ölçülen kalkış gecikmesi (`tools/latency.py`, 8 tohum): 20/s genişlemede 8 ms, 10/s'de 14 ms, eşik yaklaşık 4/s.

## İndirgenmiş konnektom katmanları

Çalışan bir beyin çoğunlukla sessizdir; hiçbir eğitim protokolünde ateşlemeyen nöronlar çıktıyı değiştirmeden atılabilir. Nöronlar eğitim girdileri boyunca toplam ateşleme sayısına göre sıralanır (girdi ve çapa nöronları her zaman tutulur); *N* katmanı ilk *N* nöronu tutar.

Intel Core i5-10300H, tek çekirdek, dt = 0,5 ms; hata, 138.639 nöronluk tam konnektoma göredir:

| Nöron | Kalkış (GF) hatası | Geri çekilme (MDN) hatası | Yönlendirme (DNa02) hatası | DN korelasyonu | Hız ort. / en kötü |
|---:|---:|---:|---:|---:|---:|
| 2.000 | %29 | %75 | %98 | 0,743 | ×65 / ×28 |
| 5.000 | %13 | %20 | %23 | 0,993 | ×27 / ×7,0 |
| 10.000 | %9 | %6 | %10 | 0,997 | ×20 / ×4,4 |
| **15.000 (varsayılan)** | **%0,6** | **%5,4** | **%0,8** | **0,999** | **×11 / ×2,1** |
| 20.000 | %0,1 | %0,5 | %1,2 | 1,000 | ×5,7 / ×1,7 |
| 50.000 | %0 | %0 | %0,9 | 0,999 | ×4,0 / ×0,5 |
| 138.639 (tam) | %0 | %0 | %0 | 1,000 | ×2,5 / ×0,4 |

Hız sütunları makineye bağlıdır; `tools/fidelity.py` kendi CPU'nuz için yeniden ölçer.

## Simülasyon motorları

| Motor | Nerede | Not |
|---|---|---|
| `LIFEngine` | CPU, Numba | Olay güdümlü: maliyet ağ boyutuna değil, aktif ateşlemelere bağlı |
| `ReferenceEngine` | CPU, NumPy | Birim testlerde kullanılan yoğun referans |
| `WGPUEngine` | GPU, WebGPU | Vulkan / Metal / DirectX, CUDA gerekmez |

Tam konnektomda gerçek zaman çarpanı (yüksek olan iyi):

| Girdi yükü | CPU (Numba) | GTX 1650 (Vulkan) | Intel UHD (Vulkan) |
|---|---:|---:|---:|
| %10 retina @ 20 Hz | ×9–11 | ×12,8 | ×3,4 |
| %50 retina @ 20 Hz | ×1,9 | ×13,7 | ×3,0 |
| %100 retina @ 50 Hz | ×0,5 | ×9,1 | ×2,5 |
| %100 retina @ 100 Hz | ×0,2–0,3 | ×7,0 | ×2,1 |
