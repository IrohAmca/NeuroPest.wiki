> English: [Behavior](Behavior)

## 5.1 Durum makinesi

Öncelik sırasıyla altı durum: `FLY` > `RETREAT` > `FREEZE` > `GROOM` > `WALK` / `STAND`. Üst durum alttakini hemen
keser; bir durumdan çıkmak kendi histerezisini ve asgari süresini ister. **[TASARIM]**

| Geçiş | Kural |
|---|---|
| FLY'a giriş | 10 ms'de 2 GF spike'ı, ya da yumuşatılmış GF > 15 Hz |
| FLY'dan çıkış | ≥ 180 ms sonra (`brain.py`'de sabit sayı olduğundan `BrainSpec.min_fly_ms = 300` kullanılmıyor): hedefte, ya da GF < 3 Hz ve alarm kokusu < 0,25 ve looming < 0,3 ve kovalama isteği ≤ 0,2; 4,5 sn'de zorunlu iniş |
| RETREAT giriş / çıkış | MDN > 5 Hz açılış, < 2 Hz kapanış, en az 400 ms |
| FREEZE giriş / çıkış | yumuşatılmış genişleme > 0,7 /sn (ve geri çekilme ya da kalkış yok); en az 1,2 sn sonra 0,3 /sn altında çıkış |
| GROOM giriş / çıkış | aDN1/aDN2 ortalaması > 8 Hz açılış, < 3 Hz kapanış, en az 800 ms |
| WALK / STAND | 400 ms yumuşatılmış DNp09 hızı: 3,5 Hz üstünde (ve 1,2 × REST) yürü, 2,0 Hz altında dur; en az 600 ms |

**Donma, devreden okunan değil tasarlanmış bir kuraldır**: modelde sineği durduran bir nöron yok. "Zayıf looming
yürüyen sineği durdurur" davranışını üretir (yürüyen sineklerin çoğu looming'e donar, azı zıplar; Zacarias ve ark.
2018, **[LİTERATÜR]**). Bu seçimin hıza bağlılığını üretmez.

**Temizlenme, `4f6d47a` kaydından beri geri çekilmenin altındadır**; öncesinde dokunulan sinek hiç geri yürümüyordu.
Başın üstünde *hareket eden* bir imleç (yaklaşık 60 px/sn) sineği geri yürütür; hareketsiz bekleme temizletir ve
dokunma Giant Fiber'ı baskılamaya devam eder. Dokunmayla temizlenme **varsayılanda kapalıdır**
(`Preferences.touch_groom_enabled = False`), yani kullanıcı "Groom on Cursor Touch" kutusunu işaretlemedikçe çoğu kişi
bu köprüyü hiç görmez. Katman tıklamayı geçirdiği için gerçek temas yoktur; dokunma yarıçapı gövde merkezi çevresinde
14 px × sinek ölçeğidir. **[ÖLÇÜLDÜ]**

## 5.2 Kinematik

| Durum | Hız | Dönme |
|---|---|---|
| Walk | +70 px/sn | rastgele gezinme (±0,75 rad/sn, 0,3–1,2 sn parçalar) aktif yönlendirmeyle zayıflatılır, artı Hz başına `steer_eff × 0,02` rad/sn |
| Retreat | −45 px/sn | uyarana bakmayı sürdürür: `steer_eff × 0,02` |
| Fly | 420 px/sn | yalnız Hz başına `steer_eff × 0,03` rad/sn; kaçış yönü kuralı yok ([§10](Sorunlar-ve-Çözümler#10-karşılaşılan-sorunlar-ve-ne-yaptık), sorun 17) |
| Stand | 0 | \|steer\| > 0,8 Hz ise yerinde dönme |
| Groom, Freeze | 0 | yok |

`steer_eff = steer − α · EMA(steer, 0,4 sn)`: DNa02'nin çift evreli yanıtına göre modellenmiş geçici bir filtre
(Rayshubskiy ve ark. 2025, **[LİTERATÜR]**). α 0,4'tür (`741f35a`'da 0,8'di; bkz. sorun 14).

Duvar fiziği (`fly.py`): sinek kullanılabilir alanın kenarından 24 px pay bırakır, yönünü esnek biçimde yansıtır;
kenar boyunca sıyrılamasın diye asgari bir içeri bileşen vardır; bitişik monitörler portallarla birleşir. Her çarpma
tek karelik bir `hit_wall` bayrağı kurar ([§9.7](Pekiştirmeli-Öğrenme#97-denetimin-öğrenme-hakkında-bulduğu)).

## 5.3 Sol yatkınlık: bulgu, neden, çözümler

**Belirti.** Ekran yakalama gözü açıkken evcil hayvan her durağan masaüstünde dar bir sol daire çiziyordu (yaklaşık
−100 °/sn, yarıçap ≈ 40 px). **[ÖLÇÜLDÜ]** (`davranis-arastirmasi.md` §1.1, kapalı döngü, 60 sn koşular)

**Neden, tam beyinde bulundu.** LC10'dan DNa02'ye ana uyarıcı ara nöron **AOTU025**, iki yanda esasen aynı LC10
uyarısını alır (≈13,9 bin ve 13,5 bin mV/sn) ama sağdakine **AOTU041**'den 1,56 kat daha fazla ileri beslemeli
ketleme gelir (297'ye karşı 190 sinaps). Bir LC10 yanını 15,7 Hz sürünce: sol LC10 → sol DNa02 **68 Hz**, sağ LC10
→ sağ DNa02 **27 Hz**; sol AOTU025 30 Hz, sağ 0 Hz ateşler. İki yan birlikte sürülünce AOTU019 karşı DNa02'yi
soldan daha güçlü ketler (216'ya karşı 121 sinaps) ve devre sola kilitlenir (yan başına 20 Hz'de 52'ye karşı 12 Hz).
İki sıçramalı toplam uyarıcı ağırlık hemen hemen eşittir (932 bin ve 922 bin birim): asimetri, eşiğe yakın bir
düğümdeki ketlemededir ve LIF eşiği bunu "hep ya da hiç" farka çevirir. **[ÖLÇÜLDÜ]**; depodaki ayna testi
(`data/probes/steer_symmetry.csv`) 18 Hz sürücüde 83 Hz'e karşı 20,5 Hz, 75 Hz'de 184'e karşı 76,5 Hz gösterir.

**Biyoloji mi?** FlyWire *tek bir* sinektir. Bireylerin elciliği (handedness) vardır, bu yüzden küçük bir asimetri
makuldür (Buchanan ve ark. 2015; Linneweber ve ark. 2020, **[LİTERATÜR]**). *Büyüklük* ise modelden gelir: 0 Hz bazal
ve sert eşik, 1,5 katlık farkı "bir yan açık, bir yan kapalı"ya çevirir. Her durağan sahnede 100 °/sn dönen bir
evcil hayvan gerçekçi bir "solak sinek" değildir. **[ÇIKARIM]**

**Çözümler (hepsi `741f35a` kaydında):**

| Çözüm | Ne | Etki |
|---|---|---|
| **A1** küçük nesne kanalı zamansal yapıldı | LC10 benzeri dedektör eskiden durağan merkez-çevre kontrastına (her ikon ve yazı satırı) tepki veriyordu. Artık kareden kareye değişimi ve 3 sn alışmayı kullanır. | Durağan masaüstü: −100…−103 °/sn → −3…−10 °/sn; kalan değer betikli gezinme ve duvar itmesidir, beyin değil. |
| **A2** sağ-sol simetrik bağlantı seçeneği | Her (öncül tip, ardıl tip, aynı/karşı yan, işaret) grubu, sol ve sağ kopyaları ortalamaya eşit olacak biçimde ölçeklenir; 0,2 ile 5 arası kırpılır; kenar eklenmez ya da silinmez. | Tek yan LC10 15,7 Hz → DNa02 sol/sağ 68/27 Hz, 36/44 Hz olur. **Kenarların %84'ü** (15,1 milyondan 12,6 milyonu) değişir. Kalkış neredeyse oynamaz (GF tam beyinde 69,5 → 68,5 Hz, 15 bin'de 69,5 → 65,5 Hz) ama geri çekilme yanıtı değişir (MDN tam beyinde 11,5 → 14,8 Hz, 15 bin'de 10,2 → 18,0 Hz). |
| **A3** geçici yönlendirme filtresi | `steer_eff = steer − α·EMA(steer)` ([§5.2](Davranış#52-kinematik)). | Gerçekçilik; asimetriyi kaldırmaz, gizler. Yan etki: duran imleci ziyaret azaldı (sorun 14). |

Varsayılan **"individual" (bireysel)** kalır: daha sadık bağlantı haritasıdır ve A1 daireyi zaten bitirdi. Kontrol
penceresi bireysel beynin sola daha kolay döndüğünü belirtir (`3411da5`). Bu sayılar `741f35a`'da alındı; sonraki
`5c2221e` kaydı ölçeklemeyi ve işaret işlemeyi değiştirdi ve yeniden ölçülmedi. `fidelity.py` simetrik katmanlar için
**koşulmadı**; 15 bin simetrik katmanın MDN yanıtı tam simetrik beyinden %22 yüksek. **[ÖLÇÜLDÜ] [AÇIK]**


## Ekran görüntüsü

![Davranış sayfası](images/ui-behaviour.png)

*Kontrol paneli sahte bir motorla ekran dışında çizildi: yerleşim gerçek, sayılar yer tutucudur.*
