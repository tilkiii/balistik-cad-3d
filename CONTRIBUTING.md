# Katkı Rehberi — BalistikCAD 3D

BalistikCAD 3D'ye katkı vermek istediğin için teşekkürler! Bu proje bir Fizik Mühendisliği dersi kapsamında **Şartname Odaklı Geliştirme (Specification-Driven Development — SDD)** ile yürütülüyor. Bu yüzden katkı süreci "önce şartname, sonra kod" kuralına dayanıyor. Lütfen başlamadan önce bu dosyayı sonuna kadar oku.

---

## 1. Altın Kurallar

1. **Önce şartname, sonra kod.** Yeni bir özellik ya da davranış değişikliği, önce [`2_teknik_sartname.md`](2_teknik_sartname.md) içinde tanımlanmalı (denklem, parametre aralığı, kabul kriteri). Şartnamede karşılığı olmayan kod değişikliği kabul edilmez.
2. **[`1_sartname_promptlari.md`](1_sartname_promptlari.md) dosyasına dokunma.** Bu dosya yalnızca proje sahibinin (tilkiii) yazdığı promptları içerir. **Yapay zekâ cevapları bu dosyaya asla eklenmez.** Kendi promptlarını eklemek istiyorsan PR'da öner; dosyayı proje sahibi güncelleyecek.
3. **Tek dosya, sıfır bağımlılık.** [`index.html`](index.html) tek başına, internetsiz açılabilmeli. CDN, npm paketi, harici font/görsel, build adımı eklenmez. WebGL **1** ile uyumluluk korunur.
4. **SI birimleri.** Fizik motorunda tüm hesaplar m, kg, s, N, Pa, J, K (°C yalnızca gösterimde) birimleriyle yapılır. Arayüzde mm, g, MPa gösterilebilir ama dönüşüm fonksiyonun girişinde yapılır (bkz. `runSimulation` başı).
5. **Akademik kapsam.** Proje şematik bir eğitim simülatörüdür. Gerçek üretim ölçüsü, imalat çizimi, STL/STEP çıktısı veya gerçek bir silaha ait teknik veri **eklenmez**.

---

## 2. Katkı Akışı

```mermaid
flowchart LR
    A["Issue aç / görev seç"] --> B["Şartnameyi güncelle (2_teknik_sartname.md)"]
    B --> C["index.html içinde uygula"]
    C --> D["T1–T6 + yeni testleri kontrol et"]
    D --> E["README / ekran görüntülerini güncelle"]
    E --> F["Pull Request"]
```

1. **Issue:** Yapmak istediğin değişikliği bir GitHub Issue olarak aç ya da var olan bir issue'yu üstlen.
2. **Branch:** `main`'den yeni bir branch aç:
   - `feat/yan-ruzgar`: yeni özellik
   - `fix/t3-tepe-kuvvet`: hata düzeltme
   - `docs/sozlu-sinav`: yalnızca dokümantasyon
3. **Şartname:** İlgili bölümü güncelle. Yeni bir fiziksel model ekliyorsan şunları yaz:
   - denklem(ler) ve değişken tanımları (LaTeX, `$...$`)
   - sabitlerin değerleri ve kaynağı/gerekçesi
   - parametre aralıkları (§3.2)
   - §7'ye yeni bir kabul kriteri (T7, T8 …)
   - gerekiyorsa §8'e yeni varsayım/sınırlama
4. **Kod:** [`index.html`](index.html) içinde uygula (bkz. Bölüm 3).
5. **Doğrulama:** Bölüm 4'teki kontrol listesini uygula.
6. **Pull Request:** Bölüm 5'teki şablonla PR aç.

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
- Kullanıcıya görünen metinler **Türkçe**, kod tanımlayıcıları İngilizce olabilir.
- Mevcut yorumları ve açıklamaları silme; değiştirdiğin kodun yorumunu güncelle.

---

## 4. Doğrulama Kontrol Listesi

PR açmadan önce aşağıdakileri kontrol et:

- [ ] `index.html` dosyası Chrome **ve** Firefox'ta doğrudan (`file://`) açılıyor, konsolda hata yok.
- [ ] **Otomatik Doğrulama:** Üst menüdeki `Test (T1–T6)` butonuna basıldığında tüm testler yeşil (**✓ TÜM KABUL TESTLERİ BAŞARILI (6/6 PASS)**) veriyor (veya DevTools konsolunda `runAllTests().allPass === true`).
- [ ] 4 hazır profilin hepsi `Ateşle` ile çalışıyor; Tekli / 3'lü / Seri (6) ve Closed / Open modlarının hepsi deneniyor.
- [ ] **T1:** $L$ arttıkça $v_0$ artıyor ve Parametre Tarama grafiğinde azalan marjinal getiri görünüyor.
- [ ] **T2:** KPI panelindeki iş–enerji hatası %1'in altında.
- [ ] **T3:** Fren verimi arttıkça toplam geri tepme itkisi ve tepe gövde kuvveti düşüyor, sürgü strokunu tamamlıyor.
- [ ] **T4:** Open-Bolt tepe kuvveti Closed-Bolt'tan düşük; 5.56mm, $N_{pre}=110$ için Closed-Bolt cook-off uyarısı veriyor, Open-Bolt vermiyor.
- [ ] **T5:** Çoklu atışta her atış ayrı kovan fırlatıyor, RPM görünüyor.
- [ ] **T6:** Tüm kaydırıcılar uç değerlerdeyken (min/max) `NaN`/`Infinity` yok, grafikler bozulmuyor.
- [ ] CSV dışa aktarımı açılıyor ve sütun başlıkları şartname §6 ile aynı.
- [ ] Değişiklik README'deki doğrulama tablosundaki sayıları etkiliyorsa tablo güncellendi.

> [!TIP]
> Sayısal değerleri tarayıcı dışında hızlıca kontrol etmek için `PRESETS` ve fizik motoru fonksiyonlarını geçici bir `.js` dosyasına kopyalayıp `node` ile çalıştırabilirsin. Bu dosyaları repoya ekleme.

---

## 5. Commit ve Pull Request

**Commit mesajları** kısa, emir kipinde ve Türkçe olsun (Conventional Commits öneki serbest):

```text
feat: dış balistiğe yan rüzgâr sapması ekle
fix: T3 tepe kuvvetinin frenle değişmemesini düzelt
docs: sözlü sınav dosyasına termal sorular ekle
spec: şartnameye §4.5 atmosfer modeli ekle
```

Şartname ve kod değişikliğini mümkünse **ayrı commit'lerde** yap (önce `spec:`, sonra `feat:`/`fix:`). SDD izlenebilirliği için bu sıra önemli.

**PR açıklaması şablonu:**

```markdown
## Ne değişti?
<!-- Kısa özet -->

## Şartname referansı
<!-- Örn: 2_teknik_sartname.md §4.4, yeni test T7 -->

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
  - `2_teknik_sartname.md`: başlık ve "Belge Sürümü"
  - CSV dosya adı öneki (`balistik_cad_v2_...`)
- Ekran görüntüleri `docs/` klasörüne konur: PNG, 1440×900, adlandırma `live_<konu>.png`. README'de göreli yolla (`docs/...`) bağlanır; büyük/küçük harf duyarlılığına dikkat et.
- Sözlü sınav dosyası ([`docs/sozlu_sinav_soru_cevap.md`](docs/sozlu_sinav_soru_cevap.md)) kod satır numaralarına referans verir. Fizik motorunu değiştirdiysen ilgili referansları güncelle.

---

## 7. Soru ve İletişim

Takıldığın bir yer olursa bir Issue aç ya da PR'da yorum bırak. Fizik modeliyle ilgili tartışmalarda kaynak (ders kitabı, makale, standart) göstermek her zaman işi hızlandırır. 🚀
