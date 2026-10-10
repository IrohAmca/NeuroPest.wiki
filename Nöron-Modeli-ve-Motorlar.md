> English: [Neuron Model and Engines](Neuron-Model-and-Engines)

## 4.1 Nöron modeli

Sabitler Shiu ve ark. 2024'ündür (`engine/params.py`). **[LİTERATÜR]** değiştirilmeden alınmıştır:

| Parametre | Değer |
|---|---|
| Dinlenme ve sıfırlama potansiyeli | −52 mV |
| Eşik | −45 mV |
| Zar zaman sabiti | 20 ms |
| Sinaptik zaman sabiti | 5 ms |
| Refrakter süre | 2,2 ms (refrakterken durum dondurulur) |
| Sinaptik gecikme | 1,8 ms, zaman adımına nicemlenir (`dt` = 0,5 ms'de 4 adım = 2,0 ms) |
| Birim ağırlık | sinaps başına 0,275 mV, öngörülen nörotransmitere göre işaretli |

Dinamikler adım başına tam (üstel) integre edilir: `dv/dt = (v_rest − v + g)/τ_m`, `dg/dt = −g/τ_syn`; bir spike
ağırlığını, gecikmeden sonra her hedefin `g`'sine ekler.

**Her şeyi biçimlendiren sonuç: modelde kendiliğinden aktivite yoktur.** Hiç ateşlemeyen nöronun geri kalana etkisi
yoktur. İndirgenmiş devreler bu yüzden çalışır ([§4.3](Nöron-Modeli-ve-Motorlar#43-indirgenmiş-devreler-katmanlar-tier)); "iç durum" isteyen her şeyin (açlık, uyarılma,
kendiliğinden yürüme) ağın dışında tasarlanması gerekmesinin nedeni de budur.

## 4.2 Motorlar

| Motor | Tarz | Notlar |
|---|---|---|
| `LIFEngine` | Olay tabanlı Numba CPU | Yalnız *aktif* nöronlar integre edilir; maliyet ≈ aktif nöron × adım + sinaptik olaylar, ağ boyutu değil. 0,1 mV'lik dinlenmeye oturtma spike sayısını 46.000'de 1 değiştirdi, işi yaklaşık 1,6 kat azalttı. |
| `ReferenceEngine` | Yoğun NumPy | Test kâhini; `tests/test_engine.py` ikisini karşılaştırır. |
| `WGPUEngine` | WebGPU (`wgpu`), zaman tabanlı | Adım başına tek birleşik dağıtım; spike'ların gecikme halkasına sabit noktalı atomiklerle (1/4096 mV; WGSL'de kayan nokta atomiği yok) dağıtılması; CUDA gerektirmeden Vulkan, D3D12 ya da Metal üzerinden NVIDIA, AMD, Intel ve Apple GPU'larında çalışır. Ağırlıklar 1/4096 mV'ye yuvarlanır; Poisson üreteci bir hash'tir. Tam beyin ölçeğinde CPU ve GPU aynı spike sayısını verir (537.701 ve 538 bin spike/sn). |

"Otomatik" donanım 50.000 nöron ve üstünde GPU'yu kullanır; hafif, seyrek etkinlikte CPU motoru daha hızlıdır.

**GPU karşılaştırması** (tam beyin, `dt` = 0,5 ms, fotoreseptörler Poisson spike'larla sürülür, `tools/bench_gpu.py`;
CPU sayıları makine yüküne göre oynadı): **[ÖLÇÜLDÜ]**

| Yük (spike/sn) | CPU (Numba) | GTX 1650 (Vulkan) | Intel UHD (Vulkan) |
|---|---:|---:|---:|
| %10 retina @ 20 Hz (21 bin) | ×9–11 | ×12,8 | ×3,4 |
| %50 retina @ 20 Hz (105 bin) | ×1,9 | ×13,7 | ×3,0 |
| %50 retina @ 50 Hz (265 bin) | ×1,0–1,4 | ×11,7 | ×3,1 |
| %100 retina @ 50 Hz (538 bin) | ×0,5 | ×9,1 | ×2,5 |
| %100 retina @ 100 Hz (1,1 milyon) | ×0,2–0,3 | ×7,0 | ×2,1 |
| looming 50 Hz (33 bin) | ×0,4 | ×8,6 | ×2,7 |

## 4.3 İndirgenmiş devreler ("katmanlar", tier)

Sessiz nöronlar hiçbir şeyi değiştirmediği için tam ağ, *en ilgili N nörona* kesilir. İlgililik, eğitim uyaran
protokolleri altında tam beyindeki toplam spike sayısıdır; eşitlikte yapısal bir yol skoru (görsel projeksiyon
nöronlarından izlenebilen girdi payı × çapalara ulaşan çıktı payı) belirler. Uyaran girdileri ve çapa çıktıları
önce sabitlenir (`741f35a`'daki README'ye göre 2.797 nöron); yani "15.000" katman, sıralanmış 12.203 nöron artı
sabitlenmişlerdir.

Hata, sıralamanın **kurulmadığı** uyaran düzeyleri için tam beyne göre ortalama göreli farktır; hız, tek çekirdekte
duvar saniyesi başına simüle saniyedir. **[ÖLÇÜLDÜ]**, `data/circuits/tiers.json`, `tools/fidelity.py`:

| Nöron | Kenar | GF hata | MDN hata | DNa02 hata | Temizlenme hata | Karışık hata | DN korelasyon | Hız ort. / en kötü |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2.000 | 26.447 | %28,6 | %75,0 | %97,5 | %52,9 | %58,2 | 0,743 | ×65 / ×28 |
| 5.000 | 281.726 | %12,7 | %19,7 | %22,6 | %6,1 | %10,3 | 0,993 | ×27 / ×7,0 |
| 10.000 | 788.036 | %9,0 | %6,1 | %9,7 | %3,3 | %5,4 | 0,997 | ×20 / ×4,4 |
| **15.000 (varsayılan)** | 1.396.150 | **%0,6** | **%5,4** | **%0,8** | **%0,4** | **%2,9** | **0,9995** | **×11 / ×2,1** |
| 20.000 | 2.037.857 | %0,1 | %0,5 | %1,3 | %2,5 | %2,9 | 0,9996 | ×5,7 / ×1,7 |
| 50.000 | 6.418.782 | %0,04 | %0 | %0,9 | %0,6 | %0,3 | 0,9994 | ×4,0 / ×0,5 |
| 138.639 (tam) | 15.091.983 | 0 | 0 | 0 | 0 | 0 | 1 | ×2,5 / ×0,4 |

Bildiğimiz çekinceler:

* **Hız sütunları makineye özeldir.** Bakımcının dizüstünde alındı (README: Intel Core i5-10300H, tek çekirdek);
  depodaki `tiers.json` makine alanı taşımıyor. Hata sütunları devreye ve sürücülere özgüdür.
* **Girdiler değişince hata tablosu yeniden ölçüldü.** Dokunma girdisi eklenince 5.000 nöronluk katmanın geri
  çekilme hatası %7'den %20'ye, 15.000'ininki %1,6'dan %5,4'e çıktı. Başta yalnız looming ile 2.000 nöron %99,9
  doğruydu; geri çekilme ve yönlendirme eklenince varsayılanı 15.000'e iten bu oldu (`b243e15`).
* **Görüntü sürücülü kontrol** (`tools/fidelity.py --image`, `data/probes/fidelity_image*.csv`): 15.000 nöronda
  seyrek, retinotopik, zamanla değişen sürücüyle hatalar GF %3,6, MDN %9,2, yön %8,9; tam beynin tohumdan tohuma
  gürültü tabanı ise %9,5 / %7,7 / %15,4. Yani 15.000, **görüntü yolunda tam beyinden ayırt edilemiyor**; 5.000 ve
  10.000 geri çekilme ve yönde belirgin kötü (%22 / %21 ve %23 / %39). Tek tohum, on sahne; gürültü tabanı tek bir
  karşılaştırma. **[ÖLÇÜLDÜ]**
* **Zaman adımı** (`--dt 0.1 0.5 1.0`, `data/probes/fidelity_dt.csv`): `dt` = 0,5 ms yön dışında gürültü içinde
  (tam beyinde %22,7); `dt` = 1 ms yaklaşık 1,8 kat hızlı ama temizlenme hatası %42'ye fırlar. 0,1 ms 3,4 kat yavaş
  ve belirgin kazanç yok. 0,5 ms korundu. **[ÖLÇÜLDÜ]**

## 4.4 Olay olarak kalkış ve gecikmesi

Gerçek bir sinekte bir ya da iki Giant Fiber spike'ı zıplamayı başlatır; bu yüzden kalkış bir **olay** olarak okunur:
10 ms'lik pencerede iki GF spike'ı (iki nöron birlikte) durumu `FLY`'a çevirir; 15 Hz'in üstündeki 80 ms
yumuşatılmış hız ikinci yol ve çıkış koşuludur. Beyin içi gecikme, `tools/latency.py` (15.000 katman, 8 tohum):
**[ÖLÇÜLDÜ]**

| Genişleme hızı | Yalnız hız yolu | Spike olayıyla |
|---|---:|---:|
| 20 /sn | 16 ms | 8 ms |
| 10 /sn | 22 ms | 14 ms |
| 7 /sn | 24 ms | 20 ms |
| 5 /sn | 44 ms | 44 ms (ilk spike 18 ms) |

Eşik yaklaşık 5 /sn'den yaklaşık 4 /sn'ye indi (4 /sn'de 12 tohumun 9'u). Çekince: araştırma notları
`tools/latency.py`'nin 0'dan 7'ye tohumları verdiğini ve CPU motorunun her çağrıda yeniden tohumlandığını buldu; yani
sekiz "bağımsız" tohum kaydırılmış kopyalardır ve dağılım göründüğünden dardır ([§10](Sorunlar-ve-Çözümler#10-karşılaşılan-sorunlar-ve-ne-yaptık), sorun 5).
