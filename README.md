<div align="center">

# BalistikCAD 3D `v4`

**Parametrik 3D İç/Dış Balistik, ISA Atmosfer Modeli, Yan Rüzgâr, Parametre Tarama, Termal Cook-Off ve Mekanizma Kinematik Simülatörü**

*Tarayıcıda çalışan, açık kaynaklı ve kaynakları gösterilmiş etkileşimli fizik simülasyonu*

![Platform](https://img.shields.io/badge/Platform-HTML5%20%7C%20WebGL1%20GLSL%20%7C%20Canvas%202D-0f172a?style=flat-square&logo=webgl&logoColor=38bdf8)
[![Canlı Demo](https://img.shields.io/badge/Canl%C4%B1%20Demo-tilkiii.github.io%2Fbalistik--cad--3d-0284c7?style=flat-square&logo=githubpages&logoColor=white)](https://tilkiii.github.io/balistik-cad-3d/)
![Bağımlılık](https://img.shields.io/badge/Harici%20Ba%C4%9F%C4%B1ml%C4%B1l%C4%B1k-S%C4%B1f%C4%B1r%20(Offline)-14532d?style=flat-square)
![Çözücü](https://img.shields.io/badge/Say%C4%B1sal%20%C3%87%C3%B6z%C3%BCc%C3%BC-RK4%20(4.%20Mertebe)-78350f?style=flat-square)
![Kabul Testleri](https://img.shields.io/badge/Kabul%20Testleri%20(T1--T10)-10%2F10%20PASS%20(%E2%9C%93)-14532d?style=flat-square)

<br />

<img src="docs/hero_cutaway.jpg" alt="BalistikCAD simülasyon ekranı: iç balistik yanma anında 3D kesit" width="100%" />

</div>

---

## Proje Hakkında

**BalistikCAD 3D v4**, **sıfır harici bağımlılıkla** doğrudan tarayıcıda çevrimdışı çalışan etkileşimli bir 3D balistik simülatörüdür.

Uygulama, üretime yönelik parça/kalıp çizimi yapmak yerine parametrik 3D mekanizma kesiti üzerinde şu fiziksel süreçleri gerçek zamanlı ve süper ağır çekimde modelleyip görselleştirir:

- **İç Balistik & Gaz Basıncı:** Toplu-parametre termodinamik model (Noble-Abel durum denklemi, Vieille yanma yasası, Résal enerji denklemi); tepe basınç $`P_{\max}`$ ve çıkış hızı $`v_0`$ girdi değil **sonuçtur**. $`P(x)`$ ve $`P(t)`$ basınç profilleri, Lagrange eksenel basınç gradyanı shader'ı ve gaz portu/piston darbesi.
- **Namlu Ağız Freni & Geri Tepme Dinamiği (T3 Çözümü):** Parametrik 2 veya 3 odacıklı 3D namlu ağız freni ($`\eta_{\text{brake}} \in [0\%, 60\%]`$), yan gaz jetleri, Mach şok halkaları, genişleyen Fresnel basınç dalgası; fren gaz itkisi ve gövde kütle ataleti ile tepe gövde kuvvetinde ($`F_{\text{peak}}`$) %29.5'e varan düşüş sağlanırken mekanizma tam çevrimi (strok) korunur.
- **Çoklu Atış (Tekli / 3'lü Burst / 6'lı Seri) & Kovan Fırlatma:** Çevrimsel atış hızı (RPM), Open-Bolt / Closed-Bolt API geri tepme karşılaştırması, tetik/horoz/tırnak mekanizması ve her atışta parabolik 3D yörüngeyle dönerek fırlayan pirinç kovan.
- **FLIR Termal Kamera & Cook-Off Analizi:** Toplu kütleli namlu ısı modeli: atış başına ısı girişi iç balistikteki barut enerjisine bağlı ($`Q = \varepsilon F C/(\gamma-1)`$), soğuma doğal taşınım (Churchill–Chu) + ışınım ($`\varepsilon\sigma T^4`$); ön atış sayısı $`N_{\text{pre}}`$ ve temposu ile yatak sıcaklığı. Closed-Bolt'ta yatakta bekleyen fişeğin tutuşma süresi nitroselüloz bozunma kinetiğiyle (Arrhenius, Semenov ısıl patlama) hesaplanır ve seçilen bekleme süresine göre kritik yatak sıcaklığı bulunur; Open-Bolt'ta yatak boş beklediği için cook-off riski yoktur.
- **ISA Atmosfer Modeli & 3D Dış Balistik (0–800 m):** Yerel sıcaklık ($`T_{\text{amb}} \in [-20, +50]^\circ\text{C}`$, irtifa gradyanı ikinci kez uygulanmaz), bağıl nem (RH, CIPM-2007), irtifa ($`h_{\text{alt}} \in [0, 4000]\text{ m}`$), barometrik hava yoğunluğu $`\rho(h, T)`$, sıcaklığa bağlı ses hızı $`a(T)`$, ayarlanabilir sıfırlama mesafesi ($`R_{\text{zero}} \in [50, 300]\text{ m}`$, 4 adımlı sekant çözücü) ve Didion yan rüzgâr sapması ($`z(R)`$). Sürüklenme, standart **G7/G1 Cd–Mach referans tabloları** × form faktörü $`i`$ ile hesaplanır ($`BC = m_p/(i d^2)`$).
- **Spin Sapması & Coriolis:** Miller jiroskopik stabilite sayısı $`S_g`$ (yiv adımı, mermi boyu, hız ve hava yoğunluğu düzeltmeli), Litz ampirik spin sapması ve enlem/azimuta bağlı tam 3D Coriolis ivmesi $`-2\boldsymbol{\Omega}\times\mathbf{v}`$ (yatay sapma ve doğu/batı Eötvös etkisi).
- **Parametre Tarama Grafiği:** $`L \in [150, 750]\text{ mm}`$ namlu boyuna karşı çıkış hızı $`v_0(L)`$ ve kinetik enerji $`E_k(L)`$ eşzamanlı çift eksenli taraması (Sekme 6).
- **Fiziksel Tabanlı Görselleştirme (v4):** Saf WebGL1 ile GGX/Smith PBR malzemeler (pirinç, bakır, kurşun, fosfatlı çelik, eloksal, polimer), ACES ton eşleme, 2048 px gölge haritası ve yumuşak (PCF) gölgeler. Fişekler açık CIP/SAAMI dış ölçülerinden (9×19, 5.56×45, 7.62×51) dönel profil olarak üretilir; kesitte kovan duvarı, barut, kapsül, bakır gömlek ve kurşun çekirdek görünür. Gövde, el kundağı ve ray kalibre ve namlu boyuyla birlikte yeniden üretilir.
- **Namlu Ağzı Parçacık Sistemi:** Alev, gaz bulutu, duman ve şok dalgası iç balistik sonuçlarından sürülür. Mach diski uzaklığı $`x_M \approx 0.67\,D\sqrt{P_e/P_a}`$ (Ashkenas–Sherman), ikincil alev ağız gazı sıcaklığı $`T_e`$ ve yanmamış barut payıyla büyür; bu yüzden kısa namlu (yüksek $`P_e`$) daha büyük alev verir. Şok kabuğu yerel ses hızıyla ilerler, duman yan rüzgârla sürüklenir.
- **Telemetri ve Sunum Modu:** Zaman çubuğuyla eşzamanlı osiloskop (iç balistikte $`P(t)`$, $`v(t)`$; çevrimde sürgü $`x(t)`$, $`F(t)`$) ve iki gösterge. **Sunum modu** (üst menü veya `P` tuşu, `?present=1`) yan paneli gizler, yazıları uzaktan okunacak boyuta büyütür.
- **Tek Tuşla Otomatik Doğrulama Paneli (T1–T10):** Kabul kriterlerini (aşağıdaki tablo) tarayıcı içinde tek tıkla koşturan dinamik modal test paneli.

---

## Ekran Görüntüleri (`v4`)

Arayüz, çeliğin ısındıkça aldığı tav renklerinden (saman, bronz, mor, mavi) türetilmiş bir paletle çizilir. Sol panelde dört silah profili ve beş parametre sekmesi (Namlu, Mühimmat, Mekanizma, Isı, Ortam) vardır. Uzman parametreleri varsayılan olarak gizlidir; panelin altındaki anahtarla açılır. Silahların dış gövdesi (kabza, dipçik, el kundağı, şarjör, nişangâh, çatal ayak) özgün ve genel bir tasarımdır, gerçek bir modelin ölçülerini taşımaz.

<table>
  <tr>
    <td width="50%">
      <img src="docs/live_muzzle_blast.jpg" alt="Namlu çıkışından 0.3 ms sonra alev, Mach diski ve şok dalgası" width="100%" />
      <p align="center"><b>Namlu ağzı efektleri</b><br/><sub>Çıkıştan 0.3 ms sonra birincil alev, ikincil alev ve şok kabuğu; altta eşzamanlı P(t), v(t)</sub></p>
    </td>
    <td width="50%">
      <img src="docs/live_thermal.jpg" alt="Termal kamera görünümü, 120 atışlık ön seriden sonra" width="100%" />
      <p align="center"><b>Termal görünüm</b><br/><sub>Destek makinalı, 120 atışlık ön seriden sonra namlu sıcaklık dağılımı</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="docs/live_presentation.jpg" alt="Sunum modu: büyük telemetri ve göstergeler" width="100%" />
      <p align="center"><b>Sunum modu</b><br/><sub>Yan panel gizli, büyük yazılı telemetri, osiloskop ve göstergeler</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="docs/live_gallery.jpg" alt="Galeri: uzun namlulu hassas atış profili" width="100%" />
      <p align="center"><b>Galeri</b><br/><sub>Simülasyonla aynı parametrelerden çizilen dış görünüş; otomatik dönüş ve iç yapı görünümü</sub></p>
    </td>
  </tr>
</table>

---

## Sistem Mimarisi

```mermaid
flowchart LR
    A["Parametrik Girdiler<br/>(L, d, t_w, η_brake, barut, u₁₀₀, Δ, m_b, k, c, N_pre)<br/>+ Atmosfer (T_amb, h_alt, w_wind, R_zero)"] --> B["3D Prosedürel CAD Kernel<br/>(Yivli Namlu, Gaz Pistonu, Fren, Şarjör, 3D Yay)"]
    A --> C["Çoklu Atış RK4 + ISA Atmosfer + 3D Yörünge Motoru<br/>(SI Birimleri, 4. Mertebe RK4, Sekant Sıfırlama)"]
    B --> D["Native WebGL1 (3 GLSL Shader)<br/>(Studio PBR / FLIR Termal / Gaz ve Mach Etkileri)"]
    C --> D
    D --> E["3D→2D CAD Ölçü & Etiket Katmanı"]
    C --> F["6 Sekmeli Senkronize 2D Grafikler & CSV<br/>(İç Balistik / Basınç-Yol / Geri Tepme / Termal / Dış Balistik / Parametre Tarama)"]
    C --> G["Tek Tuşla Otomatik Doğrulama Paneli<br/>(T1–T10 Kabul Kriterleri)"]
```

---

## Fiziksel Modelleme Özeti

- **İç Balistik — Toplu-Parametre Termodinamik Model (Corner 1950; AMCP 706-150; STANAG 4367 yaklaşımı):**
  ```math
  P\,\Big(V_0 + A x - \tfrac{C}{\rho_b}(1-\psi) - \eta\, C \psi\Big) = (1-\varepsilon)\,F\,C\,\psi - (\gamma - 1)\,\tfrac{1}{2}\varphi\, m_p v^2, \qquad V_0 = C/\Delta
  ```
  ```math
  \frac{df}{dt} = u_{100}\left(\frac{P}{100\text{ MPa}}\right)^{n}, \qquad \psi = (1+\theta) f - \theta f^2, \qquad \varphi\, m_p \frac{dv}{dt} = A\,P, \qquad \varphi = 1 + 0.05 + \frac{C}{3 m_p}
  ```
  $`C`$ barut kütlesi, $`\psi`$ yanmış kesir, $`F`$ barut kuvveti, $`\eta`$ kovolüm, $`\varepsilon = 0.135`$ ısı kaybı payı, $`n = 0.8`$ (AMCP 706-150). Kama basıncı $`P_{\text{kama}} = P\,\frac{1 + C/(2m_p)}{1 + C/(3m_p)}`$ (Lagrange gradyanı); mermi taban basıncı 30 MPa'yı geçince harekete başlar. RK4, $`\Delta t = 0.25\ \mu\text{s}`$.
  Barut sınıfları (kapalı kap termokimyası, Kirshenbaum ve ark. 1983, ARLCD-TR-83005): tek bazlı M6 sınıfı $`F = 927`$ J/g, $`\eta = 1.071`$ cm³/g, $`\gamma = 1.260`$; çift bazlı JA2 sınıfı $`F = 1140`$ J/g, $`\eta = 0.996`$ cm³/g, $`\gamma = 1.225`$. Küçük silah barutları için açık yanma hızı verisi bulunamadığından her profilin $`u_{100}`$ değeri, kalibrenin yaygın kabul gören tepe basıncına (9mm 235, 5.56 380, 7.62 415–425 MPa) **kalibre edilmiştir**; $`\Delta`$ (yükleme yoğunluğu) sınıf düzeyindedir. Gerçek fişek dolum tarifi içermez.
- **Namlu Isınması (toplu kütle, h·A):**
  ```math
  m c_p \frac{dT}{dt} = Q\,\dot n - h(T)\,A_{\text{dış}}(T - T_\infty) - \varepsilon_r \sigma A_{\text{dış}}(T^4 - T_\infty^4) - h_{\text{iç}} A_{\text{iç}} (T - T_\infty), \qquad Q = 0.135\,\frac{F\,C}{\gamma - 1}
  ```
  $`h(T)`$ yatay silindir için Churchill–Chu doğal taşınım bağıntısından, $`\varepsilon_r = 0.8`$ (oksitli çelik, varsayım). Çelik $`\rho = 7801`$ kg/m³, $`c_p = 480.3`$ J/(kg·K) ve namlu içi doğal taşınım $`h_{\text{iç}} = 11.35`$ W/(m²K) Mărmureanu ve ark. 2024 (Defence Science Journal 74(1)) ölçümlerinden; $`h_{\text{iç}}`$ yalnızca açık sürgüde uygulanır. Yatak sıcaklığı $`T_{\text{yatak}} = T_\infty + 1.65\,(T - T_\infty)`$ (boğaz yoğunlaşması).
- **Cook-off (yatakta bekleyen fişek, Semenov ısıl patlaması):**
  ```math
  \frac{dT_f}{dt} = \frac{T_{\text{yatak}} - T_f}{\tau_k} + \frac{Q}{c_p}\,k(T_f)(1-\alpha), \qquad \frac{d\alpha}{dt} = k(T_f)(1-\alpha), \qquad k(T) = A\,T^{m} e^{-E/(RT)}
  ```
  Nitroselüloz kinetiği $`\ln A = 35`$, $`m = -2`$, $`E/R = 15400`$ K (Hobbs ve ark., Sandia SAND2022-13247C; HMX bileşimindeki NC için verilmiş, burada temsili olarak kullanılır), $`Q = F/(\gamma-1)`$, $`c_p = 1200`$ J/(kg·K). Fişek–yatak ısıl zaman sabiti $`\tau_k = 15`$ s **varsayımdır**. Fişek, $`T_f`$ yatak sıcaklığını 50 K aşınca tutuşmuş sayılır; seçilen bekleme süresinde tutuşmaya yol açan en düşük yatak sıcaklığı "kritik sıcaklık" olarak gösterilir.
- **Namlu Ağız Freni & Geri Tepme Dinamiği (T3 Çözümlü RK4):**
  ```math
  I_{\text{gaz}} = \tfrac{1}{2} C v_0 + (1 - \eta_{\text{brake}})\, I_{\text{ağız}}, \qquad I_{\text{ağız}} = \int \big(\dot m\, a^* + (p^* - p_\infty) A\big)\, dt, \qquad I_{\text{toplam}} = m_p v_0 + I_{\text{gaz}}, \qquad m_b \ddot{x}_b + c\dot{x}_b + k x_b + F_{\text{pre}} = F_{\text{drive}}(t) - F_{\text{stop}}
  ```
  Gazın geri tepme katkısı sabit bir katsayı yerine iç balistikten hesaplanır: namlu içindeki gaz momentumu $`\tfrac{1}{2}Cv_0`$ ve mermi çıktıktan sonra namludaki gazın ağızdan sesli (choked) akışla izantropik boşalmasının itkisi $`I_{\text{ağız}}`$ (başlangıç durumu: ağız basıncı ve Noble-Abel ile bulunan gaz sıcaklığı, $`R = F/T_v`$). Fren yalnızca bu ard etkiyi saptırır. Ortaya çıkan gaz hız katsayısı $`\beta = I_{\text{gaz}}/(C v_0)`$ frensiz durumda 9mm için 3.03, tüfek profilleri için 1.79–1.83'tür; bu, geri tepme hesaplarında yaygın kullanılan efektif gaz hızı kabulleriyle (tabanca ≈ 1200 m/s, tüfek ≈ 1430 m/s) aynı mertebededir (model: 1160 m/s ve 1490–1620 m/s).
- **Uluslararası Standart Atmosfer (ISA) & Didion 3D Dış Balistik:**
  ```math
  T_k = T_{\text{amb}} + 273.15 \;\text{(yerel ölçüm)}, \qquad P = P_0\left(1 - \frac{0.0065 h_{\text{alt}}}{288.15}\right)^{5.2561}, \qquad \rho = \frac{P}{287.058 T_k}, \qquad a = \sqrt{1.40 \cdot 287.058 T_k}
  ```
  Nem: CIPM-2007 nemli hava yoğunluğu formülü (Picard ve ark. 2008, *Metrologia* 45:149; doygun buhar basıncı, artırma faktörü, sıkıştırılabilirlik $`Z`$) kuru ISA yoğunluğuna oran olarak uygulanır: $`\rho = \rho_{\text{kuru}}\,\rho_{\text{CIPM}}(RH)/\rho_{\text{CIPM}}(0)`$. Ses hızı nemli karışımın mol kütlesi ve $`\gamma`$'sıyla hesaplanır. Profiller %50 nemle başlar; 30 °C doygun havada yoğunluk %1.6 düşer.
  **Geçerlilik sınırı:** CIPM-2007 formülü 15–27 °C ve 600–1100 hPa için önerilir. Uygulama −20…+50 °C aralığına izin verdiğinden bu sıcaklık aralığının dışındaki nem düzeltmesi bir ekstrapolasyondur. Basınç, irtifadan standart atmosferle hesaplanır; o günün hava durumuna bağlı basınç değişimi modele girmez.
  ```math
  \frac{d\mathbf{v}}{dt} = \mathbf{g} - \frac{\rho C_d(M) A}{2 m_p} |\mathbf{v} - \mathbf{w}|(\mathbf{v} - \mathbf{w}), \qquad C_d(M) = i \cdot C_{d,G7/G1}(M)
  ```
  G7 (84 nokta) ve G1 (79 nokta) tabloları BRL kökenli standart referans verileridir; açık kaynak py-ballisticcalc `drag_tables.py` dosyasından alınmıştır. Profillerin G7 form faktörleri, açık erişimli serbest uçuş (spark range) ölçümlerinden hesaplanmıştır: süpersonik ölçüm noktalarında $`i = C_{D0}/C_{d,G7}(M)`$ ortalaması alınmış ve raporun referans çapı (mermi çapı) uygulamanın kalibre girdisine ölçeklenmiştir ($`i_{\text{kod}} = i \cdot (d_{\text{ref}}/d)^2`$).

| Profil | Model | $`i`$ | Kaynak (açık erişim) |
|---|---|---:|---|
| 5.56mm (4.0 g) | G7 | 1.21 | Silton & Howell, ARL-TR-5182 (2010), M855, Tablo 8 ($`C_{X0}`$, M 1.18–2.62) |
| 7.62mm (9.7 g) | G7 | 1.28 | AD0815788, M80 top mermi, Tablo II ($`C_D`$, M 1.30–2.77, medyan) |
| 7.62mm (11.3 g) | G7 | 1.16 | McCoy, BRL-MR-3733 (1988), M118, Tablo 2 (alt zarf, M 1.40–2.18) |
| 9mm (8.0 g) | G1 | 0.94 | Doğrulanmamış temsili değer (açık ölçüm bulunamadı) |

M118 ve M852 tablolarındaki $`C_D`$ ölçülen sapma açısını (yaw) da içerdiği için bu değerler hafif yukarı yönlü olabilir.

- **Spin sapması ve Coriolis:**
  ```math
  S_g = \frac{30\,m}{t^2 d^3 l (1+l^2)}\left(\frac{v}{2800}\right)^{1/3}\frac{T_F + 460}{519}\,\frac{29.92}{P_{\text{inHg}}}, \qquad z_{\text{spin}} = 1.25\,(S_g + 1.2)\,t_{\text{uçuş}}^{1.83}\ \text{[in]}, \qquad \mathbf{a}_{\text{Cor}} = -2\,\boldsymbol{\Omega}\times\mathbf{v}
  ```
  ($`m`$ grain, $`d`$ inç, $`t`$ ve $`l`$ kalibre; Miller 2005 ve Litz 2009 ampirik bağıntıları.) Yiv adımları (5.56: 178 mm/tur; 7.62: 305 mm/tur) ve mermi boyları sınıf düzeyindedir; 5.56 mermi boyu (23.1 mm) ARL-TR-5182'den alınmıştır. Litz bağıntısı tüfek mermileri için türetildiğinden 9mm profilinde spin sapması kapalıdır. $`\Omega = 7.292\times10^{-5}`$ rad/s; eksenler $`x`$ atış yönü, $`y`$ yukarı, $`z`$ sağ.

---

## Kabul Testleri (T1–T10)

`Test (T1–T10)` düğmesi veya tarayıcı konsolunda `runAllTests()` aşağıdaki kriterleri koşturur:

| Test | Senaryo | Kabul kriteri |
|---|---|---|
| **T1** | Namlu boyu etkisi | $`L`$ arttıkça $`v_0`$ monoton artar, $`\Delta v_0/\Delta L`$ azalır. |
| **T2** | İş–enerji tutarlılığı | $`\int_0^L A P\,dx`$ ile $`\frac{1}{2} \varphi\, m_p v_0^2`$ arası bağıl hata $`\lt  \%1`$. |
| **T3** | Namlu ağız freni | Fren %0 → %50: $`I_{\text{toplam}}`$ $`\gt  \%5`$, $`F_{\text{peak}}`$ $`\gt  \%15`$ düşer; strok $`\ge \%95`$. |
| **T4** | Open vs Closed & cook-off | Closed tetik gecikmesi daha kısa; 5.56mm, $`N_{\text{pre}} = 110`$ (120 atış/dk) + 6 atışta Closed yatak kritik sıcaklığı aşar ve fişek bekleme süresi (60 s) içinde tutuşur; Open'da yatak boş olduğundan risk yok ve $`T_{\text{open}} \le T_{\text{closed}}`$. |
| **T5** | Çoklu atış | 6 atış kesintisiz çevrim, RPM 400–1800 arası. |
| **T6** | Uç değer kararlılığı | Min/max parametrelerde `NaN`/`Infinity` yok. |
| **T7** | Atmosfer & yan rüzgâr | $`\rho(0\text{ m}, 15^\circ\text{C}) = 1.2250 \pm 0.0005`$, $`\rho(4000\text{ m}, -11^\circ\text{C}) = 0.8191 \pm 0.001`$ kg/m³; irtifa ↑ ⇒ süpersonik menzil ↑; rüzgâr ↑ ⇒ yan sapma monoton ↑; 30 °C, %100 nemde yoğunluk %1.2–2.0 düşer ve ses hızı artar. |
| **T8** | Sıfırlama doğruluğu | $`R_{\text{zero}}`$ = 50/100/200/300 m'de $`\lvert y(R_{\text{zero}})\rvert \lt  0.5`$ mm. |
| **T9** | Spin sapması & Coriolis | 5.56 için $`1.3 \lt  S_g \lt  3`$, spin sapması sağa ve monoton; Coriolis kuzey yarıkürede sağa, güneyde sola; doğuya atış batıya göre daha yüksek. |
| **T10** | Menzil kartı (CSV) | 5.56 için 0–800 m arası 50 m aralıklı 17 satır, tüm değerler sonlu; hız ve enerji kesin azalır, uçuş süresi kesin artar; 100/300/500 m satırları dış balistik tablosuyla birebir aynı (aynı RK4 adımı); CSV 1 başlık + 17 satır. |

---

## Doğrulanmış Profil Sonuçları (RK4 Çıktıları)

Tüm profillerde iş–enerji tutarlılığı bağıl hatası $`\lt  \%0.001`$ ve tüm uç değerlerde sıfır `NaN`/`Infinity` olarak doğrulanmıştır:

| Hazır Profil | Mod & Fren | $`P_{\max}`$ (hesaplanan) | $`v_0`$ | $`E_k`$ | RPM | Closed $`F_{\text{peak}}`$ | Open $`F_{\text{peak}}`$ (API) | 300 m Düşüş | 300 m Yan Sapma (4 m/s + spin + Coriolis, φ=40°, kuzey) | Süpersonik Menzil |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **1. Kompakt Hafif (9mm)** | 3'lü · %15 Fren | 235 MPa | 383 m/s | 586 J | 1033 | 576 N | 560 N (**−%2.8**) | −340.8 cm | 101.4 cm | 46 m |
| **2. Standart Piyade (5.56mm)** | Tekli · %35 Fren | 381 MPa | 886 m/s | 1572 J | 645 | 1202 N | 1179 N (**−%1.9**) | −53.2 cm | 32.0 cm | 648 m |
| **3. Ağır Destek (7.62mm)** | 6'lı Seri · %40 Fren | 416 MPa | 852 m/s | 3517 J | 1019 | 1479 N | 1438 N (**−%2.7**) | −54.3 cm | 27.1 cm | 750 m |
| **4. Hassas Uzun Namlu (7.62mm)** | Tekli · %50 Fren | 423 MPa | 830 m/s | 3893 J | 593 | 1372 N | 1343 N (**−%2.1**) | −53.5 cm | 21.5 cm | 805 m |

*T3 Namlu Ağız Freni Doğrulaması (5.56mm Standart Piyade):*
- Fren Yok (%0 Fren): $`F_{\text{peak}} = 1515\text{ N}`$, $`I_{\text{toplam}} = 6.226\text{ N}\cdot\text{s}`$
- %35 Fren (Varsayılan): $`F_{\text{peak}} = 1202\text{ N}`$ (**−%20.7**), $`I_{\text{toplam}} = 5.544\text{ N}\cdot\text{s}`$ (**−%11.0**)
- %50 Fren (3-Odacık): $`F_{\text{peak}} = 1068\text{ N}`$ (**−%29.5**), $`I_{\text{toplam}} = 5.252\text{ N}\cdot\text{s}`$ (**−%15.6**), Strok tamamlama: **%105** (strok kesintisi yok).

*Termal Cook-Off Doğrulaması (5.56mm, $`N_{\text{pre}} = 110`$ ön atış, 120 atış/dk + 6'lı seri, ortam 15 °C):* atış başına namluya 795 J ısı girer (+1.46 K/atış). 60 s bekleme için kritik yatak sıcaklığı **240 °C** (uzun beklemede Semenov sınırı ≈ 218 °C). **Closed-Bolt** yatağı **288 °C**'ye ulaşır; yatakta kalan fişek yaklaşık **33 s** içinde tutuşur. Soğuk namludan bu tempoda eşiğe **96 atışta** ulaşılır. **Open-Bolt** yatağı aynı ısıyı alır (**287 °C**; namlu içi hava akışı $`h_{\text{iç}} = 11.35`$ W/m²K yalnızca ~1 °C soğutur) ama atışlar arasında yatakta fişek beklemediği için cook-off riski yoktur.

---

## Hızlı Başlangıç

Kurulum, derleme veya internet bağlantısı gerektirmez:

1. Depoyu klonlayın veya ZIP olarak indirin.
2. [`index.html`](index.html) dosyasını Chrome, Edge, Firefox veya Safari ile doğrudan açın.
3. Üst menüden **Test (T1–T10)** butonuna basarak tüm kabul testlerini saniyeler içinde otomatik olarak doğrulayın.
4. Profil, mekanizma (**Closed-Bolt / Open-Bolt**) ve atış modunu (**Tekli / 3'lü / Seri 6**) seçip **Ateşle** butonuna tıklayın.
5. Sol panelden **Atmosfer & Dış Balistik** ($`T_{\text{amb}}, h_{\text{alt}}, w_{\text{wind}}, R_{\text{zero}}`$) ile **İç Balistik** (barut sınıfı, yanma hızı, yükleme yoğunluğu) ve **Namlu Ağız Freni** ayarlarını değiştirerek grafikleri ve 3D kesiti inceleyin.
6. Grafik alanından **Parametre Tarama** sekmesine geçerek namlu boyu $`L \in [150, 750]\text{ mm}`$ değişiminin çıkış hızı ve enerjisine etkisini tek ekranda analiz edin.
7. **Sonuçlar** sayfasındaki **Menzil kartı (CSV)** butonuyla 0–800 m arası her 50 m için uçuş süresi, hız, Mach, enerji, düşüş, yan sapma, spin sapması ve açısal düzeltmeleri (`elev_corr_mrad`, `wind_corr_mrad`) içeren CSV'yi indirin. Düzeltme $`-(\text{sapma}_{\text{cm}} \cdot 10)/R_{\text{m}}`$ ile hesaplanır, yani işareti sapmanın tersidir: pozitif değer yukarı/sağa, negatif değer aşağı/sola düzeltme demektir (ör. 500 m'de −50 cm düşüş → +1.0 mrad yukarı). Mermi 800 m'ye ulaşamazsa (ör. 9mm) satırlar ulaşabildiği mesafede biter.
8. Arayüz dili: üst menüdeki **EN / TR** düğmesi Türkçe ile İngilizce arasında geçiş yapar; seçim tarayıcıda saklanır. Bağlantıyla dil seçmek için `index.html?lang=en` veya `?lang=tr` kullanılabilir. CSV'deki faz adları da seçili dilde yazılır.

---

## Ekip

| | GitHub | Katkılarından bazıları |
|---|---|---|
| **Mucteba Özdemir** | [@tilkiii](https://github.com/tilkiii) | Simülatörün geliştirilmesi, fizik modelleri, 3D görselleştirme ve arayüz |
| **Özgür Deniz Akgün** | [@ozgurdenizakgun](https://github.com/ozgurdenizakgun) | Menzil kartı (CSV), T10 testi ve dokümantasyon |
| **Elmas İlksen Eldeş** | [@eelmasilkseneldes](https://github.com/eelmasilkseneldes) | İngilizce grafik ve tablo çevirileri, dile göre sayfa başlığı |

---

## Depo Yapısı

```text
balistik-cad-3d/
├── README.md                     # Proje dokümantasyonu, ekran görüntüleri ve doğrulama tablosu
├── CONTRIBUTING.md               # Katkı rehberi (kurallar, doğrulama kontrol listesi)
├── LICENSE                       # MIT lisansı
├── LICENSES/                     # Üçüncü taraf lisans metinleri (LGPL-3.0, GPL-3.0)
├── .github/                      # Issue ve PR şablonları
├── index.html                    # Tek dosya 3D WebGL simülatör (v4)
└── docs/
    ├── hero_cutaway.jpg          # Simülasyon ekranı: iç balistik yanma ve 3D kesit
    ├── live_muzzle_blast.jpg     # Namlu freni ve şok dalgası
    ├── live_presentation.jpg     # Sunum modu: telemetri ve göstergeler
    ├── live_thermal.jpg          # Termal görünüm, ön seriden sonra
    └── live_gallery.jpg          # Galeri: dış görünüş
```

---

## Lisans

Projenin kendi kodu [MIT lisansı](LICENSE) ile yayımlanır.

**Üçüncü taraf veri:** `index.html` içindeki G1 ve G7 standart sürüklenme tabloları [py-ballisticcalc](https://github.com/o-murphy/py-ballisticcalc) projesinin `drag_tables.py` dosyasından alınmıştır (Copyright © 2023 Yaroshenko Dmytro). Yalnızca biçimleri JavaScript dizisine çevrilmiştir. O proje [LGPL-3.0](LICENSES/LGPL-3.0.txt) lisanslıdır (dayandığı [GPL-3.0](LICENSES/GPL-3.0.txt) metniyle birlikte) ve bu tablolar MIT lisansının kapsamında değildir.

---

> **Kapsam Uyarısı:** Bu proje iç/dış balistik, gaz dinamiği, ısı transferi ve mekanizma kinematiğini görselleştirmek için geliştirilmiş şematik bir simülasyon aracıdır; gerçek üretim ölçüsü veya imalat dosyası içermez.
