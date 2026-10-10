# Pekiştirmeli Öğrenme

> English: [Reinforcement Learning](Reinforcement-Learning)

FlyWire devresinde **plastisite ve nöromodülasyon yoktur**; bu yüzden öğrenme konnektomun kendisinden çıkamaz. NeuroPest bunu, sinek Mantar Gövdesi'nin yapısını taşıyan küçük, bilinçli olarak tasarlanmış bir katman olarak ekler (`neuropest/mushroom.py`). Beyne yalnızca çıktısı, −1 ile +1 arasında bir *değerlik* geri verilir.

```mermaid
flowchart LR
    CUE["İpuçları<br/>yemek kokusu · imleç yakın · yaklaşma · dokunma"] --> PN["Projeksiyon nöronları"]
    PN -- "KC başına ~6 rastgele PN" --> KC["Kenyon hücreleri<br/>seyrek kod (APL ilk birkaç yüzdeyi tutar)"]
    KC -- "plastik sinapslar" --> APP["Yaklaşma MBON'u"]
    KC -- "plastik sinapslar" --> AV["Kaçınma MBON'u"]
    APP --> VAL(("değerlik<br/>= yaklaşma − kaçınma"))
    AV --> VAL
    REW["Ödül (PAM)<br/>açken beslenme"] -- "KC→kaçınma'yı zayıflatır" --> AV
    PUN["Ceza (PPL1)<br/>duvar çarpması · tehdit"] -- "KC→yaklaşma'yı zayıflatır" --> APP
    VAL -- "tahmin hatası:<br/>pekiştirme − değerlik" --> REW
    VAL --> BRAIN["Beyin sürücüsü<br/>yürüme eğilimi · yönlendirme işareti · ürkeklik"]
```

## Nasıl öğrenir

| Mekanizma | Ne yapar | Kaynak |
|---|---|---|
| **Seyrek kodlama** | Genel bir engelleyici birim (APL) Kenyon hücrelerinin yalnızca ilk birkaç yüzdesini aktif tutar; her ipucu kendi kodunu alır | Turner 2008; Caron 2013 |
| **Üç faktörlü plastisite** | Bir dopamin nöronu KC→MBON sinapslarını yalnızca kısa süre önce aktif olan KC'ler için zayıflatır (uygunluk izi) | Aso 2014; Hige 2015 |
| **Zıt bölmeler** | Ödül (PAM) kaçınma MBON'unu, ceza (PPL1) yaklaşma MBON'unu zayıflatır | Aso 2014 |
| **Tahmin hatası** | Dopamin sinyali *pekiştirme eksi ipucunun zaten sahip olduğu değerlik*tir; tamamen beklenen bir sonuç hiçbir şey öğretmez (engelleme, doyma) | MBON → DAN geri beslemesi |
| **Sönme** | Beklenen ama gelmeyen pekiştirme, yavaş unutmanın üstüne anıyı aktif olarak geri alır (`eta_ext`) | |
| **Açlık kapısı** | Ödül açlığa bağlıdır: tok sinek yemekten öğrenmez | Krashes 2009 |

## Değerlik ne yapar

| Değerlik | Etki |
|---|---|
| **V > 0** (istek) | Daha fazla ileri yürüme sürücüsü ve ipucuna çekim |
| **V < 0** (korku) | Daha yüksek ürkeklik, ipucundan uzağa yönlenme, savunma kalkışı |
| **V = 0** (deneyimsiz) | Davranış değişmez: deneyimsiz sinek yalın konnektom gibi davranır |

## İki bağlantı modu

- **Rastgele (varsayılan):** rastgele PN bağlantılı yaklaşık 2.000 Kenyon hücresi; konnektomda kaliks de böyle görünür. 50 ms'lik bir adım onlarca mikrosaniyeye mal olur.
- **Gerçek FlyWire bağlantısı (isteğe bağlı, `NEUROPEST_MB=flywire`):** 5.177 Kenyon hücresi, 96 MBON (35 tip) ve gerçek PAM / PPL1 innervasyonu; `tools/build_mushroom.py` ile kurulur.

Görme etkinken Kenyon hücrelerine ulaşan görsel projeksiyon nöronları (imleç için aMe12, MTe32, MTe30, LTe25, MTe40; yaklaşma için aMe26, LTe72, MTe37) aynı retinotopik dedektörlerden, konnektom alıcı alanları üzerinden sürülür. Bu hücrelerin neyi kodladığı iyi bilinmediğinden bu eşleme açık bir varsayımdır.

## Bellek ve araçlar

- Öğrenilen ağırlıklar açılışlar arasında `data/memory/fly_memory.npz` dosyasında saklanır (FlyWire modunda `fly_memory_flywire.npz`).
- **Learning & Memory** sekmesinden ödül / ceza verebilir, yemek ya da imleç ipucu oynatabilir, değerliği izleyebilir ve *Reset Memory (Amnesia)* yapabilirsiniz.

![Öğrenme ve bellek sekmesi](images/ui-learning.png)

*Kontrol paneli ekran dışında, yer tutucu sayılarla çizildi.*

## 3B Mantar Gövdesi görünümü

Yerleşik 3B görüntüleyici, FlyWire Mantar Gövdesi'nin gerçek hücrelerini (Kenyon hücre somaları ve akson yolları, MBON uçları, dopamin kümeleri) uzayda gösterir ve öğrenilmiş değerliğe, plastisiteye, anatomiye ya da canlı etkinliğe göre renklendirir.

![3B Mantar Gövdesi, anatomi modu](images/mushroom-body-3d-anatomy.png)

![3B Mantar Gövdesi, örnek ağırlıklarla değerlik modu](images/mushroom-body-3d-valence.png)

*Değerlik modu sentetik, örnekleyici KC ağırlıklarıyla gösterilmiştir; eğitilmiş bir bellek değildir.*

## Henüz modellenmeyenler

KC→KC döngüleri ve ikinci derece koşullanma; bölme başına ayrı zaman ölçekleri.
