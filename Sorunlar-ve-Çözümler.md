> English: [Problems and Solutions](Problems-and-Solutions)

## 10. Karşılaşılan sorunlar ve ne yaptık

`94a2925` anındaki durum. Parantez içindeki kanıt bir kayıt, depodaki bir tablo ya da bir proje notudur.

### 10.1 Devre ve motor

| # | Sorun | Neden | Ne yaptık | Durum |
|---|---|---|---|---|
| 1 | 2.000 nöronluk devre, geri çekilme ve yönlendirme eklenince sadık olmaktan çıktı (MDN hatası %66) | Daha fazla girdi ailesiyle aktif devre büyüdü | Katmanlar tüm aileler ve karışımlar üzerinden sıralandı; varsayılan 15.000 oldu (`b243e15`) | DÜZELTİLDİ |
| 2 | Yumuşatılmış hız olarak okunan kalkış yavaştı | Gerçek kalkışı bir ya da iki GF spike'ı tetikler | 10 ms'de 2 GF spike'ı olay olarak okundu; hız çıkış ve ikinci yol olarak kaldı: 20 /sn'de 16 → 8 ms (`72ce151`) | DÜZELTİLDİ |
| 3 | İşçi yeniden başlatma ve soğuk başlangıç yavaştı (yaklaşık 7 sn, sonra 3,4 sn) | Hevesli pandas/scipy içe aktarmaları; tam önbellek her seferinde katmana kesiliyordu | Tembel pandas/scipy içe aktarmaları (`d781c52`: yaklaşık 7 sn → 3,4 sn); boyut ve mtime ile tam önbelleğe bağlı katman başına `.npz` önbelleği ve bloklamayan yeniden başlatma (`53f1d0d`) | DÜZELTİLDİ |
| 4 | Hangi entegrasyon adımı? İnce yavaş, kaba temizlenmeyi ve yönü bozar | Doğruluk/hız ödünleşimi | 0,1, 0,5 ve 1 ms üzerinde `dt` taraması: 0,5 kaldı; 1 ms temizlenmeyi bozuyor (`ef2e3b8`) | KARARLAŞTIRILDI |
| 5 | Motor her çağrıda yeniden tohumlanıyor; `s` ve `s+1` tohumları aynı rastgele sayıları 4 ms kaydırılmış olarak oynatır | `_advance` içinde `np.random.seed(seed)`, tohum her çağrıda artırılıyor | Araştırma ölçümleri 1.000.003 aralıklı tohum kullanır. `tools/latency.py --seeds 8` hâlâ 0…7 kullanıyor: dağılımı fazla dar | **AÇIK** |

### 10.2 Görme

| # | Sorun | Neden | Ne yaptık | Durum |
|---|---|---|---|---|
| 6 | Spike'lı optik lob ne looming ne hareket gördü | Derecelendirilmiş hücrelerin ham LIF'te ayarı yok | İki retinotopik dedektör, bağlantı haritası alıcı alanları (`f8a4ac2`; `tools/vision_experiment.py`) | DÜZELTİLDİ (tasarımla) |
| 7 | Sineğin kendi yürüyüşü looming gibi göründü; arayüz, kısılmış kare süresine böldüğü için 200 ms'lik bir takılma 4 kat sahte hız verdi | Yanlış bölen; önceki imleç konumu eski sinek konumundan ölçülüyordu | Yaklaşma hızı işçide damgalı örneklerden ölçülür; sahne değişimi şimdiki duruştan ölçülür; 250 ms'den uzun boşluklar yok sayılır (`f8a4ac2`, `18be48d`) | DÜZELTİLDİ |
| 8 | Sineğin yanında duran, sonra uzaklaşan imleç sahte geri çekilme üretti | 2 sn'lik parlaklık tabanı parlak bir iz bıraktı | 8 sn'lik taban (`vision_calibrate.py`) | DÜZELTİLDİ |
| 9 | Göz yükseltilince evcil hayvan hiç kaçmadı | 250 px yukarıdan 30 px'lik disk bir sütundan küçük kaplar | Disk göz yüksekliğiyle büyür, kazanç geri ölçeklenir (`833cdb4`), sonra yükseklikten bağımsız göz hizasında disk (`18be48d`) | DÜZELTİLDİ |
| 10 | LPC1 geri çekilme girdisi için zayıf bir biyolojik vekil | Sondalandı: LC16 çalışıyor ama ≥ 100 Hz gerekiyor | LPC1 tutuldu, **YER TUTUCU** diye etiketlendi, ham tablolar kaydedildi (`b6ac149`) | HAFİFLETİLDİ |
| 11 | Ekran olayları 6–25 kat şişti | Aynı yakalama kare çifti her 20 ms'de yeniden kullanıldı ve değişim 0,02 sn'ye bölündü | Dedektör bir yakalama değişimini bir kez ve gerçek aralıkla sayar (`runner._Eye._frame`) | DÜZELTİLDİ, ama bkz. 12b |
| 12 | Yakalanan karedeki imleç kalibre edilmemiş kazançlı düz bir diskti: 400 px/sn'de 16 denemenin yalnız 2'sinde kaçtı | Küre kazançları, düzlem diski çizimiyle kullanıldı | Göz hizasındaki küre örneklenen sütunların üstüne bindirildi (B2): 16'sında 16 kaçış, yakalamasızla aynı | DÜZELTİLDİ |
| 12b | *Durağan* ekranda (2 fps) değişen ilk kare 0,5 sn sonra gelir ve değişimin yalnız 0,02/0,5 = **%4**'ü sayılır: durağan ekranda açılan pencere ya da bildirim tepki üretmez | Sorun 11'in aşırı düzeltmesi | Tek satırlık düzeltme önerildi (aralığı bir hareketli kareye sınırlamak); uygulanmadı. O zaman tüm pencere değişimi kaçırır, bildirim donma ya da geri çekilme verir | **AÇIK** |

### 10.3 Davranış

| # | Sorun | Neden | Ne yaptık | Durum |
|---|---|---|---|---|
| 13 | Durağan masaüstünde sola dönme (−100 °/sn) | AOTU041 → AOTU025 asimetrisi ([§5.3](Davranış#53-sol-yatkınlık-bulgu-neden-çözümler)) ve durağan kontrastlı küçük nesne kanalı | A1 zamansal kanal; A2 simetrik seçenek; A3 filtre | DÜZELTİLDİ / varsayılan bireysel kalır |
| 14 | A3 filtresi (α = 0,8) evcil hayvanın duran imleci ziyaret etmesini bitirdi (12'de 0'a karşı 6) | Sürekli komut %80 kesildi | α, `0501ef8`'de 0,4'e indirildi; **yeniden ölçülmedi** (denetim 0,2, 0,3, 0,5, 0,8 ölçtü: ≤ 0,2 eski davranışa uydu) | HAFİFLETİLDİ |
| 15 | Yürü / dur, varsayılanda 0,6 sn'lik bir metronomdu | Tek bir DNp09 spike'ı 80 ms ortalamayı 3 Hz eşiğinin üstüne itiyordu; 600 ms bekleme ritmi belirliyordu | C1: 3,5 / 2,0 Hz histerezisli 400 ms ortalama. Fazla düzeltildi: varsayılan 0,65'te sinek hiç durmuyor (%100 yürüme); yararlı pencere yalnız 0,54–0,60; 0,50 → hiç yürümüyor | **AÇIK** |
| 16 | Temizlenme geri çekilmeyi engelliyordu | Öncelik sırası | Geri çekilme temizlenmenin üstüne alındı (`4f6d47a`) | DÜZELTİLDİ |
| 17 | "İmleçten kaç" kuralı kaldırıldı (`0501ef8`), bu yüzden uçuş yönü DNa02'yi ve yönelimi izliyor | LC10 sineği imlece doğru da yönlendiriyor | Önden yaklaşmada uçuş yolu ortalama "doğrudan uzağa"dan 176° sapıyor; yandan 94°; arkadan 4°. **README hâlâ kaçışın imlecin tersine yöneldiğini söylüyor: bayat.** Tasarım kuralı ya da DNp02/DNp11 okuması kararı bekliyor (DNp02 uyaranla aynı yanda ateşler, r = +0,84, ama karar anında yalnız 0–13 spike) | **AÇIK** |
| 18 | Yeme yönelik "gönüllü" uçuş yemi ıskalıyor | Giant Fiber'dan geçiyor (yaklaşık 40–45 Hz, 5–6 spike), yemden yaklaşık 110–150 px'te başlıyor ve 580–775 px uzağa iniyor; 4 denemenin 4'ünde 20 sn'de yenmedi | Belgelendi; öneri: GF'siz uzun kip | **AÇIK** |
| 19 | Varsayılan ayarlarda imleçten kaçış yok (0 / 18) | İmleç "çekici" kipi yaklaşma hızını sıfırlar; koku × açlık > 0,05 looming, geri çekilme ve donmayı sıfırlar | Belgelendi; öneriler: varsayılan imleç "yok", dereceli bastırma | **AÇIK** |
| 20 | Duvar çarpması "acısı" imleçten korkmayı öğretiyor ve sineği geri yürütmüyor | LPC1'e 16 Hz'lik tek 16 ms'lik kare MDN'yi hiç eşiğin üstüne çıkarmaz; aynı çarpma doğrudan PPL1'e gider | Belgelendi | **AÇIK** |
| 21 | Koku yönü modelden çıkmıyor ([§8.5](Feromon-ve-Koku#85-koku-yönü-modelden-çıkar-mı-olumsuz-sonuç)) | Nöron modelinde uyum, baskılanma ve ketleyici kazanç kontrolü yok | Koku yönlendirmesi LC10'a enjekte ediliyor | **AÇIK** |

### 10.4 Platform ve sürüm

| # | Sorun | Ne yaptık |
|---|---|---|
| 22 | Sinek Windows görev çubuğunun altına inebiliyordu | Her monitörün kullanılabilir alanı kullanıldı (`29b5a05`) |
| 23 | Tüm masaüstünü kaplayan katman, Windows'un onu tam ekran sanıp görev çubuğunu geri plana atmasına yol açtı; büyütülmüş pencereler altına kaydı | Katman 1 px içeri alındı (`462f3b8`, v0.5.2) |
| 24 | Windows dosya kilidi, tercihlerin atomik yazımını bozdu | Geri çekilmeli yeniden deneme ve doğrudan yazma yedeği (`6d214d3`) |
| 25 | README, FlyWire verisi için CC BY 4.0 ve GitHub'ın reddettiği bir özet-getirme tarifi yazıyordu | CC BY-NC 4.0 ve `git hash-object` ile kontrol edilen sığ klon tarifine düzeltildi (`bb00fea`) |
| 26 | Numba ölçümleri Python sürümleri arasında kaydı | Python 3.13 sabitlendi (`3f4e827`) |
| 27 | Paketlenmiş exe bağlantı haritasını ya da göz dosyalarını bulamadı | Spec'te devre dosyalarının dinamik keşfi, ilk açılışta bağlantı haritası ön indirmesi, göz/alan dosyaları izlendi (`e4b2823`, `1f74496`) |
| 28 | %100'den farklı ekran ölçeğinde sinek yanlış yerde çiziliyordu (`741f35a`'da bildirildi) | Sonraki kayıtlar fiziksel masaüstü koordinatlarına ve monitör başına DPI farkındalığına geçti (`e2db5c2`, `app.main`); bu belge için **yeniden doğrulanmadı** |

## 11. Açık sorular ve bekleyen kararlar

| Konu | Durum | Nerede önemli |
|---|---|---|
| Varsayılan evcil hayvan imleçten ürksün mü, imleci kovalasın mı? | Açık; denetim önerisi: ürksün, koku/yem kipi isteğe bağlı | [§8.4](Feromon-ve-Koku#84-kaçış-kapısı-ve-kapsadığı-alan), [§9.7](Pekiştirmeli-Öğrenme#97-denetimin-öğrenme-hakkında-bulduğu) |
| Kaçış yönü: etiketli bir tasarım kuralı mı, DNp02/DNp11'den okuma mı? | Açık | [§10](Sorunlar-ve-Çözümler#10-karşılaşılan-sorunlar-ve-ne-yaptık) sorun 17 |
| Duvar teması acı mı sayılsın? | Açık; denetim önerisi: kaldır ya da yalnız mekanik yap | [§9.7](Pekiştirmeli-Öğrenme#97-denetimin-öğrenme-hakkında-bulduğu) |
| Yürü / dur: yumuşak kaydırıcı, uzun kuyruklu nöbet süreleri, bağlantıdan durma yolu (Sapkal ve ark. 2024'ün FG/BB nöronları, kimlikler doğrulanmadı) | Açık | [§10](Sorunlar-ve-Çözümler#10-karşılaşılan-sorunlar-ve-ne-yaptık) sorun 15 |
| Giant Fiber'sız gönüllü uçuş | Açık | [§10](Sorunlar-ve-Çözümler#10-karşılaşılan-sorunlar-ve-ne-yaptık) sorun 18 |
| Koku yönü modelden: iki motorda uyum, baskılanma, kazanç kontrolü | Araştırma işi, sonuç belirsiz; GF/MDN/DNa02 kalibrasyonunu yeniden gerektirir | [§8.5](Feromon-ve-Koku#85-koku-yönü-modelden-çıkar-mı-olumsuz-sonuç) |
| Geri çekilme girdisi: LPC1 yer tutucusu mu, LC16 dedektörü mü | Açık | [§6.7](Görme#67-geri-çekilme-girdisi-bir-yer-tutucudur) |
| Simetrik katmanlar için doğruluk | `fidelity.py` onlar için koşulmadı | [§5.3](Davranış#53-sol-yatkınlık-bulgu-neden-çözümler) |
| Hız ölçeği: 40 px ≈ 2,5 mm varsayımıyla 70 px/sn yürüme yaklaşık 4–5 mm/sn; gerçek sinekler 10–30 mm/sn yürür | Evcil hayvan için bir seçim; sahibine soruldu | [§5.2](Davranış#52-kinematik) |
| Kullanılmayan ya da bayat parçalar | `BrainSpec.min_fly_ms`; `app.py` içindeki `spawn_random_sources(attract_ratio=…)` çağrısı `TypeError` verir (nadir yol); `neuropest-download` mantar cisim adımı iletisi; README kaçış yönü satırı; REFERENCES.md sıfırlama potansiyeli (−55 mV, kod −52 mV kullanır) ve `engine/lif.py` dosyası (şimdi `lif_numba.py`); koku sayfası "18 px" kenar der, kod 30 px × ölçek kullanır | temizlik |
