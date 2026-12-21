# Katkı Rehberi — BalistikCAD 3D

BalistikCAD 3D'ye katkı vermek istediğin için teşekkürler! Lütfen başlamadan önce bu dosyayı sonuna kadar oku.

---

## 1. Altın Kurallar

1. **Kaynak göster.** Yeni bir fiziksel model ya da sabit eklerken denklemi, değişkenleri ve sabitin kaynağını (standart, makale, açık veri) PR açıklamasına ve gerekiyorsa README'ye yaz.
2. **Testi koru.** Yeni bir davranış eklediysen `runAllTests()` içine bir kabul testi ekle; mevcut testleri gevşetme.
3. **Tek dosya, sıfır bağımlılık.** [`index.html`](index.html) tek başına, internetsiz açılabilmeli. CDN, npm paketi, harici font/görsel, build adımı eklenmez. WebGL **1** ile uyumluluk korunur.
4. **SI birimleri.** Fizik motorunda tüm hesaplar m, kg, s, N, Pa, J, K (°C yalnızca gösterimde) birimleriyle yapılır. Arayüzde mm, g, MPa gösterilebilir ama dönüşüm fonksiyonun girişinde yapılır (bkz. `runSimulation` başı).
5. **Kapsam.** Proje şematik bir simülatördür. Gerçek üretim ölçüsü, imalat çizimi, STL/STEP çıktısı veya gerçek bir silaha ait teknik veri **eklenmez**.

---

## 2. Katkı Akışı

```mermaid
flowchart LR
    A["Issue aç / görev seç"] --> C["index.html içinde uygula"]
    C --> D["T1–T10 + yeni testleri kontrol et"]
    D --> E["README / ekran görüntülerini güncelle"]
    E --> F["Pull Request"]
```

1. **Issue:** Yapmak istediğin değişikliği bir GitHub Issue olarak aç ya da var olan bir issue'yu üstlen.
2. **Branch:** `main`'den yeni bir branch aç:
   - `feat/yan-ruzgar`: yeni özellik
   - `fix/t3-tepe-kuvvet`: hata düzeltme
   - `docs/readme`: yalnızca dokümantasyon
3. **Kod:** [`index.html`](index.html) içinde uygula (bkz. Bölüm 3). Yeni fiziksel modelde denklemi, sabitlerin kaynağını, parametre aralığını ve yeni kabul testini (T7, T8 …) ekle.
4. **Doğrulama:** Bölüm 4'teki kontrol listesini uygula.
5. **Pull Request:** Bölüm 5'teki şablonla PR aç.

---

## 3. Kod Yapısı ve Stil

`index.html` içindeki `<script>` bloğu numaralı bölümlere ayrılmıştır:

| Bölüm | İçerik | Önemli fonksiyonlar |
|---|---|---|
| 1. Presets & State | Hazır profiller, görünüm durumu | `PRESETS`, `params`, `viewState` |
| 2. Physics Engine | İç balistik, sürgü, termal, dış balistik | `runSimulation`, `computeExternalBallistics` |
| 3+. Geometri | Prosedürel mesh üretimi | `buildHollowTubeX`, `buildHelicalRifling`, `rebuildCadGeometry` |
| WebGL | Shader'lar ve çizim | `initWebGL`, `render3D`, `drawLitMesh`, `drawGasMesh` |
| Overlay & Grafikler | Ölçü çizgileri, 2D grafikler | `renderCadOverlay`, `renderCharts`, `drawDualPlot` |
| 8. UI & Ana döngü | Kaydırıcılar, CSV, `tick` | `recomputeAll`, `tick` |

**Stil kuralları:**
- Vanilla JS, `'use strict'`, `const`/`let` (asla `var`). Mevcut 2 boşluk girintisini koru.
- Fizik sabitlerini sihirli sayı olarak gömme; `runSimulation` başındaki sabit bloğuna anlamlı bir adla ve **birim yorumuyla** ekle (`const cpSteel = 490.0; // J/(kg*K)`).
- Yeni bir ODE varsa mevcut RK4 desenini kullan (k1–k4). Zaman adımını yorumda belirt.
- Fizik motoru DOM'a dokunmaz: `runSimulation` saf bir fonksiyon gibi davranmalı (girdi `params`, çıktı `frames` + `summary`).
- Kullanıcıya görünen metinler **Türkçe + İngilizce**; dinamik metin `T(tr, en)`, sabit metin `I18N_STATIC` ile çevrilir. Kod tanımlayıcıları İngilizce olabilir.
- Mevcut yorumları ve açıklamaları silme; değiştirdiğin kodun yorumunu güncelle.

---

## 4. Doğrulama Kontrol Listesi

PR açmadan önce aşağıdakileri kontrol et:

- [ ] `index.html` dosyası Chrome **ve** Firefox'ta doğrudan (`file://`) açılıyor, konsolda hata yok.
- [ ] **Otomatik Doğrulama:** Üst menüdeki `Test (T1–T10)` butonuna basıldığında tüm testler yeşil (**✓ TÜM KABUL TESTLERİ BAŞARILI (10/10 PASS)**) veriyor (veya DevTools konsolunda `runAllTests().allPass === true`).
- [ ] 4 hazır profilin hepsi `Ateşle` ile çalışıyor; Tekli / 3'lü / Seri (6) ve Closed / Open modlarının hepsi deneniyor.
- [ ] **T1:** $L$ arttıkça $v_0$ artıyor ve Parametre Tarama grafiğinde azalan marjinal getiri görünüyor.
- [ ] **T2:** KPI panelindeki iş–enerji hatası %1'in altında.
- [ ] **T3:** Fren verimi arttıkça toplam geri tepme itkisi ve tepe gövde kuvveti düşüyor, sürgü strokunu tamamlıyor.
- [ ] **T4:** Open-Bolt tepe kuvveti Closed-Bolt'tan düşük; 5.56mm, $N_{pre}=110$ için Closed-Bolt cook-off uyarısı veriyor, Open-Bolt vermiyor.
- [ ] **T5:** Çoklu atışta her atış ayrı kovan fırlatıyor, RPM görünüyor.
- [ ] **T6:** Tüm kaydırıcılar uç değerlerdeyken (min/max) `NaN`/`Infinity` yok, grafikler bozulmuyor.
- [ ] **T10:** Sonuçlar sayfasındaki `Menzil kartı (CSV)` butonu 0–800 m arası 50 m aralıklı 17 satırlık CSV indiriyor; 100/300/500 m satırları dış balistik tablosuyla aynı, `NaN` yok (9mm'de satırlar merminin ulaştığı yerde biter).
- [ ] CSV dışa aktarımı açılıyor ve sütun başlıkları değişmedi (`t_ms, shot, phase, pressure_MPa, proj_pos_mm, proj_vel_ms, bolt_pos_mm, recoil_force_N, chamber_temp_C`).
- [ ] Değişiklik README'deki doğrulama tablosundaki sayıları etkiliyorsa tablo güncellendi.

> [!TIP]
> Sayısal değerleri tarayıcı dışında hızlıca kontrol etmek için `PRESETS` ve fizik motoru fonksiyonlarını geçici bir `.js` dosyasına kopyalayıp `node` ile çalıştırabilirsin. Bu dosyaları repoya ekleme.

---

## 5. Commit ve Pull Request

**Commit mesajları** kısa, emir kipinde ve Türkçe olsun (Conventional Commits öneki serbest):

```text
feat: dış balistiğe yan rüzgâr sapması ekle
fix: T3 tepe kuvvetinin frenle değişmemesini düzelt
docs: README'ye atmosfer modelini ekle
```

**PR açıklaması şablonu:**

```markdown
## Ne değişti?
<!-- Kısa özet -->

## Kaynak / model
<!-- Örn: USSA-1976, yeni test T7 -->

## Doğrulama
<!-- Kontrol listesindeki maddeler ve ölçtüğün sayılar (önce → sonra) -->

## Ekran görüntüsü
<!-- Görsel bir değişiklik varsa -->
```

---

## 6. Sürüm ve Görseller

- Sürüm numarası değiştiğinde (ör. `v2.0` → `v2.1`) şu yerlerin **hepsini** güncelle:
  - `index.html`: `<title>` ve başlıktaki `<span class="ver">`
  - `README.md`: başlık, rozet, bölüm başlıkları
  - CSV dosya adı öneki (`balistik_cad_v2_...`)
- Ekran görüntüleri `docs/` klasörüne konur: PNG, 1440×900, adlandırma `live_<konu>.png`. README'de göreli yolla (`docs/...`) bağlanır; büyük/küçük harf duyarlılığına dikkat et.

---

## 7. Soru ve İletişim

Takıldığın bir yer olursa bir Issue aç ya da PR'da yorum bırak. Fizik modeliyle ilgili tartışmalarda kaynak (kitap, makale, standart) göstermek her zaman işi hızlandırır. 🚀
