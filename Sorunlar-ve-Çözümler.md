# Sorunlar ve Çözümler

> English: [Problems and Solutions](Problems-and-Solutions)

Gerçek bir konnektomdan evcil hayvan yapmak, biyoloji, fizik ve masaüstü bilgisayarın birbiriyle uyuşmadığı noktalara çarpmak demektir. Bu sayfa karşılaştığımız sorunları, nedenlerini ve neyi değiştirdiğimizi listeler.

> **Durum:** Bu ilk turdur; README, modül docstring'leri ve commit geçmişinden derlenmiştir. Ayrıntılı araştırma yazısı hazır olunca buraya işlenecek; maddeler alt sisteme göre gruplanmıştır.

## Başarım ve doğruluk

| Sorun | Neden | Çözüm | Nerede |
|---|---|---|---|
| Tam konnektom tek CPU çekirdeğinde ortalama yalnızca ×2,5, en kötü durumda ×0,4 gerçek zamanda çalışıyor | 138.639 nöron ve 15,1 M sinaps arka plandaki bir masaüstü uygulaması için fazla | **Önem sıralı indirgenmiş katmanlar.** Sessiz nöronlar atılır; 15.000 nöronluk katman tam beyne göre r = 0,999 korur (kalkış hatası %0,6), ortalama ×11 hızda | [Katmanlar](Katmanlar#indirgenmiş-konnektom-katmanları), `tools/fidelity.py` |
| Ağır devreler katmanı donduruyordu | Simülasyon GUI olay döngüsünü paylaşıyordu | Beyin kendi **işçi sürecinde** çalışır; GUI ve işçi durumu paylaşılan dizilerle alışveriş eder; işçi bloklamak yerine `lag_ms` / `rt` bildirir | [Mimari](Mimari) |
| Yoğun görsel girdi CPU motorunu bunaltır (%100 retina, 100 Hz'de ×0,2–0,3) | Olay güdümlü maliyet ateşleme sayısıyla büyür | **WebGPU motoru** (Vulkan / Metal / DirectX, CUDA yok); *Auto* 50.000 nörondan itibaren kullanır | [Katmanlar](Katmanlar#simülasyon-motorları) |
| Ekran yakalama uygulamayı takıyordu | 480 × 480 pikselin GUI iş parçacığında yakalanıp dönüştürülmesi | Kilitsiz paylaşılan bellekle yalıtılmış **yakalama alt süreci**; hareket varken 8 fps, durağanken 2 fps | [Görme](Görme#yakalama-hattı) |

## Motor çözümleme ve davranış

| Sorun | Neden | Çözüm | Nerede |
|---|---|---|---|
| Kalkış 16 ms sürüyordu, bir irkilme için yavaş | Kalkış süzülmüş ateşleme hızından okunuyordu; gerçek Giant Fiber yalnızca bir iki ateşleme ister | Kalkışı **olay** olarak çöz: 10 ms içinde iki GF ateşlemesi `FLY`'a geçirir; süzülmüş hız yalnızca çıkış koşulu. 20/s genişlemede gecikme 8 ms | `brain.py`, `tools/latency.py` |
| Modelde donmayı temsil eden nöron yok | Donma için tanımlanmış tek bir komut nöronu yok | **Mühendislik kuralı:** 0,7/s üstü yaklaşma, kaçış ya da geri çekilme olmadan sineği ≥ 1,2 sn dondurur; biyoloji değil kural olarak belgelenmiştir | `BrainSpec.freeze_on` |
| Sinek sola sağa göre çok daha kolay dönüyordu | FlyWire gerçek sol/sağ asimetrisi olan tek bir beyindir | İsteğe bağlı **yarımküre simetrileştirmesi** (ağırlık ve işaret ortalaması) ve Devre sekmesinde not | `flywire.py`, `lif_wgpu.py` |
| Geri çekilmenin temiz bir duyu sürücüsü yoktu | Yaklaşmada MDN'yi süren duyu girdisi hâlâ belirsiz | **LPC1 işlevsel vekil olarak kullanılır** ve öyle işaretlenir; tam beyinde yeniden denendi | `tools/probe_retreat.py`, `tools/probe_inputs.py` |
| Yiyeceğe yaklaşma ve avcıdan kaçınma aynı motor yollar için yarışıyor | Yemek kokusu taşıyan imleç aynı zamanda yaklaşıyor | Sinek yiyeceğe giderken yemek kokusu **yaklaşma kaçışını ve geri çekilmeyi bastırır**; tok sinekler normal avcıdan kaçınmayı korur | `brain.py` |

## Görme

| Sorun | Neden | Çözüm | Nerede |
|---|---|---|---|
| Ateşleyen bir optik lob yaklaşma ya da harekete seçici yanıt vermedi | Görüntüyle sürülen lamina girdisi, tam simüle optik lobda yaklaşma seçiciliği üretmedi | Optik lobu **iki retinotopik dedektörle** (genişleme, küçük nesne) değiştir; çıktıları gerçek projeksiyon nöronlarını konnektom alıcı alanlarıyla sürer | `tools/vision_experiment.py`, `vision.py` |
| İmleç yanıtı göz yüksekliğine bağlıydı | İmleç ekran düzleminde yatan bir diskti ve huniden görülüyordu | Yeni varsayılan **küre imleç modeli**: göz hizasında koyu disk, genişleme = v / d, yükseklikten bağımsız. Düzlem modeli gerçek ekran içeriği için korunur | `visual.py`, `VisionParams.cursor_model` |
| Kalibrasyon sonuçları uygulamaya taşınmadı | İlk kalibrasyon aracı sürücüyü kendi kazançlarıyla yeniden yazmıştı | `vision_calibrate.py` artık **gerçek `VisionDrive`** çalıştırır | `tools/vision_calibrate.py` |
| Sinek ekran görüntüsünde kendini görüp kendi spritesini avcı sanıyordu | Katman masaüstünün parçasıdır | `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` katmanı yakalamadan gizler | `capture.py` |
| Sineğin kendi yürüyüşü yaklaşma gibi görünüyordu | Tüm sahnenin değişmesi bir nesnenin büyümesi anlamına gelmez | Sahne değişimi **mevcut pozda** ölçülür | `vision.py` |
| Yaklaşmanın LPLC2 ve LC4 arasında nasıl bölüneceği | İkisi de yaklaşmaya duyarlı projeksiyon nöronudur ama gereksiz tekrar değildir | **LPLC2 açısal boyutu, LC4 genişleme hızını okur**; değişiklik bir kez geri alındı, sonraki bir PR'da yeniden uygulandı | `feat/vision-lc4-lplc2` PR'ları |

## Öğrenme

| Sorun | Neden | Çözüm | Nerede |
|---|---|---|---|
| Konnektom öğrenemez | FlyWire devresinde plastisite ya da nöromodülasyon yok | Ateşlemelerin üstüne dopamin kapılı KC→MBON plastisiteli **tasarlanmış bir Mantar Gövdesi katmanı**; yalnızca değerliği geri beslenir | [Pekiştirmeli Öğrenme](Pekiştirmeli-Öğrenme) |
| Öğrenilmiş bir ipucu, tahmin edilince öğretmeyi bırakmalı | Naif ödül öğrenmesi sürekli güçlendirir | **Tahmin hatası olarak dopamin** (pekiştirme − değerlik) ve beklenen sonuç gelmediğinde **sönme** | `mushroom.py` |
| Ödül iç duruma bağlı olmalı | Tok bir sinek yemekten bir şey kazanmaz | Ödül **açlığa bağlıdır** (Krashes ve ark. 2009) | [Açlık ve Metabolizma](Açlık-ve-Metabolizma) |
| Öğrenilmiş bellek yeniden başlatmada kalmalı | Plastisite ağırlıkları RAM'de durur | Ağırlıklar `data/memory/fly_memory.npz` dosyasına kaydedilir, *Reset Memory* düğmesi vardır | `mushroom.py`, `preferences.py` |

## Masaüstü entegrasyonu

| Sorun | Neden | Çözüm | Nerede |
|---|---|---|---|
| Sinek gövdesi ya da kanatları ekran kenarından taşıyordu | Merkez ile çerçeve arasında pay yoktu | **Sıkı 2 px güvenlik payı** ve elastik sekme; sekme saf fiziksel yansımayı korur (yapay sapma yok). Her duvar çarpması nosiseptif bir PPL1 darbesi verir, böylece sinek kenarlardan kaçınmayı öğrenir | `fly.py` |
| Çoklu monitör ve negatif koordinatlar | Sanal ekran kaymaları, monitör başına DPI | Portal sınırlı ekran kutuları ve monitör başına DPI farkındalığı | `fly.py`, `capture.py` |
| Tercihler Windows'ta kaydedilemiyordu | Dosya kilitleme | Doğrudan yazma yedeğiyle yeniden deneme | `preferences.py` |
| Katman görev çubuğunu geri plana itiyordu | Katmanın pencere bayrakları | v0.5.2'de yayımlanan katman düzeltmesi | `app.py` |

## Veri ve güvenlik

| Sorun | Neden | Çözüm | Nerede |
|---|---|---|---|
| Üst akış verisi bir pickle dosyası içeriyor | `pickle` yüklenirken rastgele kod çalıştırabilir | `sez_neurons.pickle` **bilerek kullanılmaz**; devre kurmak için gerekmez | README |
| Yüzlerce MB veri git'te tutulamaz | Ham parquet ve devreler büyük | Veri git'e alınmaz; **tek tıkla kurulum penceresi** ve `neuropest-download` dosyaları indirir ve doğrular (README'de git blob SHA-1 tablosu) | `data_manager.py` |
