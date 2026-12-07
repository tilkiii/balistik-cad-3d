# Teknik Şartname (SDD): BalistikCAD 3D v2.1 — Parametrik 3D İç/Dış Balistik, Atmosfer/Yan Rüzgâr ve Mekanizma Kinematik Simülatörü

**Belge Sürümü:** 2.1  
**Yöntem:** Specification-Driven Development (SDD)  
**Disiplin:** Fizik Mühendisliği — İç/Dış Balistik, Mekanik Dinamik, Isı Transferi, Atmosfer Fiziği ve Parametrik 3D CAD Görselleştirme  
**Hedef Platform:** Tek Dosya Web Uygulaması (HTML5, Vanilla JavaScript, Native WebGL1 GLSL, HTML5 2D Canvas — Sıfır Harici Bağımlılık)

---

## 1. Proje Amacı ve Akademik Kapsam

### 1.1 Amaç
**BalistikCAD 3D v2.1**, farklı geometrik, balistik ve ısıl konfigürasyonlara sahip mekanik ateşleme sistemlerinin **iç balistik gaz basıncı dinamiğini**, **mermi çekirdeği ivmelenmesini**, **namlu ağız frenli geri tepme mekaniğini**, **Open-Bolt / Closed-Bolt çoklu atış çevrim kinematiğini**, **namlu/fişek yatağı ısıl cook-off analizini**, **ISA atmosfer ve yan rüzgâr sapmalı 3D dış balistik yörüngesini**, **namlu boyu/fren parametre taramasını** ve **otomatik test (T1–T6) doğrulamasını** SolidWorks/ANSYS düzeyinde etkileşimli 3 boyutlu (3D) parametrik kesit modeli üzerinde eşzamanlı görselleştiren akademik bir CAD/simülasyon aracıdır.

### 1.2 Kapsam ve Sınırlar
- Uygulama, üretim odaklı hassas mekanik parça/kalıp tasarımı (STL/STEP ihracı veya gerçek imalat tolerans çizimi) yapmayı **amaçlamaz**.
- Fizik Mühendisliği perspektifiyle **parametrik şematik 3D CAD geometrisi** oluşturur; namlu boyu, kalibre, duvar kalınlığı, namlu ağız freni verimi, sürgü kütlesi, yay sabiti, sönümleme, seri atış yükü, irtifa, ortam sıcaklığı ve yan rüzgârın tüm fiziksel çıktılar üzerindeki etkisini gerçek zamanlı ve ağır çekimde inceler.
- Harici CDN veya internet bağlantısına ihtiyaç duymadan tek bir `.html` dosyası olarak herhangi bir modern web tarayıcısında çalışır.

---

## 2. Sistem Mimarisi

Uygulama istemci tarafında (client-side) çalışan 5 ana modülden oluşur:

| Modül | Görev | Teknoloji |
|---|---|---|
| **1. Parametrik 3D CAD Kernel** | Kullanıcı parametrelerine göre kademeli namlu, helisel yiv-set, gaz bloğu/piston, namlu ağız freni, Picatinny raylı gövde, sürgü, sarmal yay, tampon, şarjör, tetik/horoz/tırnak, pirinç kovan ve ogiv çekirdek mesh'lerini pürüzsüz normallerle üretir. | Vanilla JS (Prosedürel Smooth/Hard-Edge Mesh Üretimi) |
| **2. Çoklu Atış RK4 Fizik, Termal & 3D Dış Balistik Motoru** | Tekli / 3'lü Burst / 6'lı Seri atışta iç balistik basınç profilini, gaz portu tetiklemesini, namlu ağız frenli geri tepmeyi, sürgü yay-sönümleyici ODE'sini, namlu ısınmasını (cook-off), ISA atmosfer/yan rüzgâr sapmalı 3D yörüngeyi ($y(R), z(R)$), parametre taramasını (sweep) ve T1–T6 otomatik doğrulamasını çözer. | Vanilla JS (SI Birimleri, 4. Mertebe RK4) |
| **3. Native WebGL1 Studio / CFD / Termal Motor** | PBR-benzeri metalik stüdyo yansıma shader'ı, 45° CAD kesit taraması, FLIR Ironbow termal kamera modu, eksenel Lagrange gaz gradyanı, Mach şok halkaları, Fresnel basınç dalgası ve kıvılcım parçacıklarını çizer. | Native WebGL1 (3 Özel GLSL Programı) |
| **4. 3D→2D CAD Projeksiyon Katmanı** | 3D sahneye hizalanmış canlı ölçü çizgileri ($L$, Strok) ve mühendislik parça etiketlerini (callout) çizer. | HTML5 2D Overlay Canvas |
| **5. Telemetri, 6 Sekmeli Grafik, Sweep ve Doğrulama Katmanı** | Ağır çekim zaman kontrolü, KPI kartları, 3D sahneyle senkronize 6 grafik sekmesi (Parametre Tarama dâhil), tek tuşla T1–T6 doğrulama paneli ve CSV dışa aktarımı sunar. | HTML5, CSS3, HTML5 2D Canvas |

---

## 3. Parametrik Tasarım Profilleri ve Giriş Değişkenleri

### 3.1 Hazır Tasarım Profilleri (Presets)

| Profil Adı | Mekanizma / Mod | Kalibre $d$ (mm) | Namlu $L$ (mm) | $m_p$ (g) | $m_c$ (g) | $P_{\max}$ (MPa) | Fren $\eta_{\text{brake}}$ | $m_b$ (kg) | $M_{\text{sys}}$ (kg) | $k$ (N/m) | $c$ (N·s/m) | $N_{\text{pre}}$ |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **1. Kompakt Hafif (9mm)** | Open-Bolt / 3'lü | 9.00 | 180 | 8.0 | 0.38 | 235 | %15 | 0.45 | 2.6 | 650 | 18 | 0 |
| **2. Standart Piyade (5.56mm)** | Closed-Bolt / Tekli | 5.56 | 406 | 4.0 | 1.65 | 380 | %35 | 0.38 | 3.4 | 900 | 28 | 0 |
| **3. Ağır Destek (7.62mm)** | Open-Bolt / Seri (6) | 7.62 | 550 | 9.7 | 2.95 | 415 | %40 | 0.85 | 7.8 | 1400 | 45 | 45 |
| **4. Hassas Uzun Namlu (7.62mm)** | Closed-Bolt / Tekli | 7.62 | 660 | 11.3 | 3.10 | 425 | %50 | 0.55 | 5.2 | 1100 | 36 | 0 |

### 3.2 Değiştirilebilir Parametre Aralıkları
- **Geometri (CAD):** $L \in [120, 750]\text{ mm}$, $d \in [4.5, 12.7]\text{ mm}$, $t_w \in [3.0, 12.0]\text{ mm}$, $x_{\text{stroke}} \in [55, 120]\text{ mm}$.
- **İç Balistik & Fren:** $P_{\max} \in [120, 500]\text{ MPa}$, $m_p \in [2.5, 20.0]\text{ g}$, $m_c \in [0.25, 5.0]\text{ g}$, $\eta_{\text{brake}} \in [0\%, 60\%]$.
- **Mekanizma & Geri Tepme:** `Closed-Bolt` / `Open-Bolt`, `Tekli (1)` / `3'lü Burst` / `Seri (6)`, $m_b \in [0.20, 1.50]\text{ kg}$, $k \in [300, 2500]\text{ N/m}$, $c \in [5, 100]\text{ N}\cdot\text{s/m}$, $M_{\text{sys}} \in [1.5, 12.0]\text{ kg}$.
- **Isıl Yük:** Ön seri atış sayısı $N_{\text{pre}} \in [0, 150]\text{ atış}$.
- **Atmosfer & Dış Balistik (v2.1):** Ortam Sıcaklığı $T_{\text{amb}} \in [-20, 50]^\circ\text{C}$ (varsayılan $15^\circ\text{C}$), İrtifa $h_{\text{alt}} \in [0, 4000]\text{ m}$ (varsayılan $0\text{ m}$), Yan Rüzgâr Hızı $w_{\text{wind}} \in [0, 20]\text{ m/s}$ (varsayılan $4.0\text{ m/s}$), Sıfırlama Mesafesi $R_{\text{zero}} \in [50, 300]\text{ m}$ (varsayılan $100\text{ m}$).

---

## 4. Fiziksel ve Matematiksel Modeller

Tüm çözümler **SI birim sisteminde** ($\text{m}, \text{kg}, \text{s}, \text{N}, \text{Pa}, \text{J}, \text{K}$) yürütülür.

### 4.1 İç Balistik Gaz Basıncı ve Çekirdek Kinematiği
Namlu kesit alanı $A = \pi d^2 / 4$ olmak üzere basınç profili:
1. **Yanma Fazı ($0 \le x \le x_p = 0.10L$):**
   $$P(x) = P_{\text{start}} + (P_{\max} - P_{\text{start}}) \sin\left(\frac{\pi x}{2 x_p}\right), \qquad P_{\text{start}} = 0.08 P_{\max}$$
2. **Politropik Genleşme Fazı ($x_p < x \le L$, $\gamma = 1.25$):**
   $$P(x) = P_{\max} \left(\frac{V_0 + A x_p}{V_0 + A x}\right)^{\gamma}, \qquad V_0 = 0.16 A L$$
3. **Çekirdek Hareketi (Lagrange Düzeltmesi, $\eta = 0.88$):**
   $$m_{\text{eff}} = m_p + \frac{1}{3}m_c, \qquad \frac{dx_p}{dt} = v_p, \qquad \frac{dv_p}{dt} = \frac{\eta \, P(x_p) \, A}{m_{\text{eff}}}$$
4. **Gaz Portu Tetiklemesi:** Çekirdek $x_{\text{gas}} = 0.66 L$ konumunu geçtiğinde yüksek basınçlı gaz, gaz portundan yükselerek gaz tüpü/piston sistemini tahrik eder.

### 4.2 Namlu Ağız Freni, Geri Tepme ve Çoklu Atış Sürgü Dinamiği
Namlu ağız freni gaz portunun akış aşağısında (namlu ucunda) yer alır; dolayısıyla sürgüyü tahrik eden iç gaz enerjisini düşürmeden namludan çıkan gaz jetini yanlara yönlendirerek gövde/omuz geri tepmesini azaltır:
$$\beta_{\text{eff}} = \beta_0 (1 - \eta_{\text{brake}}) \quad (\beta_0 = 1.35)$$
$$I_{\text{toplam}} = m_p v_0 + \beta_{\text{eff}} \, m_c v_0, \qquad v_{\text{serbest}} = \frac{I_{\text{toplam}}}{M_{\text{sys}}}, \qquad E_{\text{geri tepme}} = \frac{1}{2} M_{\text{sys}} v_{\text{serbest}}^2$$

Sürgü hareketi RK4 ile entegre edilir:
$$m_b \ddot{x}_b = F_{\text{drive}}(t) - k x_b - F_{\text{pre}} - c \dot{x}_b - F_{\text{stop}}(x_b, \dot{x}_b)$$
- **Çevrimsel Atış Hızı (RPM):** Çoklu atışta ardışık ateşlemeler arasındaki gerçek mekanik çevrim süresi $\Delta t_{\text{cycle}}$ ölçülerek $\text{RPM} = 60 / \Delta t_{\text{cycle}}$ hesaplanır.
- **Open-Bolt API Karşı-Geri Tepmesi:** İlk ve seri atışlarda sürgünün ileri momentumu $p_{\text{fwd}} = m_b |v_{b,\text{fwd}}|$, ateşleme anındaki ilk geri tepme itkisini kısmen sönümleyerek tepe kuvveti ($F_{\text{peak}}$) düşürür.
- **T3 Tepe Geri Tepme Kuvveti Modellemesi (v2.1):** Omuza/kaideye iletilen toplam kuvvet $F_{\text{mount}}(t)$; namlu içi kovan taban darbesi, namlu ağzı gaz jeti darbesi ($F_{\text{jet,braked}} = \frac{\beta_{\text{eff}} m_c v_0}{\tau_{\text{jet}}} e^{-t/\tau_{\text{jet}}}$) ve gövde ataletiyle sönümlenen tampon temas kuvvetinin ($F_{\text{buf}} \cdot \frac{m_b}{M_{\text{sys}}}$) süperpozisyonu ile hesaplanır. Böylece $\eta_{\text{brake}}$ arttıkça gaz jeti darbesi ve tepe kuvvet $F_{\text{peak}}$ doğrudan düşer; sürgü gaz beslemesi akış yukarısında kaldığı için mekanik strok ve çevrim bozulmaz.

### 4.3 Namlu Isınması ve Cook-Off Termal Modeli
4140 namlu çeliği ($\rho = 7850\text{ kg/m}^3, \; c_p = 490\text{ J/(kg}\cdot\text{K)}$) için her atışta barut kimyasal enerjisinin ($\approx 4.05\text{ MJ/kg}$) $\%13.5$'i namlu ve fişek yatağı kütlesine ısı olarak aktarılır. Fişek yatağı/boğaz bölgesi eksenel yoğunlaşma faktörü $1.65\times$ alır.

Ön seri atış yükü $N_{\text{pre}}$ altında taşınımlı/ışınımlı ısıl doyum:
$$T_{\text{ch}}(N_{\text{pre}}) = T_{\text{amb}} + \tau_s \left(1 - e^{-N_{\text{pre}}/\tau_s}\right) \Delta T_{\text{shot}} \cdot 1.65 \cdot \kappa_{\text{cool}}$$
- **Closed-Bolt ($\tau_s = 195$, $\kappa_{\text{cool}} = 1.00$):** Kapalı yatakta bekleyen fişek, $T_{\text{ch}} \ge 185^\circ\text{C}$ eşiğinde kendiliğinden ateşlenme (**Cook-Off**) riskine girer.
- **Open-Bolt ($\tau_s = 95$, $\kappa_{\text{cool}} = 0.72$):** Açık yataktan geçen hava akışı (baca etkisi) soğutmayı hızlandırır ve atış aralarında sıcak yatakta fişek bulunmadığı için cook-off riski ortadan kalkar.

### 4.4 ISA Atmosfer, Yan Rüzgâr Sapması ve 3D Dış Balistik (0–800 m) (v2.1)
Çevre koşullarına göre standart atmosfer (ISA) ve aerodinamik sürüklenme parametreleri hesaplanır:
1. **İrtifa ve Sıcaklık Bağımlı Hava Yoğunluğu & Ses Hızı:**
   $$T_K = (T_{\text{amb}} + 273.15) - 0.0065 \, h_{\text{alt}}, \qquad P_{\text{baro}} = P_0 \left(1 - \frac{0.0065 \, h_{\text{alt}}}{288.15}\right)^{5.2561}$$
   $$\rho_{\text{air}} = \frac{P_{\text{baro}}}{R_{\text{spec}} T_K} \quad (R_{\text{spec}} = 287.058\text{ J/(kg}\cdot\text{K)}), \qquad a(T) = \sqrt{\gamma_{\text{air}} R_{\text{spec}} T_K} \quad (\gamma_{\text{air}} = 1.40)$$
2. **Ayarlanabilir Sıfırlama Açısı ($R_{\text{zero}}$):** $R_{\text{zero}} \in [50, 300]\text{ m}$ mesafesinde yörünge düşüşünü sıfırlayan namlu açısı $\theta_{\text{zero}}$, 4 adımlı Newton/kiriş düzeltmesiyle $|y(R_{\text{zero}})| < 0.5\text{ mm}$ hassasiyetinde çözülür.
3. **3D Nokta-Kütle ve Yan Rüzgâr Sapması ($+Z$ Ekseni):**
   $$\mathbf{v}_{\text{rel}} = \begin{bmatrix} v_x \\ v_y \\ v_z - w_{\text{wind}} \end{bmatrix}, \qquad v_{\text{air}} = |\mathbf{v}_{\text{rel}}|, \qquad M = \frac{v_{\text{air}}}{a(T)}$$
   $$\frac{d\mathbf{v}}{dt} = \begin{bmatrix} 0 \\ -g \\ 0 \end{bmatrix} - \frac{\rho_{\text{air}} C_d(M) A}{2 m_p} v_{\text{air}} \mathbf{v}_{\text{rel}}$$
   Çıktılar: 0–800 m boyunca hız $v(R)$, düşüş $y(R)$, **yan rüzgâr sapması $z(R)$**, kinetik enerji $E_k(R)$, uçuş süresi $t(R)$ ve yerel ses hızına göre **Süpersonik Menzil ($M > 1$)**.

### 4.5 Parametre Tarama (Sweep) ve Otomatik Doğrulama Modeli (v2.1)
- **Namlu Boyu Parametre Taraması:** $L \in [150, 750]\text{ mm}$ aralığında 30 eşit adımla iç balistik RK4 çözülür; $v_0(L)$ ve $E_k(L)$ eğrileri çıkarılarak kullanıcının seçtiği çalışma noktası üzerinde canlı gösterilir.
- **Otomatik Test Motoru (T1–T6):** Şartnamede tanımlı 6 kabul kriterini tek tıkla istemci tarafında koşturarak sayısal değerleri, bağıl hataları ve kabul eşiklerini raporlar.

---

## 5. 3D Parametrik CAD, Shader ve Görselleştirme Gereksinimleri

1. **Stüdyo PBR Metalik Shader & CAD Kesit Taraması:** Pürüzsüz vertex normalleri, prosedürel stüdyo ortam yansıması, Fresnel kenar vurgusu, fırçalanmış çelik dokusu, 3D kesit yüzeylerinde 45° teknik CAD tarama (cross-hatch) ve yapısal CAD kenar (crease) çizgileri.
2. **Mekanizma ve Parça Detayları:** Kademeli namlu + **iç helisel yiv-set kanalları**, gaz bloğu + gaz tüpü + hareketli gaz pistonu, 2/3 odacıklı **3D namlu ağız freni**, Picatinny raylı gövde, sürgü + **3D sarmal geri getirme yayı**, tampon, altında yedek mühimmatları besleyen **kesit şarjör**, animasyonlu **tetik / horoz (Closed-Bolt) / tetik tırnağı (Open-Bolt)** ve her atışta parabolik yörüngeyle dönerek fırlayan **3D pirinç kovan**.
3. **CFD Gaz ve Namlu Ağzı Efektleri:** Namlu içinde Lagrange eksenel basınç gradyanı + türbülans shader'ı, gaz portu parlama darbesi, namlu çıkışında **Mach şok halkaları**, namlu ağız freninden yanlara yönlenen gaz jetleri, genişleyen küresel **Fresnel basınç şok dalgası** ve kıvılcım parçacıkları.
4. **FLIR Termal Kamera Modu:** Tek tıkla tüm 3D montajı Ironbow ısı paletine geçirir; namlu boyunca eksenel sıcaklık gradyanını (fişek yatağı en sıcak, namlu ağzına doğru soğuyan) gerçek zamanlı gösterir.
5. **3D→2D CAD Ölçü & Parça Etiketleri:** Canlı $L$ ve Strok ölçü okları ile parça işaretçi etiketleri (açılıp kapatılabilir).

---

## 6. Kullanıcı Arayüzü, 6 Sekmeli Grafikler ve Doğrulama Paneli (v2.1)

- **Atış ve Oynatma Kontrolleri:** `Tekli` / `3'lü` / `Seri (6)`, `Ateşle`, `Oynat/Duraklat`, 5 kademeli ağır çekim (`0.0015x`–`0.25x`, yanma anında otomatik adaptif yavaşlatma) ve zaman çubuğu.
- **Otomatik Test Butonu:** Üst barda tek tuşla T1–T6 testlerini koşturan ve modal pencerede detaylı raporlayan `Otomatik Test (T1–T6)` butonu.
- **Grafik Sekmeleri (6 Sekme):**
  1. `Basınç & Hız (t)` — 1. atış iç balistik zaman profili
  2. `Basınç & Hız (x)` — Namlu boyu basınç ve hız dağılımı
  3. `Geri Tepme & Sürgü (t)` — Tüm seri atış boyunca $F(t)$ ve $x_b(t)$
  4. `Open vs Closed` — Üst üste çakıştırılmış kuvvet eğrileri + Tetik Gecikmesi, API Kuvvet Farkı, Yatak Sıcaklığı ve Cook-Off Eşiği tablosu
  5. `Dış Balistik (3D/Yan Sapma)` — Yörünge düşüşü $y(R)$, yan rüzgâr sapması $z(R)$, hız $v(R)$ grafiği, menzil tablosu ve çevre koşulları özeti
  6. `Parametre Tarama (Sweep)` — $L \in [150, 750]\text{ mm}$ boyunca $v_0(L)$ ve $E_k(L)$ eğrisi + güncel çalışma noktası işareti
- **CSV İhracı:** `t_ms, shot, phase, pressure_MPa, proj_pos_mm, proj_vel_ms, bolt_pos_mm, recoil_force_N, chamber_temp_C`.

---

### 6.1 Ekranlar ve gezinme

- Uygulama tek çevrimdışı HTML dosyası olarak açılır. Üst menü Simülasyon, Sonuçlar ve 3B Galeri görünümlerine adres parçası üzerinden geçer. Bilinmeyen adres parçası Simülasyon görünümünü açar.
- Simülasyon görünümü duraklatılmış başlar. 3B kesit ve oynatma denetimleri ana alanda, ayrıntılı ayarlar açılır gruplarda bulunur. Sonuçlar görünümü mevcut göstergeleri, grafik sekmelerini, CSV dışa aktarmayı ve kabul testleri düğmesini içerir.
- Görünümler arasında geçiş profil, parametre ve zaman konumunu sıfırlamaz. 3B Galeri açıkken simülasyon zamanı ilerlemez.
- 3B Galeri, klavyeyle seçilip döndürülebilen ölçeksiz dış silüetler gösterir. Galeri seçimi simülasyon girdilerine bağlı değildir. Galeri çevrimdışı çalışır ve imalat çıktısı üretmez.
- Kabul kontrolü yerel `index.html` dosyasından üç görünümü açmayı, tarayıcı geri düğmesini, ayarların korunmasını ve galeri seçimi ile döndürme denetimini doğrular.

## 7. Doğrulama, Test Senaryoları ve Kabul Kriterleri

| Test No | Test Senaryosu | Kabul Kriteri / Doğrulanan Sonuç |
|---|---|---|
| **T1** | **Namlu Boyu Etkisi** | $L$ arttıkça $v_0$ ve $E_k$ monoton artmalı, marjinal artış $\Delta v_0/\Delta L$ azalmalıdır. |
| **T2** | **İş–Enerji Tutarlılığı** | $\eta \int_0^L P(x)A\,dx$ ile $\frac{1}{2}m_{\text{eff}}v_0^2$ arası bağıl hata $< \%1.0$ (ölçülen: $\approx \%0.04$). |
| **T3** | **Namlu Ağız Freni Etkisi (v2.1 Düzeltildi)** | $\eta_{\text{brake}}$ %0'dan %50'ye çıktığında toplam geri tepme itkisi $I_{\text{toplam}}$ ve tepe kuvvet $F_{\text{peak}}$ en az %15–%45 düşmeli; gaz portu akış yukarısında kaldığı için sürgü stroku tamamlanmalıdır ($x_b \ge 0.95 x_{\text{stroke}}$). |
| **T4** | **Open-Bolt vs Closed-Bolt & Cook-Off** | Open-Bolt'ta tetik gecikmesi yüksek, tepe geri tepme kuvveti %17–%51 daha düşük olmalı; 5.56mm'de $N_{\text{pre}}=110$ atışta Closed-Bolt cook-off uyarısı verirken ($>185^\circ\text{C}$) Open-Bolt güvenli bölgede kalmalıdır. |
| **T5** | **Çoklu Atış & Kovan Fırlatma** | 3'lü Burst ve 6'lı Seri modlarında tüm atışlar kesintisiz çevrim yapmalı, her atışta ayrı kovan fırlatılmalı ve geçerli RPM hesaplanmalıdır. |
| **T6** | **Dış Balistik & Uç Değer Kararlılığı** | Min/max tüm uç parametre aralıklarında sıfır `NaN`/`Infinity` oluşmalı, simülasyon kararlı çalışmalıdır. |
| **T7** | **Atmosfer & Yan Rüzgâr Sapması (v2.1)** | İrtifa arttıkça hava yoğunluğu $\rho$ düşmeli ve süpersonik menzil uzamalı; yan rüzgâr arttıkça yan sapma $z(R)$ Didion formülüyle uyumlu biçimde monoton artmalıdır. |
| **T8** | **Ayarlanabilir Sıfırlama Doğruluğu (v2.1)** | Seçilen $R_{\text{zero}}$ mesafesinde yörünge düşüş hatası $|y(R_{\text{zero}})| < 0.5\text{ mm}$ olmalıdır. |

---

## 8. Model Varsayımları ve Akademik Sınırlamalar

1. **1D İç Balistik:** Basınç namlu kesitinde homojen kabul edilir; eksenel basınç gradyanı 3D görselleştirmede Lagrange profiliyle temsil edilir.
2. **Toplu-Parametre + Eksenel Termal Profil:** Namlu ısınması 3D sonlu elemanlar (FEM) yerine çelik ısı kapasitesi, boğaz yoğunlaşma faktörü ve taşınımlı/ışınımlı doyum modeliyle hesaplanır.
3. **3D Nokta-Kütle Dış Balistik (v2.1):** 3D sürüklenme ($C_d(M)$), yerçekimi, yan rüzgâr ve ISA atmosfer modeli dâhildir; spin sapması (spin drift), mermi hücum açısı (yaw of repose), Magnus etkisi ve Coriolis kuvveti kapsam dışıdır.
4. **Şematik 3D CAD Geometri:** Parçalar gerçek üretim tolerans çizimi değil, fiziksel parametrelerle dinamik ölçeklenen akademik görselleştirme modelleridir.
