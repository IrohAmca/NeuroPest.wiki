> English: [Reinforcement Learning](Reinforcement-Learning)

## 9.1 Bu ne tür öğrenme

Mantar cisimden esinlenmiş, **dopamin kapılı plastisiteyle ilişkisel (klasik) koşullanmadır**; politika ya da değer
öğrenmesi değil: eniyilenen bir eylem seçme döngüsü yok. Sineğin dayandığı durum, o an var olan ipucu örüntüsü için
tek bir skaler **valence**'tır. Buradaki her şey **spike'lı bağlantı haritasının üstünde tasarlanmış bir katmandır**:
FlyWire LIF'inde plastisite ya da nöromodülasyon yok (`engine/params.py`). **[TASARIM]**

```mermaid
flowchart LR
  subgraph Cues["İpuçları, her biri 0 ile 1"]
    c1["yem kokusu x açlık"]
    c2["alarm kokusu"]
    c3["imleç yakın"]
    c4["looming"]
    c5["dokunma"]
  end
  Cues --> PN["PN grupları<br/>ipucu başına 4 düzey"] --> KC["Kenyon hücreleri<br/>en üst yüzde 5 ateşler (APL)"]
  KC -->|"KC → MBON ağırlıkları"| MBON["yaklaşma havuzu<br/>eksi kaçınma havuzu"] --> V["valence -1 ile +1"]
  PAM["PAM = ödül<br/>beslenme x açlık"] -->|"kaçınma tarafını baskılar"| KC
  PPL["PPL1 = ceza<br/>GF, MDN, dokunma, duvar"] -->|"yaklaşma tarafını baskılar"| KC
  V -->|"tahmin çıkarılır"| PAM
  V --> BEH["ürkeklik, yürüme sürücüsü,<br/>yönlendirme kazancı ve işareti"]
```

## 9.2 Aynı katmanın iki kablolaması

| | Rastgele model (varsayılan) | Gerçek FlyWire modeli (isteğe bağlı `NEUROPEST_MB=flywire`) |
|---|---|---|
| Kenyon hücreleri | 2.000, her biri 6 rastgele PN düzeyi okur | `mushroom_flywire.npz`'den **5.177** (iki hemisfer) |
| Çıktı | iki MBON havuzu (yaklaşma / kaçınma) | **96 MBON, 35 tip**; işaret bilindiği yerde literatürden, değilse dopamin eşleşmesinden türetilir |
| PN → KC | 0,5–1,5 rastgele ağırlık | **24.501** gerçek PN → KC sinaps sayısı çifti (426 PN) |
| Dopamin | PAM / PPL1 skaleri | **331 DAN (307 PAM, 16 PPL1)**; MBON başına eşleşme DAN → MBON sinapslarından (1.045 çift) |
| İpucu → PN kimliği | gelişigüzel düzeyler | **varsayım**: yem = DM1/DM2/DM3/DM4 PN'leri; alarm = DA2/DL5/V; imleç = aMe12, MTe32, MTe30, LTe25, MTe40; looming = aMe26, LTe72, MTe37; dokunmanın PN yolu yok |
| Seyrek kod (APL) | en üst %5 | en üst %5 (APL → KC sayıları saklı ama kullanılmıyor) |
| Bellek dosyası | `fly_memory.npz` | `fly_memory_flywire.npz`, sürümlü, imza kontrollü, yalnız öğrenmiş KC satırları kaydedilir |

Gerçek kablolama kipinde gerçek olan: hücreler, KC → MBON ve PN → KC sinaps sayıları ve DAN → MBON eşleşmesi.
**Varsayılan**: hangi PN tipinin hangi ipucunu temsil ettiği, literatür değeri olmayan MBON'ların işareti
(`mbon_sign_src` içinde tutulur), okuma, hızlar, iz ve unutma. MBON → DAN geri beslemesi ve KC → KC döngüleri
modellenmedi.

## 9.3 Öğrenme kuralı

`mushroom.py`, parametreler `MBParams` içinde. **[TASARIM]**

| Mekanizma | Kural / değer |
|---|---|
| Seyrek kod | ipucu düzeyi üzerinde Gauss ayarlı (σ 0,2) PN grupları; en çok sürülen %5 KC ateşler |
| Uygunluk izi | KC izi, τ = 2 sn: pekiştirmeden biraz önce gelen ipucu yine eşleşir |
| Baskılanma | ödül kaçınma MBON'unun KC sinapslarını, ceza yaklaşma MBON'unun sinapslarını baskılar; hız `η = 0,8 /sn` × dopamin × iz × kalan ağırlık |
| Tahmin hatası | dopamin = pekiştirme − 0,8 × ipucunun zaten sahip olduğu valence: öğrenilmiş ipucu öğretmeyi bırakır (engelleme, doyma) |
| Sönme | beklenen ama gelmeyen pekiştirme belleği 0,05 /sn ile geri kazandırır |
| Unutma | tüm ağırlıklar τ = 1.800 sn ile saf duruma gevşer |
| Çıktı | valence = yaklaşma − kaçınma, −1…+1; saf sinekte her ipucu için 0'dır, yani davranış değişmez |
| Adım | her 50 ms |
| Kalıcılık | değiştiyse her 60 sn'de ve çıkışta kaydedilir; "Forget" sıfırlar |

## 9.4 Pekiştirme nereden gelir

| Sinyal | `brain._learn` içindeki kaynak |
|---|---|
| **Ödül (PAM)** | yem kaynağında (ya da çekici kipte imleçte) × açlık; 0,8 sn sönümle tutulur |
| **Ceza (PPL1)** | `max(GF / 30 Hz, MDN / 15 Hz)`, GF spike olayında 1,0, yem kokusu ya da kovalama sırasında bastırılır; **artı duvar çarpmaları** |
| Enjeksiyon kancaları | eğitim kum havuzu için `Runner.inject_reward`, `inject_punish`, `inject_cue_food`, `inject_cue_near` |

## 9.5 Valence davranışı nasıl değiştirir

| Etki | Formül |
|---|---|
| Ürkeklik | × `(1 + 0,8 × korku)`, korku = max(0, −valence); ayrıca × `(1 + 0,5 × uyarılma)` |
| Yürüme sürücüsü | `+ 0,4 × istek`, istek = max(0, valence) |
| Yönlendirme | kazanç `clip(1 + 1,5 v, −1, 2,5)`; negatif kazanç **sürülen yanları değiştirir** (tiksinme uzağa döndürür) |
| Kovalama isteği | `çekme × (1 + istek)` |
| V_motor okuması | `tehdit + istek + kovalama isteği` ve gösterim için dur / yürü / uç-kısa / uç-uzun "vites" |

**Savunma uyarılması** ayrı, yavaş bir durumdur (τ = 30 sn): kalkışta +0,5, geri çekilmede +0,05, donmada +0,02;
ürkekliği en çok %50, yürüme sürücüsünü en çok %30 artırır; Gibson ve ark. 2015'e göre (**[LİTERATÜR]**). Ölçüm
(`741f35a`'da): tam eşikteki bir yaklaşmada (3,83 /sn, 48 tohum) ilk uçuştan sonra 5 sn içinde kalkış olasılığı 28/48
→ **47/48**, 20 sn sonra 42/48. **[ÖLÇÜLDÜ]**

## 9.6 Görsel ipuçları ve görüntüleyici

Görüş açıkken imleç ve looming ipuçları sayılardan kurulmaz. Kenyon hücrelerine ulaşan görsel PN'ler aynı
dedektörlerle, kendi bağlantı haritası alıcı alanları üzerinden sürülür (`VisionDrive.mb_cue`). Bu hücrelerin çoğu 15
bin katmanda yoktur; spike'ları motorda zorlanmaz, yalnız ipucu düzeyi hesaplanır. (Varsayım: imleç grubu LC10 gibi,
looming grubu LC4 gibi davranır.) Canlı bir 3B görüntüleyici (`mb_view3d.py`), Kenyon hücrelerini, MBON'ları,
PAM/PPL1 etkinliğini, seyrek ateşlemeyi ve valence'ı bir beyin tel kafesi üzerinde gösterir. **[TASARIM]**

## 9.7 Denetimin öğrenme hakkında bulduğu

1. **Ceza kısmen kendine göndermelidir.** PPL1'i sineğin *kendi* kaçış tepkisi (GF / MDN hızı) besler. Güçlü kaçış
   böylece güçlü korku öğretir; gerçek koşullanmada ceza, dışarıdan gelen zararlı bir uyarandır.
2. **Duvar çarpmaları imleçten korkmayı öğretir.** Varsayılan duvar acısıyla 90 sn'de 12–16 çarpma hiç geri adım
   üretmedi, ama yakındaki imleç için öğrenilen değer **−0,41 / −0,42**'ye düştü; duvar acısı 0 iken 0 kaldı.
   README bunun sineği kenarlardan kaçınmaya eğittiğini söyler; ölçülebilir etkisi acıyı o an *hangi ipucu varsa*
   ona bağlamaktır. Biyolojik olarak sinekler kenarı tercih eder (tigmotaksis) ve temas nosisepsiyon değildir.
   **[ÖLÇÜLDÜ] AÇIK**
3. **Varsayılan imleç = yem.** Çekici kipte sinek imleçte her 3 sn'de bir "besleniyor"; bu, imleç ipucuna PAM ödülü
   yazar ve ona doğru yönlendirme kazancı 2,5 kata çıkabilir. Varsayılan evcil hayvan imleç kovalayandır, imleçten
   kaçan değil. **[ÖLÇÜLDÜ] AÇIK** (sahibin kararı bekleniyor: "varsayılan ürken mi, kovalayan mı olsun?")
4. **MBON → davranış bağlantıları tasarımdır.** Gerçek MBON'lar öncül motor bölgelere (LAL, merkezî kompleks)
   uzanır; bu eşleme kurulmadı ve kod da bunu söyler.

Test kapsamı: `tests/test_mushroom.py` (17), `test_mushroom_flywire.py` (19, küçük sahte veri kümesinde),
`test_mb_vision.py` (6), `test_metabolism.py` (5), `test_pheromone.py` (9).


## Ekran görüntüleri

![Öğrenme ve bellek sayfası](images/ui-learning.png)

*Kontrol paneli sahte bir motorla ekran dışında çizildi: yerleşim gerçek, sayılar yer tutucudur.*

![3B Mantar Gövdesi, anatomi modu](images/mushroom-body-3d-anatomy.png)

*Yerleşik 3B görüntüleyici, anatomi modu: FlyWire verisinden Kenyon hücreleri, MBON uçları ve dopamin kümeleri.*

![3B Mantar Gövdesi, değerlik modu](images/mushroom-body-3d-valence.png)

*Değerlik modu, sentetik ve örnekleyici KC ağırlıklarıyla çizildi. Eğitilmiş bir bellek değildir.*
