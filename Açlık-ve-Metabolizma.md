# Açlık ve Metabolizma

> English: [Hunger and Metabolism](Hunger-and-Metabolism)

Sineğin iç bir enerji deposu vardır (`neuropest/metabolism.py`). Nöron *olmayan* tek durum budur: GUI sürecinde yaşar ve beyne [0, 1] aralığında tek bir sayı, açlık sürücüsü olarak gönderilir.

```mermaid
flowchart LR
    ST["Davranış durumu<br/>(dur · temizlen · yürü · geri çekil · uç)"] -- "yakma hızı" --> EN["Enerji 1,0 → 0,0"]
    FD["Koku kaynağında beslenme<br/>+0,35 enerji"] --> EN
    EN -- "açlık = 1 − enerji" --> HG{"Açlık kapısı"}
    HG --> OLF["Koku duyarlılığı<br/>(sürücü ve yönlendirme × açlık)"]
    HG --> WALK["DNp09 yürüme eğilimi<br/>→ yiyecek arama"]
    HG --> RW["PAM ödülü<br/>(yalnızca açken öğrenme)"]
```

## Enerji bütçesi

| Durum | Saniyede yakım | Doludan boşalma süresi | Not |
|---|---:|---|---|
| Dur / temizlen | 0,005 | ≈ 200 sn | Bazal hız |
| Yürü / geri çekil | 0,015 | ≈ 65 sn | Bazal hızın 3 katı |
| Uç | 0,080 | ≈ 12,5 sn | **Bazal hızın 16 katı**: kaçış pahalıdır |
| Beslenme | kaynak başına +0,35 | | En fazla 1,0 |

Kontrol panelindeki hız çarpanı (0,2× – 3,0×) tüm yakım hızlarını ölçekler.

## Açlık neyi değiştirir

| Katman | Tok | Aç |
|---|---|---|
| Koku alma | Yemek kokusu yok sayılır (sürücü × açlık = 0) | Koku sineği çeker: çekim ve tropotaksis yönlendirmesi açlıkla ölçeklenir |
| Hareket | Dinlenir, temizlenir | DNp09'a ek tonik sürücü → aşırı hareketlilik ve yiyecek arama |
| Tehdit tepkisi | Normal yaklaşma kaçışı ve geri çekilme | Sinek yiyeceğe giderken yemek kokusu yaklaşma kaçışını ve geri çekilmeyi bastırır |
| Öğrenme | Beslenme pekiştirmez | Beslenme PAM ödülünü tetikler (Krashes ve ark. 2009) |
| Görünüm | Sakin | Beslenirken hortum uzatma, zümrüt rengi kese parlaması ve yüzen "+Reward" |

Canlı açlık yüzdesi tepsi ipucunda da görünür; kontrol panelinde deneyler için anlık **Feed** ve **Starve** düğmeleri vardır.

![Davranış sekmesi](images/ui-behaviour.png)

*Kontrol paneli ekran dışında, yer tutucu sayılarla çizildi.*

## Tasarım notları

- Metabolizma kapatıldığında modül sabit 1,0 açlık bildirir; bu, özgün her zaman yiyecek arama davranışıdır.
- Enerji modeli bilerek basit ve yavaştır (saniyeler değil dakikalar), böylece evcil hayvan sürekli beslenmeden masaüstünde hayatta kalır.
- Uçuş bilerek pahalıdır (bazal hızın 16 katı): tekrarlanan kaçışlar depoyu hızla tüketir.
