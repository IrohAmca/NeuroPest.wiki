![NeuroPest demo](images/demo.gif)

> English: [Home](Home)

**NeuroPest** bir masaüstü sinek evcil hayvanıdır. En önemli birkaç refleksi gerçek bir meyve sineği bağlantı haritasından (FlyWire v783, sızdıran-bütünleştir-ateşle simülasyonu) hesaplanır; geri kalanın büyük kısmı elle yazılmış tasarımdır. Bu wiki mimariyi anlatır, her iddianın arkasındaki kanıtı gösterir ve karşılaştığımız sorunları, onlara ne yaptığımızı listeler.

> **Okuma kuralı.** NeuroPest bir *masaüstü evcil hayvanı*; en önemli birkaç refleksi gerçek bir sinek bağlantı
> haritasından (connectome) hesaplanır. Geri kalanın büyük kısmı elle yazılmış tasarımdır. Bu belge ikisini bilerek
> ayrı tutar, çünkü dürüst hikâye reklam hikâyesinden daha ilginçtir.

## Sayfalar

| Sayfa | Kapsamı |
|---|---|
| [Mimari](Mimari) | Süreçler, veri akışı, modüller, veri hattı |
| [Katmanlar](Katmanlar) | Katman yığını, girdi ve okuma grupları, dört gerçek köprü, bağlantı haritası ve tasarım |
| [Nöron Modeli ve Motorlar](Nöron-Modeli-ve-Motorlar) | LIF nöron modeli, CPU / WebGPU motorları, indirgenmiş devreler, kalkış gecikmesi |
| [Davranış](Davranış) | Durum makinesi, kinematik, sol yatkınlık hikâyesi |
| [Görme](Görme) | Göz modeli, dedektörler, optik lobun olumsuz sonucu, kalibrasyon, geri çekilme yer tutucusu |
| [Açlık ve Metabolizma](Açlık-ve-Metabolizma) | Enerji bütçesi, açlığın gerçekte neyi kapıladığı |
| [Feromon ve Koku](Feromon-ve-Koku) | Koku alanı, antenler, kaçış kapısı, koku yönünün modelden neden çıkmadığı |
| [Pekiştirmeli Öğrenme](Pekiştirmeli-Öğrenme) | Mantar Gövdesi katmanında dopamin kapılı ilişkisel öğrenme |
| [Sorunlar ve Çözümler](Sorunlar-ve-Çözümler) | Nedeni, çözümü ve durumuyla 28 sorun, ayrıca açık sorular |
| [Veri ve Atıf](Veri-ve-Atıf) | FlyWire lisansı, atıflar, sayıları yeniden üretme, kaynaklar |

## Bir bakışta

1. **Ne olduğu.** Windows masaüstünüzde yaşayan bir sinek. Beyni, yetişkin *Drosophila* FlyWire v783 bağlantı
   haritasının LIF simülasyonu: **138.639 nöron, 15.091.983 sinaptik kenar**. Varsayılan, **15.000 nöronluk indirgenmiş
   bir devreyi** tek CPU çekirdeğinde, bakımcının dizüstünde ortalama gerçek zamanın yaklaşık 11 katı hızla (en kötü
   durumda 2,1 katı) çalıştırır. **[ÖLÇÜLDÜ]**
2. **Yalnızca dört dar köprü gerçek.** Bağlantı haritasının hesapladığı: looming → Giant Fiber (kalkış), bir geri
   çekilme girdisi → MDN (geri yürüme), küçük nesne yönü → DNa02 (dönme) ve baş dokunması → aDN1/aDN2 (temizlenme).
   Ne zaman yürüneceği ya da duracağı, nereye uçulacağı, hız, donma, açlık, koku takibi ve öğrenme bu köprülerin
   **girişinde** duran tasarlanmış katmanlardır. **[TASARIM]**
3. **İndirgenmiş devre denediklerimiz için sadık.** 15.000 nöronda tam beyne göre hata, grup sürücülü protokollerde
   %0,6 (kalkış), %5,4 (geri çekilme), %0,8 (yön); görüntü sürücülü sahnelerde tohum gürültüsünün içinde. **[ÖLÇÜLDÜ]**
4. **Optik lob simüle edilmiyor.** Görüntüyle sürülen spike'lı bir optik lob looming ya da hareket seçiciliği
   göstermedi; bu yüzden iki retinotopik dedektör onun yerini tutuyor ve projeksiyon nöronlarını, bağlantı
   haritasından **gerçekten** alınmış alıcı alanlar üzerinden sürüyor. **[ÖLÇÜLDÜ] olumsuz sonuç**
5. **Buradaki "RL" ilişkisel öğrenmedir, politika öğrenmesi değil.** Dopamin kapılı bir Kenyon hücresi → MBON
   plastisite kuralı, ipucu başına (yem kokusu, imleç yakınlığı, looming, dokunma) bir *değer (valence)* öğrenir.
   Tasarlanmış bir oran modelidir; isteğe bağlı bir kipte gerçek FlyWire KC/MBON/DAN/PN kablolaması kullanılır
   (5.177 KC, 96 MBON). **[TASARIM]**
6. **Bireysel bağlantı haritası sola döner.** Tek bir sineğin kablolaması eşiğe yakın bir düğümde asimetrik
   (AOTU041 → AOTU025); bu, evcil hayvanın her durağan masaüstünde sola daire çizmesine yol açtı. Nedeni görüntü
   yolunda düzelttik, sağ-sol dengeli bir seçenek ve geçici bir yönlendirme filtresi ekledik; dönme yaklaşık
   −100 °/sn'den −3…−10 °/sn'ye indi. **[ÖLÇÜLDÜ] DÜZELTİLDİ (varsayılan beyin hâlâ "bireysel")**
7. **Birkaç varsayılan, bağlantı haritasının kaçış refleksini gizliyor.** Varsayılan ayarlarda (yem kokusu açık,
   imleç "çekici") evcil hayvan hızlı bir imleçten 18 denemenin 18'inde kaçmadı. Bu, en büyük açık kullanılabilirlik
   bulgusu. **[ÖLÇÜLDÜ] AÇIK**
8. **Koku yönü modelden çıkmıyor.** Tam beyinde koku sistemi kendini sürdüren bir duruma kilitleniyor ve yön bilgisi
   projeksiyon nöronlarında bitiyor. Bu yüzden koku yönlendirmesi, yönlendirme girdisine enjekte edilen tasarlanmış
   bir sinyaldir. **[ÖLÇÜLDÜ] AÇIK**
9. **Motorun yeniden tohumlama tuzağı.** CPU motoru her `advance` çağrısında yeniden tohumlanıyor; ardışık tohumlar
   bağımsız koşu değil. Araştırma ölçümleri 1.000.003 aralıklı tohum kullanır. **[ÖLÇÜLDÜ] AÇIK (belgelendi)**

## Kanıt etiketleri nasıl okunur

Aşağıdaki her açık olmayan ifade etiketlidir.

| Etiket | Anlamı |
|---|---|
| **[BAĞLANTI]** | Davranış FlyWire sızdıran-bütünleştir-ateşle (LIF) ağındaki spike'lardan çıkar. Bunun için kural yazılmamıştır. |
| **[ÖLÇÜLDÜ]** | Depodaki bir araç ya da testin, ya da projenin bir araştırma betiğinin ürettiği sayı. Kaynak ve koşullar verilir. |
| **[TASARIM]** | Elle yazılmış kural, sabit ya da katman. Bağlantı haritasında bunu söyleyen bir şey yok. |
| **[YER TUTUCU]** | Biyolojik iddia **olmayan** işlevsel bir vekil (örneğin LPC1'in geri yürüme nöronunu sürmesi). |
| **[LİTERATÜR]** | Yayımlanmış bir çalışmaya atfedilen ifade; depo (`REFERENCES.md`, kod yorumları) ya da proje notları öyle aktarıyor. Bu belge için makaleleri yeniden doğrulamadık. |
| **[ÇIKARIM]** | Kanıttan bizim okumamız, ya da denemediğimiz bir şey. |
| **DÜZELTİLDİ / HAFİFLETİLDİ / AÇIK** | Bir sorunun `94a2925` anındaki durumu. |

**Kanıt nereden geliyor.** Kontrol edilebilirlik sırasıyla üç kaynak:

1. **`94a2925` anındaki depo**: kod, testler (19 dosyada 176 test fonksiyonu, `def test_` sayılarak), depoya girmiş veri
   tabloları (`data/probes/*.csv`, `data/circuits/tiers.json`) ve küçük devre dosyaları (`eye.npz`, `field.npz`,
   `mushroom_flywire.npz`). Herkes kontrol edebilir.
2. **Depo araçları**: `tools/*.py` yukarıdaki tabloları ham FlyWire dosyalarından yeniden üretir.
3. **Proje araştırma notları** (proje kitaplığında, depoda değil): `davranis-arastirmasi.md` (2026-10-04, sol yatkınlık
   ve tutarsız tepkiler), `agy-kontrol-741f35a.md` (2026-10-04, `741f35a` kaydının denetimi), `inceleme-rapor.md`
   (2026-10-03, PR incelemesi), `motor-asamalari-inceleme.md` (2026-10-07, motor aşamaları ve koku). Bunlar çalışma
   notlarıdır, hakem denetiminden geçmemiştir. Sayıları küçük tohum sayılarından (2 ile 16, bir kez 48) gelir ve
   etkilerin yönünü ve büyüklüğünü gösterir, kesin oranları değil. Bu notlara **[ÖLÇÜLDÜ]** diyoruz, bu çekinceyle ve
   notun adını vererek.

## Bu belge hakkında

| | |
|---|---|
| **Anlatılan kod** | `main`, `94a2925` kaydı (v0.5.2, 2026-10-08) |
| **Derlenme** | 2026-10-10; depo, git geçmişi, depoya girmiş ölçüm tabloları ve projenin önceki araştırma notlarından |
| **Kapsam** | Mimari, katman bağlantıları, simülasyon motoru, görme, açlık, koku, öğrenme, karşılaştığımız sorunlar, çözümler ve hâlâ açık olanlar |
| **Okur** | Proje sitesinin okurları. Alıntılanabilsin diye yazıldı: her iddia bir kanıt etiketi ve bir kaynak taşır |

[Kaynak kod](https://github.com/IrohAmca/NeuroPest) · [Sürümler](https://github.com/IrohAmca/NeuroPest/releases) · [Kaynakça](https://github.com/IrohAmca/NeuroPest/blob/main/REFERENCES.md)
