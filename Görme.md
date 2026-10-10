> English: [Vision](Vision)

## 6.1 Sineğin "gördüğü" üç yol

| Kip | Projeksiyon nöronlarını ne sürer |
|---|---|
| **İmleç sayıları** (varsayılan) | mesafe, yaklaşma hızı ve yön doğrudan hızlara çevrilir ([§3.2](Katmanlar#32-girdi-grupları-k1--k2)) |
| **Göz hizasında disk olarak imleç** (`cursor_model = "sphere"`) | sineğe dönük, göz hizasında, `atan(r/d)` açısı kaplayan 30 px yarıçaplı koyu bir disk; yaklaşma onu göz yüksekliğinden bağımsız `v/d` hızıyla büyütür |
| **Gerçek ekran yakalama** (isteğe bağlı) | sineğin çevresindeki 480 × 480 px'lik kesit huni geometrisiyle örneklenir, imleç diski göz hizasında üstüne bindirilir |

## 6.2 Optik ve göz modeli

* **Huni geometrisi.** Sinek, ekran düzleminin `h` px üstünde "duruyor". Ufkun altında `e` yüksekliğinde bakan bir
  sütun düzlemi `h / tan(−e)` uzaklıkta keser: yakın zemin ince alt ommatidialara düşer, uzak ekran ufkun hemen
  altındaki dar bir banda sıkışır. Ekran içeriği için doğru geometri budur, imleç için yanlıştır; imlecin göz
  hizasında çizilmesinin nedeni budur. **[TASARIM]**
* **Sütun yönleri bağlantı haritasından gelir** (`eyebuild.py`, ham dosyalardan bir kez): medullanın sütunlu Mi1
  nöronlarına bir küre uydurulur ve her sütunun bakış yönü küre merkezinden nörona doğrudur; gövde çerçevesi
  (ileri, sağ, yukarı) işaret hücre sınıflarından türetilir. Sonuç: **1.584 medulla sütunu**. Küreyi fotoreseptör ya da
  lamina konumlarına uydurmak yanlış ya da dejenere alanlar verdi. **[ÖLÇÜLDÜ]**
* **Alıcı alanlar.** Her görsel projeksiyon nöronunun alanı, presinaptik sütunlu nöronlarının sinaps ağırlıklı ortalama
  yönüdür (ortalamanın uzunluğu alanın darlığını söyler): **326 tipte 7.995 nöron**; LPLC2, LC4, LPC1 ve LC10 dahil
  (`data/circuits/field.npz`). Veri kümesinin eksenleri sol-elli bir çerçeve oluşturur (aynalanmış hacim); bu yüzden
  etiketli taraflar kullanılır, gözler ayna simetriktir. **[BAĞLANTI]**
* **Simüle edilmeyen.** Optik lob (önceki README'ye göre yaklaşık 77,5 bin nöron, beynin %56'sı) görüntü sürücüsü
  almaz. Fotoreseptörleri Poisson spike'larla sürmek mümkündür ve GPU karşılaştırması tam olarak bunu yapar
  (`tools/probe_retina.py`, `bench_gpu.py`), ama davranış için kullanılmadı (sonraki madde).

## 6.3 Olumsuz sonuç: spike'lı optik lob looming görmedi

`tools/vision_experiment.py`, lamina hücrelerini bir görüntüyle sürdü ve tam beyni GPU'da koşturdu. Yaklaşan, kayan,
uzaklaşan, aniden beliren koyu bir disk ve ekranın bütünüyle kararması T4/T5/Mi1/LPLC2'yi sessiz bıraktı
(0–0,2 Hz). Optik lobu dinlenmeden kaldırmak için tonik akım (5,5 mV) eklemek ağı kaçırdı (270–340 bin spike/sn,
düz zeminde bile Giant Fiber yaklaşık 12 Hz) ve uyaranlar arasında fark çıkmadı. Sebep: derecelendirilmiş, spike
atmayan hücrelerin ham LIF'te ayarı yoktur. Bu yüzden optik lob atlanır. **[ÖLÇÜLDÜ]**

## 6.4 İki dedektör (`vision.Features`)

Sütun kafesinde hesaplanır (numba, 60 Hz kare başına ≈1,6 ms, motor sürecinde):

* **Genişleme (LPLC2/LC4 benzeri).** Bir sütun bir nesnenin içindedir ve nesnenin kenarı, çevresindeki halkanın **dört
  çeyreğinin hepsinde** büyür; *en zayıf* çeyrek sayılır, böylece kayan bir kenar ya da tek yönlü değişim 0, küçülen
  nesne 0 verir. Bir gözün tamamında aynı olan değişim çıkarılır. Koyu ve açık nesneler ayrı kanallardır.
* **Küçük nesne (LC10 benzeri).** 3 sn alışmalı zamansal merkez-çevre kontrastı (A1 çözümü).

Sahne değişimi **şimdiki duruştan** ölçülür (önceki kare şimdiki konumda yeniden örneklenir); böylece sineğin kendi
yürüyüşü looming sayılmaz. Yavaş bir parlaklık taban çizgisi (8 sn), sineğin yanında duran bir imlecin uzaklaşırken
bıraktığı parlak izin büyüyen parlak bir nesne gibi okunmasını (2 sn'de görülen sahte geri çekilme) engeller.
**[ÖLÇÜLDÜ]** (`tools/vision_calibrate.py`, "recede after 3 s near" senaryosu)

## 6.5 LPLC2 boyutu, LC4 hızı okur

LC4 genişleyen kenarın açısal *hızını*, LPLC2 nesnenin açısal *boyutunu* kodlar (von Reyn 2017; Ache 2019,
**[LİTERATÜR]**). `VisionParams.loom_split`, genişleme çıktısını LC4'e olduğu gibi, LPLC2'ye ise nesnenin 30°'lik
havuzunun ne kadarını kapladığıyla ölçekleyerek gönderir (%10'da 0, %80'de tam). Varsayılan 30 px disk için 800 px/sn'de
tepe hızlar: LC4 141 Hz, LPLC2 125 Hz; kayan diskte 23 / 2 Hz. Tarihçe: PR #8 getirdi, PR #9 geri aldı, PR #12
yeniden uyguladı ve donma durumuyla birleştirdi (`39ae1d0` kayıt iletisi; geri almanın nedeni kayıtlı değil). Alıcı
alanı ağırlıklandırması (`rf_sigma_deg`) denendi ve kapalı bırakıldı: 8–12°'de toplam girdi düşüyor ve kazanç 60
olsa bile 800 px/sn'de kalkış kayboluyor. **[ÖLÇÜLDÜ]**

## 6.6 Kalibrasyon

`tools/vision_calibrate.py --grid`, **gerçek** `VisionDrive`'ı, 20 ms görüntü karesini ve 4 ms motor parçalarını
sürer. (İlk sürümü sürücüyü kendi kazançlarıyla yeniden yazıyordu ve bulgular uygulamaya taşınmadı.) Sonuç ve ilk
tepki süresi, 15.000 katman, göz hizasında disk, 20–300 px arası her göz yüksekliği: **[ÖLÇÜLDÜ]**

| Yaklaşma hızı | Sonuç | İlk tepki |
|---|---|---:|
| 150 px/sn | dur | yok |
| 400 px/sn | geri çekil | 0,76 sn |
| 800 px/sn | kaç (kalkış) | 0,48 sn |
| 1.500 px/sn | kaç | 0,24 sn |
| 800 px/sn, 60° sağdan / 100° soldan | kaç | 0,42 / 0,48 sn |

Duran, kayan (150 px'ten 400 px/sn), uzaklaşan ya da "3 sn yakında durup uzaklaşan" imleç sineği duruyor bırakır. Eski
düzlem diski modeli yükseklikle değişiyordu (300 px'te 800 px/sn yaklaşma kalkış yerine geri çekilme veriyordu) ve
`DISK_PLANE` olarak durur. Denetimden bir çekince: imleç 20 px'te durunca 400 px/sn bile kalkışla bitti; yukarıdaki
tablo *ilk* tepkiyi listeler, denetim en güçlüyü saydı. **[ÖLÇÜLDÜ]**

## 6.7 Geri çekilme girdisi bir yer tutucudur

`RETREAT_IN` LPC1'dir. Hayvanda LPC1, etkinleşince sineği yavaşlatan geriye akış hücresidir (Isaacson ve ark. 2023) ve
MDN'nin görsel girdisi LC16'dır (Sen ve ark. 2017). **[LİTERATÜR]** Modelin sondajı (`tools/probe_retreat.py`, ≥ 4
nöronlu 123 VPN tipi, `data/probes/retreat_*.csv` tabloları): **[ÖLÇÜLDÜ]**

| Tip | n | MDN 25 / 50 / 100 Hz'de | Not |
|---|---:|---|---|
| **LPC1** | 164 | 19 / 36,5 / 55 Hz | ön yarı: 0 / 10 / 28 Hz; GF 0 kalır |
| **LC16** | 151 | 0 / 0 / 23,5 Hz | literatürün hücresi modelde MDN'yi **sürüyor**, ama tüm nöronlarda ≥ 100 Hz gerekiyor; yalnız ön nöronlar sürülünce 0 |
| LC6 | 125 | 0 / 3,8 / 35 Hz | MDN'den çok GF'yi sürer (194 Hz'e kadar): kalkış girdisi |
| LPLC1 | 140 | 0 / 0 / 0 | GF en çok 12 Hz; 25 Hz'de 10 bin nöronluk çığ başlar ama MDN yok |

LPC1, düşük girdide çalıştığı ve GF'yi baskılaması geri çekilmeyle kalkışı ayırdığı için tutuldu. Onu biyolojik bir
bulgu değil, bir **davranış tasarımı** olarak okuyun. LC16'ya geçmek, GF'yi baskılamadan tüm LC16 hücrelerini ≥ 100
Hz'e çıkaran bir dedektör, ayrıca yeniden sıralama ve yeniden kalibrasyon gerektirir.

## 6.8 Ekran yolundaki zamanlama hataları

İkisi de yakalama yolunda iki hata [§10](Sorunlar-ve-Çözümler#10-karşılaşılan-sorunlar-ve-ne-yaptık)'da anlatılır (sorun 11 ve 12): aynı yakalama kare çiftinin her 20 ms'de yeniden
kullanılması ekran olaylarını 6–25 kat şişirdi; ve imlecin yakalanan kareye düz düzlem diski olarak çizilmesi
kalibre edilmemiş kazançlar kullandı.


## Ekran görüntüsü

![Görsel girdi sayfası](images/ui-visual-input.png)

*Kontrol paneli sahte bir motorla ekran dışında çizildi: yerleşim gerçek, sayılar yer tutucudur.*
