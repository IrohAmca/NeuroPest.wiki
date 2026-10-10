> English: [Neural Layers](Neural-Layers)

## 3.1 Katman pastası

| Katman | Ne olur | Doğası |
|---|---|---|
| **K0 Dünya** | İmleç konumu ve hızı, ekran pikselleri, koku alanı, monitör kenarları, enerji deposu | ortam |
| **K1 Duyusal kodlama** | Dünya büyüklükleri → *adlandırılmış nöron grupları* üzerinde Poisson spike hızları (ya da görüntü dedektörlerinden zorlanmış hızlar) | **[TASARIM]** kazançlar ve sınırlar |
| **K2 Bağlantı haritası** | LIF spike'lı ağ, FlyWire v783 kablolaması, işaretli ağırlık = işaret × sinaps sayısı × 0,275 mV | **[BAĞLANTI]** |
| **K3 Okuma** | Çapa inen nöronların spike sayıları → 80 ms üstel yumuşatılmış hızlar; GF spike'ları ayrıca 10 ms'lik olay penceresinde tutulur | **[TASARIM]** eşikler |
| **K4 Karar** | Öncelikli durum makinesi, histerezis ve asgari bekleme süreleri | **[TASARIM]** |
| **K5 Gövde** | Duruma göre hız, DNa02 farkından dönüş, duvar fiziği | **[TASARIM]** |
| **K6 Düzenleyiciler** | Mantar cisim valence'ı, savunma uyarılması, açlık kapıları, V_motor okuması | **[TASARIM]** |

K6 motor komutlarını doğrudan yazmaz. K1'in *girdilerini* ölçekler ya da kapatır (ürkeklik, yürüme sürücüsü, yönlendirme
kazancı ve işareti); aşağıdaki "köprüler" bu yüzden bağlantı haritasından hesaplanmış kalır.

## 3.2 Girdi grupları (K1 → K2)

Gruplar `flywire.make_groups` içinde anotasyon tablosundan kurulur. Sayılar, depodaki ölçüm tablolarından, tam
bağlantı haritasındaki hücre sayılarıdır.

| Grup | FlyWire hücreleri | n | Sürücü (imleç kipi, `FLYWIRE` spec) |
|---|---|---:|---|
| `LOOM` | LPLC2 ∪ LC4 | 210 + 104 | `min(150, 3,0 × genişleme)` Hz; genişleme = yaklaşma hızı / max(mesafe, 30 px) × ürkeklik |
| `RETREAT_IN` | LPC1 **[YER TUTUCU]** | 164 | `min(20, 8,0 × genişleme + 8 × alarm kokusu)` Hz; duvar çarpması 16 Hz × çarpma verir |
| `LC10_L`, `LC10_R` | LC10a, LC10c-2, LC10d, tarafa göre | 263 / 260 | `20 Hz × (1 − mesafe/700 px)`, `sin(yön)` ile bölünür, × \|valence kazancı\|, artı koku yönlendirmesi |
| `TOUCH_L`, `TOUCH_R` | baş kılları `BM_*` (tat hariç) + Johnston organı C/E | tarafa göre | `120 Hz × dokunma`, yön tarafına |
| `WALK` akımı | DNp09 (P9) | 4 | Poisson akım olayları, `650 Hz × yürüme eğilimi`, her biri 3 mV |

Görüntü kipinde ilk üç grup dedektör çıktılarıyla sürülür ([§6](Görme)).

## 3.3 Okuma grupları (K2 → K3)

| Ad | Hücreler | Kullanım |
|---|---|---|
| `GF` | DNp01, Giant Fiber (2 nöron) | kalkış |
| `MDN` | MDN, "moonwalker" | geri yürüme |
| `DNa02_L/R` | DNa02 (her yanda bir nöron) | yönlendirme: `steer = DNa02_R − DNa02_L` |
| `WALK` | DNp09 (P9, 4 nöron) | yürüme kararı, 400 ms yumuşatılmış |
| `GROOM` | DNg62 (aDN1), DNge078 (aDN2) | temizlenme |
| `DNa01_L/R` | DNa01 | yalnız sıralama çapası; **hiçbir testte ateşlemez** |

## 3.4 Dört köprü

```mermaid
flowchart LR
  LOOM["LPLC2 + LC4<br/>looming boyutu + hızı"] --> GF["DNp01 Giant Fiber"] --> FLY["kalkış"]
  LPC1["LPC1<br/>geri çekilme girdisi yer tutucusu"] --> MDN --> RET["geri yürüme"]
  LPC1 -. baskılar .-> GF
  LC10["LC10a / c-2 / d<br/>aynı taraf"] --> AOTU["AOTU025 (uyarır)<br/>AOTU019 (karşı yanı ketler)"] --> DNA["DNa02"] --> TURN["dönüş"]
  TOUCH["baş kılları +<br/>Johnston organı C/E"] --> AD["aDN1 / aDN2"] --> GRM["temizlenme"]
  TOUCH -. baskılar .-> GF
```

Hangi girdinin hangi çıkışı sürdüğü literatürden varsayılmadı, **modelden okundu** (`tools/probe_inputs.py`,
`probe_side.py`, `probe_combo.py`, `probe_touch.py`). 15.000 nöronluk katmanda tepki eğrileri (`brain.py`
içinde alıntılanan ölçümler): **[ÖLÇÜLDÜ]**

| Köprü | Girdi hızı → çıktı hızı |
|---|---|
| LPLC2 + LC4 → GF | 6 Hz → 15 Hz · 20 Hz → 63 Hz · 80 Hz → 200 Hz |
| LPC1 → MDN | 12 Hz'e kadar → yaklaşık 0 · 20 Hz → 15 Hz · 30 Hz → 26 Hz |
| LC10 (bir yan) → aynı yan DNa02 | 10 Hz → 24 Hz · 20 Hz → 79 Hz (bkz. [§5.3](Davranış#53-sol-yatkınlık-bulgu-neden-çözümler): iki yan eşit değil) |
| LPC1 → GF (baskılama) | LPC1 20 Hz iken kalkış için 20 Hz ve üstü LPLC2/LC4 gerekir |
| Dokunma → aDN1/aDN2 | 25 Hz → yaklaşık 0 · 50 Hz → yaklaşık 5 Hz · 100 Hz → 25–40 Hz; GF'yi de baskılar |

Sonuç: geri çekilme girdisi 20 Hz'de doyar; yani **geri çekilme kabaca 2 /sn genişlemeden başlar, kalkış ancak
looming güçlüyse kazanır (güvenilir biçimde yaklaşık 7 /sn'den; spike-olay yolu 4 /sn civarında ateşlemeye başlar)**.

## 3.5 Hangisi bağlantı, hangisi tasarım

`94a2925` anında değerlendirme; 2026-10-07 motor aşamaları incelemesinin genişletilmişi. **B** = spike'larla
hesaplanan, **T** = elle yazılmış, **K** = karışık (girdi tasarım, yayılım bağlantı).

| Eylem | Girdi | Devrede | Karar / okuma | Gövde |
|---|---|---|---|---|
| Yürümeye başlama | **T** DNp09'a sabit Poisson akımı × "Motility", artı koku ve öğrenilmiş istek | **B** yalnız dalgalanma ekler | **T** 400 ms ortalama, 3,5 / 2,0 Hz histerezis, 600 ms bekleme | **T** 70 px/sn |
| Durma | yok: modelde durdurucu nöron yok | yok | **T** | hız 0 |
| Dönme | **K** imleç yönü ve koku farkı LC10'a | **B** LC10 → AOTU025/AOTU019 → DNa02 | **B** `R − L` | **T** Hz başına 0,02 rad/sn, geçici filtre, rastgele gezinme |
| Rastgele gezinme | yok | yok (modelde kendiliğinden aktivite yok) | yok | **T** rastgele sayılar |
| Geri yürüme | **T** genişleme × 8 Hz → LPC1 **[YER TUTUCU]**; duvar çarpmaları | **B** LPC1 → MDN | **T** MDN > 5 Hz açılış, < 2 Hz kapanış | **T** −45 px/sn |
| Donma | **T** looming genişlemesi | devreden okunmaz | **T** yumuşatılmış genişleme > 0,7 /sn | hız 0 |
| Kalkış (kaçış) | **T** genişleme × 3 Hz → LPLC2/LC4 | **B** → GF | **B + T** 10 ms'de 2 GF spike'ı ya da hız > 15 Hz | **T** 420 px/sn |
| Kalkış (yem, "uzun kip") | **T** kovalama isteği ≥ 1 olunca LPLC2/LC4'e 80 Hz | **B** aynı GF yolu | **T** | **T** |
| Uçuş yönü | **K** LC10 sürücüsü | **B** DNa02 | **B** | **T** Hz başına 0,03 rad/sn |
| İniş | yok | yok | **T** ≥ 180 ms ve GF < 3 Hz ve looming < 0,3, ya da 4,5 sn yorgunluk | |
| Temizlenme | **T** imleç sineğin üstünde → baş dokunma hücrelerine 120 Hz | **B** → aDN1/aDN2 | **T** > 8 Hz, 800 ms | hız 0 |
| Koku takibi | **T** anten farkı × 180 Hz → LC10 | **B** LC10 → DNa02 | **B** | yukarıdaki gibi |
| Açlık | **T** enerji sayacı | yok | **T** koku ve ödül çarpanı | |
| Öğrenme | **T** ipuçları | **T** oran modeli (ya da gerçek MB kablolaması) | **T** valence −1…+1 | ürkeklik, yürüme sürücüsü, yönlendirme kazancı ve işareti üzerinden |
