# Feromon ve Koku

> English: [Pheromone and Olfaction](Pheromone-and-Olfaction)

NeuroPest sineğe iki bileşenle koku duyusu verir: masaüstü üzerinde görünmez bir koku alanı ve onu birkaç piksel arayla örnekleyen iki anten (`neuropest/pheromone.py`). Sinek güçlü olan tarafa döner; buna **tropotaksis** denir.

```mermaid
flowchart LR
    SRC["Yiyecek kaynakları<br/>(masaüstünde 7 görünmez Gauss)"] --> FLD["Koku alanı<br/>c(x, y)"]
    CUR["İmleç kokusu<br/>çekici · itici · yok"] --> FLD
    BRD["Kenar itmesi<br/>ince görünmez pay"] --> FLD
    FLD --> AL["Sol anten<br/>(yön − 0,55 rad, 12 px)"]
    FLD --> AR["Sağ anten<br/>(yön + 0,55 rad, 12 px)"]
    AL --> D["Δ = sağ − sol"]
    AR --> D
    D -- "× açlık" --> ST["LC10 / DNa02 yönlendirme eğilimi (Hz)"]
    AL --> T["ortalama konsantrasyon"]
    AR --> T
    T -- "× açlık" --> WK["yürüme sürücüsü (DNp09)"]
```

## Alan

- Her kaynak, 2,5 σ'da sonlu kesimi olan bir **Gauss lekesidir**; uzaktaki sinekler için maliyet sıfırdır.
- Kaynaklar **görünmezdir**: yalnızca sineğin bir noktaya yürüyüp beslendiğini görürsünüz.
- Sinek bir kaynağa ulaşınca onu **yer**: kaynak kaybolur ve ekranda başka bir yerde yenisi doğar; yaklaşık yedi kaynak korunur.
- İmleç de koku kaynağı olabilir (Pheromones & Odor sekmesi): *çekici* (sinek takip eder ve üstüne konar), *itici* (kaçar) ya da *yok*.
- İnce, görünmez bir **kenar itmesi** payı sineğin ekran dışına kaymasını önler.

![Feromon ve koku sekmesi](images/ui-pheromones.png)

*Kontrol paneli ekran dışında, yer tutucu sayılarla çizildi.*

## Konsantrasyondan yönlendirmeye

1. Alan iki anten ucunda örneklenir: `al`, `ar` (her biri çekici ve itici bileşenlerle).
2. `phero_steer = Δçekici × 180 − Δitici × 220` (Hz, pozitif sağa döner).
3. `phero_drive` ortalama çekici, `phero_repel` ortalama itici konsantrasyondur.
4. Beyinde ikisi de **açlıkla** çarpılır; tok sinek yemek kokusunu yok sayar.
5. Yönlendirme, imleç yönünün kullandığı aynı LC10 → DNa02 yolundan geçer; koku ve görme tek bir yönlendirme devresini paylaşır.

## Diğer katmanlarla etkileşim

| Durum | Sonuç |
|---|---|
| Aç + yemek kokusu var | Yürüme eğilimi artar, yiyeceğe giderken yaklaşma kaçışı ve geri çekilme bastırılır |
| Kaynağa ulaşıldı | Hortum uzatma, beslenme (+0,35 enerji), açsa PAM ödülü |
| Güçlü itici koku (> 0,6) | Kimyasal alarm sayılır: Giant Fiber yolunu (kalkış) sürer |
| Öğrenilmiş değerlik ≠ 0 | Yönlendirme kazancını ölçekler: istediğine doğru, korktuğundan uzağa |

## Dürüst sınırlar

Gerçek koku alma ORN'ler, anten lobu ve yan boynuz üzerinden işler. Burada koku alanı, görme ve yönlendirmeyle aynı girdi gruplarından konnektoma girer. Bu bir tropotaksisin davranışsal modelidir, koku yolunun simülasyonu değildir.
