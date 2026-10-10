![NeuroPest demosu](images/demo.gif)

# NeuroPest Wiki (Türkçe)

> English version: [Home](Home).

**NeuroPest**, davranışı senaryoyla değil, meyve sineğinin (*Drosophila melanogaster*) beyninin **FlyWire v783** konnektomundan kurulmuş sızıntılı entegre-ve-ateşle (LIF) simülasyonundan okunan bir masaüstü sinek evcil hayvanıdır (138.639 nöron, 15,1 milyon sinaps). Fare imleci, ekran içeriği, yemek kokusu ve açlık gerçek duyu nöronları üzerinde ateşlemelere dönüşür; sineğin ne yapacağı gerçek inen (descending) nöronlardan çözülür.

> Bu wiki parçaların nasıl birbirine bağlandığını, yolda karşılaştığımız sorunları ve vardığımız çözümleri anlatır.

## Buradan başlayın

| Sayfa | Cevapladığı soru |
|---|---|
| [Mimari](Mimari) | Hangi süreçler ve modüller var, imleç hareketi nasıl kanat çırpmaya dönüşüyor |
| [Katmanlar](Katmanlar) | Sinyal yolu: duyu girdisi → projeksiyon nöronları → konnektom → inen nöronlar → davranış |
| [Pekiştirmeli Öğrenme](Pekiştirmeli-Öğrenme) | Mantar Gövdesi katmanı: tahmin hatası olarak dopamin, değerlik, sönme, kalıcılık |
| [Açlık ve Metabolizma](Açlık-ve-Metabolizma) | Enerji bütçesi, açlık kapısı, yiyecek arama ve beslenme |
| [Feromon ve Koku](Feromon-ve-Koku) | Görünmez koku alanı ve iki antenle yönelme (tropotaksis) |
| [Görme](Görme) | Bileşik göz geometrisi, ekran yakalama, yaklaşma ve küçük nesne dedektörleri |
| [Sorunlar ve Çözümler](Sorunlar-ve-Çözümler) | Ne bozuldu, neden, neyle düzeldi |
| [Veri ve Atıf](Veri-ve-Atıf) | FlyWire lisansı, atıflar, depoda olanlar ve olmayanlar |

## Fikir tek şemada

```mermaid
flowchart LR
    W[Dünya<br/>imleç · ekran pikselleri · yemek kokusu · duvarlar] --> S[Duyusal kodlama<br/>gerçek duyu nöronlarına<br/>Poisson ateşlemeleri]
    H[Açlık] --> S
    S --> C[FlyWire LIF<br/>konnektomu<br/>15 bin nöronluk katman]
    C --> D[İnen nöronlar<br/>GF · MDN · DNa02 · DNp09 · aDN]
    D --> B[Davranış durumu<br/>uç · geri çekil · don · temizlen · yürü · dur]
    B --> F[Sinek gövdesi<br/>konum · yön · animasyon]
    F --> W
    M[Mantar Gövdesi<br/>değerlik öğrenmesi] <--> C
    M --> D
```

## Durum

- Yazım anındaki sürüm: **v0.5.2** (güncel sürüm için [README](https://github.com/IrohAmca/NeuroPest#readme)).
- Birincil hedef Windows'tur (ekran yakalama GDI `BitBlt` kullanır).
- Kod lisansı: PolyForm Noncommercial 1.0.0. FlyWire verisi: CC BY-NC 4.0. Bkz. [Veri ve Atıf](Veri-ve-Atıf).

[Kaynak kod](https://github.com/IrohAmca/NeuroPest) · [Sürümler](https://github.com/IrohAmca/NeuroPest/releases) · [Kaynakça](https://github.com/IrohAmca/NeuroPest/blob/main/REFERENCES.md)
