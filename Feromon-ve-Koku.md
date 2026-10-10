> English: [Pheromone and Olfaction](Pheromone-and-Olfaction)

## 8.1 Ne olduğu

`pheromone.py`, bir feromon modeli değil, **yapay bir yem kokusu alanıdır**: sonlu kesmeli Gauss kaynaklar, iki sanal
anten tarafından örneklenir. Ad tarihseldir. **[TASARIM]**

| Öğe | Değer |
|---|---|
| Kaynaklar | kullanılabilir ekran alanında rastgele 7 görünmez yem kaynağı (80 px pay) |
| Kaynak biçimi | `güç × exp(−d² / (2 · 0,4 · R²))`, R rastgele 190–250 px, 2,5 R'de kesilir |
| Tüketim | sinek ölçeği × 28 px içinde kaynak yenir; 6'dan az kaldığında başka yerde yenisi doğar |
| Antenler | gövdeden sinek ölçeği × 12 px uzakta, yönelimden ±0,55 rad iki örnekleme noktası |
| İmleç | yarıçapı 200 px ek bir kaynak: **çekici** (varsayılan), itici ya da yok |
| Kenar | sinek ölçeği × 30 px'lik isteğe bağlı itme bandı, güç 0,4 |
| Yönlendirme | `phero_steer = ΔC_çekici × 180 − ΔC_itici × 220` Hz, **LC10** sürücüsüne eklenir (`ph_r`, `ph_l`) |

## 8.2 Koku devreye nasıl ulaşır

Döngüde bir koku yolu yoktur. Sağ-eksi-sol derişim farkı LC10 yönlendirme girdisine eklenir; yani koku yönlendirmesi
görsel küçük nesne yolundan LC10 → AOTU → DNa02 gider. Hayvanda koku LC10 üzerinden gitmez. **[TASARIM]**, `brain.py`
`_drive`. Öğrenilmiş valence hem imleç hem koku yönlendirmesini çarpar ve negatifse işaretini çevirir.

## 8.3 Kokunun başka yerlerde yaptığı

* Ortalama derişim × açlık → yürüme eğilimi, kovalama isteği (uzun kip uçuş) ve mantar cisim yem ipucu.
* İtici derişim → geri çekilme girdisi (birim başına 8 Hz) ve 0,6'nın üstünde doğrudan kalkış sürücüsü
  (LPLC2/LC4'e `(itici − 0,6) × 200` Hz).
* Sinek, istenen bir hedefe (koku × açlık > 0,25, hedefte değil, tehdit yok) yürürken biriken kovalama isteği 1'e
  ulaşınca **LPLC2/LC4'e 80 Hz** verir: "gönüllü" uçuş Giant Fiber kaçış yolunu yeniden kullanır.

## 8.4 Kaçış kapısı ve kapsadığı alan

Koku × açlık > 0,05 olunca kod looming sürücüsünü, geri çekilme sürücüsünün yaklaşma hızı terimini ve donma
girdisini sıfırlar (yalnız alarm kokusu kısmı kalır). Fikir: yem kaynağındaki bir nesne yırtıcı değildir.
**[TASARIM]** Ölçülen kapsam: **[ÖLÇÜLDÜ]** (`p_coverage.py`, 1920 × 1040 ekran, 7 kaynak, 200 rastgele yerleşim)

| Açlık | Kaçışın kapalı olduğu ekran payı (ort., min–maks) |
|---|---|
| 0,20 | %50 (34–65) |
| 0,35 (başlangıç) | %59 (38–79) |
| 0,60 | %66 (41–88) |
| 1,00 | %71 (43–93) |

Varsayılan imleç kipiyle ("çekici", ki yaklaşma hızını da 0 gönderir) birleşince varsayılan ayarlar evcil hayvanı
400, 800 ve 1.500 px/sn'de **18 denemenin 18'inde kaçırmadı**; koku kapalıyken tüm denemelerde kalkış oldu
(`p_escape_defaults.py`, hücre başına 6 tohum). Gerçek sineklerin yem yakınında kaçışı bastırıp bastırmadığı belirsiz;
denetim "tamamen kalkar" diyen bir kaynak bulamadı (**[ÇIKARIM]**, aranmadı). **[AÇIK]**

## 8.5 Koku yönü modelden çıkar mı? Olumsuz sonuç

Deney: tam beyin (138.639 nöron, bireysel, CPU), gerçek yem kokusu reseptör nöronları ORN_DM1–DM4 sürülerek (116 sol,
107 sağ). **[ÖLÇÜLDÜ]** (`motor-asamalari-inceleme.md` §4c; `p_olf*.py` betikleri proje kitaplığında)

1. **Koku sistemi kilitleniyor.** Girdi yokken sessiz; tek antende 2 Hz koku yem PN'lerini yaklaşık 250 Hz'e,
   yaklaşık 9.500 nörona ve 163–167 inen nörona çıkarır. 2 Hz ile 80 Hz birbirine benzer (şiddet kayboluyor). 5
   Hz'lik 0,3 sn'lik bir darbe 1,5 sn sonra hâlâ etkin (9.549 nöron): anten lobunda ve ötesinde kendini besleyen bir
   döngü. ORN çıkış sinapslarını 0,2–0,5 kat zayıflatmak yardım etmez.
2. **Yön PN'lerde ve lateral boynuzda var, inen nöronlarda yok.** Koku tarafındaki PN'ler %12–14 daha hızlı ateşler
   (248'e karşı 216 Hz); bu, ORN'lerin iki yana da gitmesiyle uyumludur. 1.299 inen nöron tipinin hiçbiri koku
   tarafını tutarlı izlemez; koku tarafından bağımsız olarak DNa02 sola kilitli kalır (≈55 Hz'e karşı 0).
3. **Uyum eklemek kısmen yardım eder, yönü getirmez.** Spike-sıklığı uyumu (+2 mV / 300 ms) ve kısa süreli ORN → PN
   baskılanması kilitlenmeyi bırakır. Güçlü uyum (+5 mV, 1 sn) kilitlenmeyi bitirir ve kısa bir başlangıç tepkisi
   verir (PN 98 Hz, 200 ms'de söner): "koku arttı" sinyali nöronlardan çıkabilir, ama inen nöronlarda yine tutarlı bir
   yan bilgisi yok.

**Sonuç.** Bu kablolama ve bu nöron modeliyle koku yönü ortaya çıkmaz. Sorun kablolama değil (yön PN'lere kadar
geliyor); nöron modeli anten lobunu dengede tutan mekanizmalardan yoksun: uyum, sinaptik baskılanma ve ketleyici
kazanç kontrolü (Olsen ve Wilson 2008, **[LİTERATÜR]**). Koku yönlendirmesi tasarlanmış bir girdi olarak kalır.
**[AÇIK]**

## 8.6 Kokuya yönelme neden zayıftı, deneylerde ne düzeltti

300 px ötedeki tek yem, 25 sn, 6 tohum: sol ya da sağda **6'da 0 yedi**, her iki enerji düzeyinde. Sebepler: iki anten
yalnız 12 px aralıklı, bu yüzden LC10'daki sağ-sol farkı 1–3 Hz (DNa02'nin fark edeceği düzeyin altı); açlık çarpanı
onu daha da küçültür (başlangıçta × 0,35); rastgele gezinme dönüşleri (±0,75 rad/sn) onu bastırır; ve "kovalama"
uçuşu (GF üzerinden) yemi 580–775 px ıskalar. Gerçek sinekler uzakta çoğunlukla iki antenle değil, derişimi zaman
içinde karşılaştırarak ve rüzgârla yön bulur (Álvarez-Salvado ve ark. 2018, **[LİTERATÜR]**). **[ÖLÇÜLDÜ]**

Deneysel kurallar (yalnız ölçüm betiğinde, depo değişmedi), yem 4 yönde, her biri 6 tohum (/24 yedi):

| Değişiklik | Bireysel beyin |
|---|---:|
| Mevcut | 1 |
| Sağ-sol oranı, 15 Hz | 1 |
| Sağ-sol oranı 60 Hz, kovalama uçuşu kapalı | 3 |
| **Zamansal kural** (koku artarken gezinme × 0,3, azalırken × 1,5) | 12 |
| Zamansal kural + kovalama uçuşu kapalı | **24** (medyan 4,4–11 sn) |

İşe yarayan kural **tasarlanmıştır** ve bağlantı haritasından geçmez; birleştirilmedi. **[AÇIK]**


## Ekran görüntüsü

![Feromon ve koku sayfası](images/ui-pheromones.png)

*Kontrol paneli sahte bir motorla ekran dışında çizildi: yerleşim gerçek, sayılar yer tutucudur.*
