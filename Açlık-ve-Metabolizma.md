> English: [Hunger and Metabolism](Hunger-and-Metabolism)

`metabolism.py`, arayüz sürecinde bir sayaç. **[TASARIM]**

| Öğe | Değer |
|---|---|
| Enerji | 0 (aç) … 1 (tok); başlangıç 0,65, yani açlık 0,35 ile başlar |
| Dinlenme / temizlenme / donmada yakma | 0,005 /sn (doluyken ≈ 200 sn) |
| Yürürken ya da geri çekilirken yakma | 0,015 /sn (≈ 67 sn) |
| Uçuşta yakma | 0,080 /sn (≈ 12,5 sn; dinlenmenin 16 katı) |
| Beslenme | yenen her yem kaynağı için +0,35 |
| Hız çarpanı | 0,2 ile 3,0 (arayüz) |
| Açlık | `1 − enerji`; metabolizma kapalıysa açlık sabit 1 ("legacy perpetual hunger") |

Boşalma süreleri sabitlerden yapılan aritmetiktir. Gerçek sinekler günlerce dayanır; bu, evcil hayvan ölçeğine
bilinçli bir hızlandırmadır. **[ÇIKARIM]**

**Açlığın gerçekte yaptığı** (`brain._drive`, `_learn`):

1. **Kokuyu kapılar.** Etkin koku sürücüsü = koku × açlık; tok sinek kokuyu umursamaz.
2. **Ödülü kapılar.** Mantar cisme giden dopamin ödülü `at_target × açlık`'tır (Krashes ve ark. 2009'a göre,
   **[LİTERATÜR]**); yani tok sinek yemekten bir şey öğrenmez.
3. **Yürüme sürücüsünü yalnız koku üzerinden artırır:** `yürüme eğilimi + 0,65 × koku × açlık + 0,4 × öğrenilmiş
   istek`. Açlığın kendisi evcil hayvanı daha çok yürütmez. README'deki "starvation drives DNp09 hyperactivity"
   yalnız koku varken doğrudur. **[ÖLÇÜLDÜ]** (`motor-asamalari-inceleme.md`, `p_bouts.py`)
4. **Koku varken kaçışı bastırır** ([§8.4](Feromon-ve-Koku#84-kaçış-kapısı-ve-kapsadığı-alan)); en büyük yan etki budur.

Beslenme: yenen kaynak +0,35 enerji, yüzen bir "+Reward" ve zümrüt yeşili bir kese parıltısı verir. Tepsi simgesi
açlık yüzdesini taşır; kontrol penceresinde Feed ve Starve düğmeleri vardır.

Denetimden gözlem: uçuşta 16 kat yakma ve yemi ıskalayan uçuşlarla ([§10](Sorunlar-ve-Çözümler#10-karşılaşılan-sorunlar-ve-ne-yaptık), sorun 18) evcil hayvan enerjisini uçarak
harcayıp aç kalabilir. **[ÖLÇÜLDÜ]** (4 denemenin 4'ünde 20 sn'de yem yenmedi, enerji 0,00)


## Ekran görüntüsü

![Açlık denetimli davranış sayfası](images/ui-behaviour.png)

*Kontrol paneli sahte bir motorla ekran dışında çizildi: yerleşim gerçek, sayılar yer tutucudur.*
