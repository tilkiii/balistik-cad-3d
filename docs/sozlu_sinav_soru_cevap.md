# BalistikCAD 3D v2.0 — Sözlü Sınav Soru-Cevap Hazırlık Dosyası

> Bu dosya sözlü sınava hazırlık içindir. Cevaplar kısa tutuldu; her cevabın sonunda kodda nerede olduğu verildi.
> Sayısal değerler, `index.html` içindeki fizik motorunun Node.js ile doğrudan çalıştırılmasından alındı (aksi yazılmadıkça **Standart Piyade 5.56mm** profili, Closed-Bolt, tekli atış).
> Satır numaraları v2.0 `index.html` içindir; kod değişirse kayabilir.

**İçindekiler:** A. Genel & SDD · B. İç Balistik · C. Geri Tepme & Mekanizma · D. Termal · E. Dış Balistik · F. Sayısal Yöntemler · G. WebGL & Görselleştirme · H. Tuzak Sorular & Bilinen Sınırlamalar · Hızlı Sayı Kartı

---

## A. Genel & SDD

**1. Şartname Odaklı Geliştirme (SDD) nedir, bu projede nasıl uyguladın?**
Önce *ne* yapılacağını tanımlayan bir teknik şartname yazılır, kod bu şartnameye göre üretilir ve şartnamedeki kabul kriterleriyle doğrulanır. Projede sıra şöyleydi: promptlar ([`1_sartname_promptlari.md`](../1_sartname_promptlari.md)) → teknik şartname ([`2_teknik_sartname.md`](../2_teknik_sartname.md)) → tek dosya uygulama ([`index.html`](../index.html)) → T1–T6 testleriyle doğrulama (şartname §7).

**2. Prompt dosyasında neden yapay zekâ cevapları yok?**
Teslim belgesi olarak *benim* gereksinimleri nasıl tanımladığımı göstermesi gerekiyor. Yapay zekâ çıktısının kendisi şartname (2. belge) ve koddur; prompt dosyasına karışırsa kimin ne yazdığı belirsizleşir.

**3. Neden tek HTML dosyası ve sıfır bağımlılık?**
Kurulum ve internet gerektirmesin, her tarayıcıda çevrimdışı açılsın (şartname §1.2). Bu yüzden Three.js gibi kütüphaneler yerine native WebGL1 ve kendi matris fonksiyonları (`M4.perspective`, `M4.lookAt`) kullanıldı → [index.html#L1550-L1575](../index.html#L1550-L1575).

**4. Uygulamanın 5 modülü nedir?**
(1) Parametrik 3D CAD kernel, (2) çoklu atış RK4 fizik & termal motor, (3) WebGL1 shader motoru, (4) 3D→2D ölçü/etiket katmanı, (5) telemetri, grafik ve CSV. Fizik motoru [`runSimulation`](../index.html#L1042-L1498) ve [`computeExternalBallistics`](../index.html#L961-L1040) içinde.

**5. Projenin kapsamı ne değil?**
Üretim çizimi, STL/STEP, gerçek tolerans içermez. Geometri şematiktir ve parametrelerle ölçeklenir (şartname §1.2, §8.4).

---

## B. İç Balistik

**6. Basınç profili $P(x)$ nasıl modellendi?**
İki faz var. Yanma fazında ($0 \le x \le x_p = 0.10L$) basınç $P_{start} = 0.08P_{max}$ değerinden $P_{max}$ değerine sinüsle çıkar. Genleşme fazında politropik genleşme uygulanır: $P = P_{max}\left(\frac{V_0 + A x_p}{V_0 + A x}\right)^{\gamma}$ → [`pressureAtX`, L1096-L1106](../index.html#L1096-L1106).

**7. Neden $\gamma = 1.25$, neden hava için olan 1.4 değil?**
Barut yanma ürünleri (CO, CO₂, H₂O, N₂) çok sıcak ve çok atomlu gazlardır. Titreşim serbestlik dereceleri devreye girdiği için $c_p/c_v$ oranı düşüktür; iç balistikte tipik değer 1.2–1.26 aralığındadır → [L1061](../index.html#L1061).

**8. $m_{eff} = m_p + m_c/3$ ifadesindeki 1/3 nereden geliyor?**
Bu Lagrange varsayımıdır. Gaz yoğunluğu namlu boyunca uniform kabul edilir, gaz hızı ise kamarada 0'dan çekirdek tabanında $v_p$'ye doğrusal artar. Gazın kinetik enerjisi $\int_0^{x}\frac12 \frac{m_c}{x}\left(v_p\frac{s}{x}\right)^2 ds = \frac12\frac{m_c}{3}v_p^2$ olur. Yani barut gazının üçte biri çekirdekle birlikte hızlanıyormuş gibi davranır → [L1065](../index.html#L1065).

**9. $\eta = 0.88$ neyi temsil ediyor?**
Sürtünme, yiv kazıma (engraving) ve namlu duvarına ısı kaybını tek bir verim katsayısında toplar. İvme $a = \eta P A / m_{eff}$ olarak hesaplanır → [L1060](../index.html#L1060), [L1270](../index.html#L1270).

**10. 5.56mm profilinde tepe ivme ne kadar?**
$A = \pi(5.56\text{ mm})^2/4 = 2.43\times10^{-5}\text{ m}^2$, tepe taban kuvveti $380\text{ MPa}\times A \approx 9.2\text{ kN}$. $a_{max} = 0.88\times 9226 / 0.00455 \approx 1.8\times10^6\text{ m/s}^2$, yani yaklaşık **180 000 g**. Namlu içi süre ≈ **1.07 ms**, $v_0 \approx 753\text{ m/s}$ (Mach 2.2), $E_k \approx 1133\text{ J}$.

**11. Gaz portu nasıl modellendi?**
Çekirdek $x_{gas} = 0.66L$ noktasını geçince gaz darbesi (`gasPulse`) aktifleşir ve görselde gaz tüpü/piston parlar. Sürgüyü tahrik eden kuvvet ise $F_{drive} = \kappa_{bolt}\,P A$ ($\kappa_{bolt} = 0.78$) olarak sürgü ODE'sine girer → [L1072](../index.html#L1072), [L1297](../index.html#L1297), [L1264-L1274](../index.html#L1264-L1274).

**12. T2 iş–enerji testi neyi doğruluyor?**
$\eta\int_0^L P A\,dx$ (orta nokta kuralı, 400 hücre) ile RK4'ün verdiği $\frac12 m_{eff}v_0^2$ karşılaştırılır. Bağıl hata %0.01–%0.04 çıkıyor (5.56mm: %0.041) → [L1108-L1114](../index.html#L1108-L1114), [L1431](../index.html#L1431). *Dikkat:* bu test fiziği değil **entegratörü** doğrular (bkz. Soru 33).

---

## C. Geri Tepme, Namlu Ağız Freni & Mekanizma

**13. Toplam geri tepme itkisi nasıl hesaplanıyor?**
$I = m_p v_0 + \beta_{eff} m_c v_0$. İkinci terim namludan çıkan gaz jetinin itkisidir; $\beta_0 = 1.35$ değeri gazın çekirdekten daha hızlı çıktığını ifade eder. Serbest geri tepme hızı $v_{free} = I/M_{sys}$, enerjisi $E = \frac12 M_{sys} v_{free}^2$. 5.56mm için $I \approx 4.10\text{ N·s}$, $v_{free} \approx 1.21\text{ m/s}$, $E \approx 2.5\text{ J}$ → [L1433-L1440](../index.html#L1433-L1440).

**14. Namlu ağız freni sürgü çevrimini neden bozmuyor?**
Fren gaz portunun **akış aşağısındadır**. Sürgü tahriki frenlenmemiş itkiyle (`I_gasRaw`) hesaplanır; frenlenmiş itki (`I_gasBraked`) yalnızca gövde/omuz kuvvetine girer → [L1311-L1323](../index.html#L1311-L1323). Doğrulama: fren %0 ve %50 iken strok oranı aynı (1.018).

**15. Fren %35 olmasına rağmen toplam itki neden sadece ~%12.5 düşüyor?**
Fren yalnızca gaz jeti terimini ($\beta m_c v_0$) azaltır, çekirdek momentumunu ($m_p v_0$) azaltamaz. 5.56mm'de gaz terimi toplamın küçük bir kısmıdır. 9mm'de $m_c$ çok küçük olduğu için %15 fren yalnızca ~%0.9 düşüş sağlar.

**16. Sürgü hareket denklemi nedir?**
$m_b\ddot x_b = F_{drive} - kx_b - F_{pre} - c\dot x_b - F_{stop}$. Burada $F_{pre} = 0.035k$ yay ön yüküdür. $F_{stop}$ arka/ön tamponu sert yay–sönümleyici olarak modeller ($k_{buf} = 1.2\times10^5\text{ N/m}$, $c_{buf} = 380\text{ N·s/m}$) → [`boltAccel`, L1137-L1147](../index.html#L1137-L1147).

**17. Yay–kütle doğal periyodu nedir, ne işe yarar?**
$T_n = 2\pi\sqrt{m_b/k}$. 5.56mm'de $2\pi\sqrt{0.38/900} \approx 129\text{ ms}$ çıkar. Çevrim süresi ölçülemediğinde (tekli atış) RPM tahmini için kullanılır → [L1444-L1446](../index.html#L1444-L1446).

**18. RPM nasıl hesaplanıyor?**
Çoklu atışta ilk çevrimin gerçek süresi ölçülür ve $\text{RPM} = 60/\Delta t_{cycle}$ hesaplanır. Closed-Bolt'ta süre, sürgünün kapanıp bir sonraki atışın başladığı ana kadar ölçülür → [L1394-L1395](../index.html#L1394-L1395). Open-Bolt'ta sürgü tampondan sekip ileri döndüğünde ölçülür → [L1370-L1371](../index.html#L1370-L1371). Tekli atışta $0.72\,T_n$ tahmini kullanılır.

**19. Open-Bolt ve Closed-Bolt farkı nedir?**
Closed-Bolt'ta sürgü kapalıdır ve horoz iğneye vurur; tetik gecikmesi kısadır (5.56mm: **2.5 ms**). Open-Bolt'ta sürgü arkada bekler, tetiğe basılınca ileri koşar ve fişeği ateşler; gecikme çok uzundur (5.56mm: **41.9 ms**) → [L1185-L1235](../index.html#L1185-L1235).

**20. API (Advanced Primer Ignition) etkisi nedir, nasıl modellendi?**
Open-Bolt'ta fişek, sürgü hâlâ ileri hareket ederken ateşlenir. Sürgünün ileri momentumu $p_{fwd} = m_b|v_b|$ (5.56mm: 0.71 kg·m/s), %45 verimle (`apiEff`) geri tahrik itkisini önce "yer". Bu süre boyunca sürgü kuvveti sıfırdır, gövde kuvveti de 0.35 ile ölçeklenir → [L1219-L1224](../index.html#L1219-L1224), [L1250-L1261](../index.html#L1250-L1261). Sonuç: tepe kuvvet 872 N'dan 420 N'a düşer (−%52).

**21. Kovan ne zaman fırlatılıyor?**
Sürgü geri giderken strokun %45'ini geçtiği anda (`tEjectMs`) → [L1353-L1355](../index.html#L1353-L1355).

---

## D. Termal Model & Cook-Off

**22. Atış başına namlu ne kadar ısınıyor?**
Barut enerjisinin %13.5'i çeliğe geçer: $Q = 0.135\, m_c \cdot 4.05\text{ MJ/kg}$. 5.56mm'de $Q \approx 902\text{ J}$, namlu+yaka kütlesi ≈ 1.14 kg, $c_p = 490\text{ J/(kg·K)}$ → ortalama $\Delta T \approx 1.6^\circ\text{C}$/atış. Fişek yatağında bu değer $\times 1.65$ olur → [L1079-L1094](../index.html#L1079-L1094).

**23. Ön atış yükü formülündeki $\tau_s(1-e^{-N/\tau_s})$ ne anlama geliyor?**
Her atışta eklenen ısıyla, sıcaklık farkıyla orantılı soğuma dengelenir. Etkin atış sayısı $N_{pre}$ küçükken ≈ $N_{pre}$ olur, büyüdükçe $\tau_s$'ye doyar. Bu, birinci dereceden bir sistemin (Newton soğuması) ayrık karşılığıdır.

**24. 5.56mm, $N_{pre} = 110$ + 6'lı seri için sonuç nedir?**
Closed-Bolt **259.1 °C** çıkar ve 185 °C eşiğini aştığı için cook-off alarmı verir. Open-Bolt **160.9 °C**'de güvenli kalır. Open-Bolt'ta $\tau_s$ 95'tir (Closed'da 195), soğuma çarpanı 0.72'dir ve atışlar arası Newton soğuma katsayısı yaklaşık 2.1 kat büyüktür → [L1403-L1405](../index.html#L1403-L1405).

**25. Open-Bolt'ta cook-off riski neden "yok" sayılıyor?**
Atış bitince sürgü arkada kilitlenir ve yatakta fişek kalmaz. Sıcak yatağa temas eden bir fişek olmadığı için kendiliğinden ateşlenme mümkün değildir. Kodda risk yalnızca `mode === 'closed'` için değerlendirilir → [L1449-L1450](../index.html#L1449-L1450).

**26. "Güvenli seri atış sayısı" (`safeBurstRounds`) nasıl bulunuyor?**
Doyum formülü ters çevrilir: $N = -\tau_s\ln\left(1 - \frac{N_{req}}{\tau_s}\right)$. Burada $N_{req} = (185 - 22)/\Delta T_{step}$ olur. 5.56mm Closed-Bolt için ≈ 74 atış → [L1451-L1455](../index.html#L1451-L1455).

---

## E. Dış Balistik

**27. Dış balistik denklemleri nedir?**
2D nokta-kütle modeli: $\dot v_x = -k_D v\,v_x$, $\dot v_y = -g - k_D v\,v_y$, $k_D = \frac{\rho C_d(M) A}{2m_p}$. RK4 ile $\Delta t = 2.5\text{ ms}$ adımla 800 m'ye kadar entegre edilir → [L1005-L1036](../index.html#L1005-L1036).

**28. $C_d(M)$ nasıl modellendi?**
Önce kesitsel yoğunluktan bir taban $C_d$ bulunur (0.24–0.42 arası; 5.56mm: 0.298). Sonra Mach'a göre ölçeklenir: ses altında ×0.82, transonik bölgede M≈1.05 civarında tepe (×1.28), süpersonikte $0.95 + 0.28/M$ → [`dragCd`, L967-L976](../index.html#L967-L976).

**29. 100 m sıfırlama nasıl yapılıyor?**
Küçük bir açıyla başlanır, 100 m'deki yükseklik $y$ hesaplanır ve açı $\theta \leftarrow \theta - y/100$ ile düzeltilir; döngü 3 tur çalışır. Bu düzeltme, küçük açıda $y \approx 100\,\theta$ doğrusallaştırmasına dayanır → [L978-L992](../index.html#L978-L992). (Bkz. Soru 36.)

**30. 5.56mm dış balistik sonuçları?**

| Menzil | Hız | Düşüş | $E_k$ |
|---:|---:|---:|---:|
| 100 m | 667 m/s | ≈ 0 cm | 889 J |
| 300 m | 521 m/s | −72.5 cm | 543 J |
| 500 m | 403 m/s | −291.5 cm | 325 J |
| 800 m | 275 m/s | −11.4 m | 151 J |

Süpersonik menzil (M > 1): **616 m**.

---

## F. Sayısal Yöntemler

**31. Neden RK4, neden Euler değil?**
RK4 4. mertebedendir; global hata $O(\Delta t^4)$ olur, Euler'de ise $O(\Delta t)$. Sürgü–tampon temasında sert (stiff'e yakın) kuvvetler oluştuğu için Euler enerji biriktirip kararsızlaşabilir.

**32. Zaman adımı yeterli mi, nasıl gösterirsin?**
Namlu içi adım $\Delta t = 4\,\mu\text{s}$, yani 1.07 ms'de ~270 adım. Adımı yarıya indirdim (2 µs): $v_0$ 0.1 m/s hassasiyetinde değişmedi, $I$ yalnızca 4.101 → 4.100 N·s oldu. Çözüm yakınsamıştır → [L1241](../index.html#L1241). Diğer adımlar: gaz boşalımı 20 µs, sürgü çevrimi 250 µs, dış balistik 2.5 ms.

**33. (Tuzak) İç balistik ODE'sini çözmek için gerçekten RK4 gerekli miydi?**
Hayır, aslında gerekli değil. $P$ yalnızca $x$'e bağlı olduğundan iş–enerji teoremiyle analitik çözüm var: $\frac12 m_{eff}v^2(x) = \eta A\int_0^x P\,dx$. RK4'ün asıl gerekli olduğu yer, çekirdekle **eşzamanlı** çözülen sürgü ODE'si ile dış balistiktir (hava direnci $v$'ye doğrusal olmayan biçimde bağlı). T2 testi de bu yüzden entegratör doğrulaması sayılır.

---

## G. WebGL & Görselleştirme

**34. Kaç shader programı var, ne yapıyorlar?**
Üç program var:
- **Lit:** stüdyo PBR benzeri metal görünüm, FLIR termal mod, Fresnel şok kabuğu ve 45° kesit taraması → [L1880-L2022](../index.html#L1880-L2022)
- **Gas:** namlu içi basınç gradyanı ve namlu ağzında Mach elmasları → [L2024-L2080](../index.html#L2024-L2080)
- **Line:** ölçü çizgileri ve kıvılcım noktaları

**35. Mach şok elmasları ve termal mod shader'da nasıl yapılıyor?**
Mach elmasları için `sin(u·18.85)` kullanılır; 18.85 ≈ 6π olduğundan jet boyunca 3 periyodik parlak bölge çıkar. Bu görsel bir temsildir, CFD çözümü değildir. Termal mod sıcaklığı 20–200 °C aralığında normalize eder ve Ironbow paletine (4 renk durağı) eşler. Namluda eksenel profil uygulanır: yatak tarafı ×1.12, namlu ağzı ×0.45 → [L1919-L1960](../index.html#L1919-L1960).

**36. 1 ms'lik iç balistik nasıl izlenebilir hâle geliyor?**
Ağır çekim hızı 0.0015x–0.25x arasında seçilebilir. Ayrıca her atışın namlu içi penceresinde hız otomatik olarak en fazla 0.0022x'e düşürülür, yani 1 ms gerçek zamanda ≈ 0.45 s sürer → [L3323-L3332](../index.html#L3323-L3332).

---

## H. Tuzak Sorular & Bilinen Sınırlamalar

> Hoca bunları sorabilir. Dürüst ve hazırlıklı cevap vermek, bilmiyormuş gibi görünmekten çok daha iyi.

**37. Namlu boyu uzadıkça hız neden hiç doymuyor? Optimum namlu boyu yok mu?**
Modelde kamara hacmi $V_0 = 0.16AL$ namlu boyuyla orantılı, tepe noktası da $x_p = 0.10L$. Bu yüzden $P$ yalnızca $x/L$'nin fonksiyonu olur, iş $\propto L$ ve **$v_0 \propto \sqrt{L}$** çıkar. Doğrulama: $L$ = 200 mm'de 528 m/s, 750 mm'de 1023 m/s; $528\sqrt{750/200} = 1023$ ✓. T1 ("marjinal artış azalır") sağlanıyor, ama gerçekte kamara hacmi namludan bağımsızdır ve uzun namluda sürtünme basıncı geçince hız düşmeye başlar. Bu bir model sınırlamasıdır.

**38. T3 testi "tepe kuvvet düşmeli" diyor; gerçekten düşüyor mu?**
Kısmen. Fren %0'dan %50'ye çıkınca **toplam itki** her profilde düşüyor (5.56mm: 4.69 → 3.85 N·s). Ancak **tepe kuvvet** 8 profil/mod kombinasyonunun 7'sinde değişmiyor. Tek istisna 5.56mm Open-Bolt (505 → 420 N). Sebebi şu: tepe kuvvet gaz jetinden değil, sürgünün arka tampona çarpmasından geliyor (strok oranı > 1). Bu, şartname ile kod arasında bilinen bir tutarsızlık; v2.1'de düzeltilmesi planlanabilir.

**39. Şartname "Newton yinelemesi" diyor, kodda Newton var mı?**
Tam olarak yok. Türev hesaplanmıyor; sabit eğimli ($dy/d\theta \approx 100\text{ m}$) bir düzeltme yapılıyor. Bu, Newton'un sabit Jacobian'lı (basitleştirilmiş) hâlidir. Ayrıca kod yorumu "2 iterasyon" diyor ama döngü 3 kez çalışıyor; sıfırlama uçuşu da Euler ile entegre ediliyor → [L978-L992](../index.html#L978-L992).

**40. Ses hızı ve hava yoğunluğu tutarlı mı?**
$\rho = 1.225\text{ kg/m}^3$ ISA deniz seviyesi (15 °C) değeridir. $a = 343\text{ m/s}$ ise 20 °C'ye karşılık gelir (15 °C'de 340.3 m/s olmalı). Fark ~%0.8; süpersonik menzili birkaç metre etkiler. Atmosferin sıcaklık/irtifa bağımlılığı modelde yok.

**41. Modelin en büyük varsayımları neler?** (şartname §8)
1D iç balistik (basınç kesitte homojen), sabit $\gamma$, barut yanma hızı yasası yerine öngörülmüş $P(x)$ profili, toplu-parametre termal model (FEM yok), nokta-kütle 2D dış balistik (rüzgâr, spin, Magnus ve Coriolis yok) ve şematik geometri.

**42. Bu model gerçek bir mühimmat verisiyle karşılaştırıldı mı?**
Sonuçlar mertebe olarak gerçekçi aralıkta (5.56mm ~750 m/s, 9mm ~470 m/s), ama $\eta$, $\beta_0$, $\kappa_{bolt}$ gibi katsayılar ayarlanmış (kalibre edilmiş) değerlerdir. Ölçülmüş verilerle sistematik bir doğrulama yapılmadı. Doğrulama iç tutarlılık testleriyle (T1–T6) sınırlıdır.

---

## Hızlı Sayı Kartı (5.56mm)

| Büyüklük | Değer |
|---|---|
| $v_0$ / Mach | 753 m/s / 2.19 |
| $E_k$ | 1133 J |
| Namlu içi süre | 1.07 ms |
| Tepe ivme | ≈ 1.8 × 10⁶ m/s² (≈ 180 000 g) |
| İş–enerji hatası | %0.041 |
| $I_{toplam}$ / $v_{free}$ / $E_{geri tepme}$ | 4.10 N·s / 1.21 m/s / 2.5 J |
| Tetik gecikmesi (Closed / Open) | 2.5 ms / 41.9 ms |
| Tepe kuvvet (Closed / Open) | 872 N / 420 N |
| $T_n$ (yay–kütle) | 129 ms |
| 300 m düşüş / süpersonik menzil | −72.5 cm / 616 m |
| Cook-off ($N_{pre}$ = 110 + 6 atış) | Closed 259.1 °C ⚠ / Open 160.9 °C ✓ |
