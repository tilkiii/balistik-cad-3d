# BallistiScope v4

BallistiScope, iç ve dış balistiği, mekanizma hareketini ve ısınmayı tarayıcıda görselleştiren açık kaynaklı bir fizik simülatörüdür. Dört şematik profil için 3B görünümü, zaman serilerini ve sayısal sonuçları birlikte sunar.

[Simülatörü aç](https://tilkiii.github.io/ballistiscope/) · [Türkçe başlat](https://tilkiii.github.io/ballistiscope/?lang=tr)

![Tav Çeliği temasında kesit, gaz basıncı ve hız eğrileri](docs/hero_cutaway.jpg)

## Başlangıç

Çevrimdışı kullanım için [`index.html`](index.html) dosyasını kaydedip WebGL 1 destekleyen bir tarayıcıda açın. Kurulum, derleme veya harici kaynak gerekmez. İlk açılışta dil İngilizcedir. `TR` ve `EN` düğmeleriyle yaptığınız seçim tarayıcıda saklanır.

| Sayfa | Kullanım |
|---|---|
| Simülasyon · Simulation | Bir profil seçin. `Ateşle` ile oynatın veya zaman çubuğuyla bir anı inceleyin. `Telemetri`, eğrileri aynı zaman noktasında gösterir. |
| Sonuçlar · Results | Basınç ve hızı zamana veya konuma göre inceleyin. Diğer sekmeler geri tepmeyi, açık ve kapalı sürgü karşılaştırmasını, dış balistiği ve parametre taramasını gösterir. |
| 3B Galeri · 3D Gallery | Modeli döndürün. `İç yapıyı göster` ile dış görünüm ve kesit arasında geçiş yapın. |

Ayar paneli çıkış hızını, enerjiyi ve tepe basıncını gösterir. `?` düğmesi parametreyi açıklar. Değiştirilen ayarlar ve ilgili sekmeler bir noktayla işaretlenir. `Profili sıfırla` seçili profilin başlangıç değerlerini geri yükler.

Telefonda modeli tek parmakla döndürün, iki parmakla yakınlaştırın. Sayfayı kaydırmak için 3B alanın dışında sürükleyin. `Anlık değerler` ölçümleri açar. Grafiklerde bir örneği okumak için fareyi veya parmağınızı eğri üzerinde gezdirin. Klavyeyle grafiğe odaklanıp sağ ve sol okları kullanabilirsiniz.

## Görünümler ve veriler

`Kesit` modelin içini açar. `Yan Kesit` kamerayı yandan bakacak şekilde konumlandırır. Profili yandan kesitte incelemek için iki denetimi birlikte kullanın. Etiketler, tel kafes ve termal görünüm ayrı ayrı açılabilir.

Termal görünüm, modelin hesapladığı sıcaklıklardan üretilen şematik bir renk dağılımıdır. Renk ölçeği her simülasyon için belirlenir ve oynatma sırasında sabit kalır. Farklı çalıştırmaları karşılaştırırken ölçek uçlarındaki sıcaklıkları kontrol edin.

<table>
  <tr>
    <td width="50%">
      <img src="docs/live_muzzle_blast.jpg" alt="Atış anında namlu parlaması ve telemetri" width="100%" />
      <p align="center"><b>Namlu ağzı efektleri</b><br/><sub>Namlu parlamasıyla eşzamanlı basınç ve hız eğrileri</sub></p>
    </td>
    <td width="50%">
      <img src="docs/live_thermal.jpg" alt="120 atışlık ön serinin ardından termal kesit" width="100%" />
      <p align="center"><b>Termal görünüm</b><br/><sub>Destek profilinde 120 atışlık ön serinin ardından şematik sıcaklık dağılımı</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="docs/live_gallery.jpg" alt="Uzun namlulu profilin galeri görünümü" width="100%" />
      <p align="center"><b>Galeri</b><br/><sub>Uzun namlulu profilin dış görünüşü ve sonuç özeti</sub></p>
    </td>
  </tr>
</table>

Sonuçlar sayfasında `CSV` zaman serisini, `Menzil kartı (CSV)` mesafeye göre örneklenmiş sonuçları indirir. Menzil kartı 0–800 m aralığında 50 m adımlarla oluşturulur. Yörünge daha erken sonlanırsa dosya son erişilen örnekle biter.

## Modelin kapsamı

Hesaplar SI birimlerine dayanır. Arayüzde uzunluk için mm, basınç için MPa ve sıcaklık için °C de kullanılır. Hazır profiller karşılaştırma amaçlıdır. Bazı katsayılar kalibre edilmiş veya varsayılmıştır. Sonuçlar gerçek bir sistemin performansını ya da güvenlik sınırlarını belirlemek için kullanılamaz.

3B sahne WebGL 1 ile, grafikler ve açıklamalar Canvas 2D ile çizilir. Kesitte bazı parçalar okunabilirlik için farklı ölçeklerde gösterilir. Modeller şematiktir. Uygulama imalat çizimi, STL veya STEP dosyası üretmez.

| Bileşen | Yöntem | Gösterilen sonuç |
|---|---|---|
| İç balistik | Toplu parametreli termodinamik model ve dördüncü mertebeden Runge–Kutta yöntemi (RK4) | Basınç ve hız eğrileri |
| Mekanizma | Kütle, yay ve sönüm modeli | Sürgü konumu ve gövde kuvveti |
| Isı transferi | Toplu ısıl kapasite, taşınım ve ışınım | Namlu ve yatak sıcaklıkları, modelin ısıl tutuşma göstergesi |
| Atmosfer ve dış balistik | İrtifaya bağlı basınç, nem düzeltmesi, G1/G7 sürüklenme tabloları ve üç boyutlu yörünge hesabı | Hız, enerji, düşüş ve yanal sapma |

<details>
<summary>Denklemler, varsayımlar ve kaynaklar</summary>

### İç balistik

Model, Corner (1950), AMCP 706-150 ve STANAG 4367’deki toplu parametre yaklaşımını temel alır.

```text
P (V_0 + A x − (C/ρ_b)(1−ψ) − η C ψ) = (1−ε) F C ψ − (γ−1) · ½ φ m_p v²
V_0 = C/Δ

df/dt = u_100 · (P/100 MPa)^n
ψ = (1+θ) f − θ f²
φ m_p dv/dt = A P
φ = 1 + 0.05 + C/(3 m_p)
```
C barut kütlesi, ψ yanmış kesir, F barut kuvveti, η kovolüm, ε = 0.135 ısı kaybı payı, n = 0.8 (AMCP 706-150). Kama basıncı P<sub>kama</sub> = P (1 + C/(2m<sub>p</sub>))/(1 + C/(3m<sub>p</sub>)) (Lagrange gradyanı). Modelde taban basıncı 30 MPa’yı aşınca hareket başlar. İç balistikte RK4 zaman adımı 0.25 μs’dir.

Kirshenbaum ve arkadaşlarının kapalı kap verilerine göre (1983, ARLCD-TR-83005) tek bazlı M6 sınıfı F = 927 J/g, η = 1.071 cm³/g, γ = 1.260 alınır. Çift bazlı JA2 sınıfı F = 1140 J/g, η = 0.996 cm³/g, γ = 1.225 alınır. Her profilin u<sub>100</sub> değeri, profil için seçilen tepe basıncına göre kalibre edilmiştir. Bu nedenle tepe basıncının referans değere yakınlığı bağımsız doğrulama sağlamaz. Δ (yükleme yoğunluğu) sınıf düzeyindedir. Gerçek fişek dolum tarifi içermez.

### Namlu ısınması

```text
m c_p dT/dt = Q ṅ − h(T) A_dış(T − T_∞) − ε_r σ A_dış(T⁴ − T_∞⁴) − h_iç A_iç (T − T_∞)
Q = 0.135 F C/(γ − 1)
```
h(T) yatay silindir için Churchill–Chu doğal taşınım bağıntısından hesaplanır. Oksitli çelik yüzey için ε<sub>r</sub> = 0.8 varsayılır. Çelik ρ = 7801 kg/m³, c<sub>p</sub> = 480.3 J/(kg·K) ve namlu içi doğal taşınım h<sub>iç</sub> = 11.35 W/(m²K) Mărmureanu ve ark. 2024 (Defence Science Journal 74(1)) çalışmasından alınmıştır. h<sub>iç</sub> yalnızca açık sürgüde uygulanır. Yatak sıcaklığı T<sub>yatak</sub> = T<sub>∞</sub> + 1.65 (T − T<sub>∞</sub>) (boğaz yoğunlaşması).

### Cook-off (yatakta bekleyen fişek, Semenov ısıl patlaması)

```text
dT_f/dt = (T_yatak − T_f)/τ_k + (Q/c_p) k(T_f) (1−α)
dα/dt = k(T_f)(1−α)
k(T) = A T^m e^(−E/(RT))
```
Nitroselüloz kinetiği ln A = 35, m = −2, E/R = 15400 K (Hobbs ve ark., Sandia SAND2022-13247C, HMX bileşimindeki NC için verilmiş, burada temsili olarak kullanılır), Q = F/(γ−1), c<sub>p</sub> = 1200 J/(kg·K). Fişek–yatak ısıl zaman sabiti τ<sub>k</sub> = 15 s varsayımdır. Fişek, T<sub>f</sub> yatak sıcaklığını 50 K aşınca tutuşmuş sayılır. Seçilen bekleme süresinde tutuşmaya yol açan en düşük yatak sıcaklığı "kritik sıcaklık" olarak gösterilir.

### Namlu ağız freni ve geri tepme

```text
I_gaz = ½ C v_0 + (1 − η_brake) I_ağız
I_ağız = ∫ (ṁ a* + (p* − p_∞) A) dt
I_toplam = m_p v_0 + I_gaz
m_b ẍ_b + c ẋ_b + k x_b + F_pre = F_drive(t) − F_stop
```
Gazın geri tepmeye katkısı iç balistikten hesaplanır. Namlu içindeki gaz momentumu ½ C v<sub>0</sub> ve mermi çıktıktan sonra namludaki gazın ağızdan boğulmuş akış (choked flow) varsayımıyla boşalmasının itkisi I<sub>ağız</sub> (R = F/T<sub>v</sub>) bu katkıyı oluşturur. Fren yalnızca bu ard etkiyi saptırır.

### Atmosfer ve üç boyutlu dış balistik

```text
T_k = T_amb + 273.15 (yerel sıcaklık girdisi)
P = P_0 · (1 − 0.0065 h_alt/288.15)^5.2561
ρ_kuru = P/(287.058 T_k)
```

Nem düzeltmesi için [Picard ve ark. (2008), CIPM-2007](https://www.nist.gov/system/files/documents/calibrations/CIPM-2007.pdf) bağıntısı kullanılır. Kuru hava yoğunluğu, ρ<sub>CIPM</sub>(RH) / ρ<sub>CIPM</sub>(0) oranıyla çarpılır. Ses hızı, nemli karışımın mol kütlesi ve özgül ısı oranıyla hesaplanır.

CIPM-2007 için önerilen aralık 15–27 °C ve 600–1100 hPa’dır. Uygulamadaki −20 ile +50 °C arasındaki seçeneklerin bir bölümü bu aralığın dışındadır. Bu koşullarda nem düzeltmesi bir ekstrapolasyondur. Basınç irtifadan hesaplanır. Günlük meteorolojik basınç değişimleri modele girmez.

```text
dv/dt = g − [ρ C_d(M) A/(2 m_p)] · |v − w| · (v − w)
C_d(M) = i · C_d,G7/G1(M)
```
G7 (84 nokta) ve G1 (79 nokta) tabloları BRL kökenli standart referans verileridir. Açık kaynaklı py-ballisticcalc `drag_tables.py` dosyasından alınmıştır. Profillerin G7 form faktörleri için kullanılan ölçüm kaynakları ve örneklerin nasıl seçildiği aşağıdaki tabloda gösterilmiştir.

| Profil | Model | i | Kaynak (açık erişim) |
|---|---|---:|---|
| 5.56 mm (4.0 g) | G7 | 1.21 | Silton & Howell, ARL-TR-5182 (2010), M855, Tablo 8 (C<sub>X0</sub>, M 1.18–2.62) |
| 7.62 mm (9.7 g) | G7 | 1.28 | AD0815788, M80 mermisi, Tablo II (C<sub>D</sub>, M 1.30–2.77, medyan) |
| 7.62 mm (11.3 g) | G7 | 1.16 | McCoy, BRL-MR-3733 (1988), M118, Tablo 2 (alt zarf, M 1.40–2.18) |
| 9 mm (8.0 g) | G1 | 0.94 | Doğrulanmamış temsili değer (açık ölçüm bulunamadı) |

M118 ölçümlerinde yönelim açısının sürüklenmeye katkısı, tahmin edilen form faktörünü etkileyebilir.

### Spin sapması ve Coriolis

```text
S_g = [30·m/(t² d³ l (1+l²))] · (v/2800)^(1/3) · [(T_F + 460)/519] · (29.92/P_inHg)
z_spin = 1.25 (S_g + 1.2) t_uçuş^1.83 [in]
a_Cor = −2 Ω×v
```
(Miller 2005 ve Litz 2009 bağıntılarında kütle grain, çap inç, t ve l kalibre cinsinden ifade edilir.) Yiv adımları (5.56 mm için 178 mm/tur, 7.62 mm için 305 mm/tur) ve mermi boyları sınıf düzeyindedir. 5.56 mm profilindeki mermi boyu (23.1 mm) ARL-TR-5182'den alınmıştır. Litz bağıntısı tüfek mermileri için türetildiğinden 9 mm profilinde spin sapması kapalıdır. Ω = 7.292×10<sup>−5</sup> rad/s. Eksenler x atış yönü, y yukarı, z sağ.

</details>

## Örnek simülasyon sonuçları

Aşağıdaki değerler her profilin başlangıç ayarlarıyla hesaplanmış ve ekrandaki hassasiyete yuvarlanmıştır. İş–enerji hesabındaki bağıl fark dört profilde de %0,001’in altındadır. Bu fark, model içindeki iki hesap arasındaki tutarlılığı ifade eder. Gerçek bir sistemin ölçüm hatasını göstermez.

| Profil | Sürgü | Atış sayısı | Tepe basıncı (MPa) | Çıkış hızı (m/s) | Enerji (J) |
|---|---|---:|---:|---:|---:|
| Kompakt | Açık | 3 | 235 | 383 | 586 |
| Piyade tüfeği | Kapalı | 1 | 381 | 886 | 1572 |
| Destek makinalı | Açık | 6 | 416 | 852 | 3517 |
| Uzun namlu hassas | Kapalı | 1 | 423 | 830 | 3893 |

Bir satırı yeniden üretmek için Simülasyon sayfasında ilgili profili seçin, `Profili sıfırla` düğmesine basın ve ayar panelindeki üç değeri karşılaştırın.

## Kabul testleri

Sonuçlar sayfasındaki `Test (T1–T10)` düğmesi on senaryoyu çalıştırır. Aynı sonuçlara tarayıcı konsolundan da erişebilirsiniz.

```js
const report = window.runAllTests()
console.table(report.results)
```

`report.allPass` yalnızca bütün senaryoların kabul koşulları sağlandığında `true` döndürür. Testler yazılımın tanımlı davranışlarını sınar. Deneysel geçerliliği değerlendirmek için bağımsız ölçümler ve belirsizlik analizi gerekir.

| Test | Kontrol edilen davranış |
|---|---|
| T1 | Örneklenen dört namlu boyunda hız artar. İlk aralıktaki eğim son aralıktakinden büyüktür. |
| T2 | Basınçtan hesaplanan iş ile modelin kinetik enerji terimi arasındaki bağıl fark %1’in altındadır. |
| T3 | İki fren ayarı karşılaştırıldığında toplam itki ve tepe kuvveti için tanımlanmış düşüş eşikleri ile asgari strok koşulu sağlanır. |
| T4 | Açık ve kapalı sürgü senaryolarında gecikme, sıcaklık ve modelin tutuşma göstergesi karşılaştırılır. |
| T5 | Altı atış olayı kaydedilir ve hesaplanan çevrim hızı test aralığında kalır. |
| T6 | İki uç parametre birleşiminde seçili mekanik ve yörünge çıktılarında sayısal hata aranır. |
| T7 | İki referans hava yoğunluğu, nemin etkisi, süpersonik uçuş mesafesi ve yan rüzgârla sapmanın değişimi kontrol edilir. |
| T8 | Dört sıfırlama mesafesindeki en büyük mutlak düşey hata 0,5 mm’nin altındadır. |
| T9 | Dönmeden kaynaklanan sapmanın yönü ve artışı ile Coriolis etkisinin enleme ve yöne göre değişimi sınanır. |
| T10 | Referans profilin menzil kartında 17 veri satırı bulunur. Seçili mesafelerdeki sonuçlar tabloyla eşleşir. Hız, enerji ve uçuş süresinin değişimi ile CSV yapısı kontrol edilir. |

Uygulamanın kod yapısı ve değişikliklerin nasıl sınanacağı [katkı rehberinde](CONTRIBUTING.md) açıklanır.

## Lisans

Projenin kendi kodu [MIT lisansı](LICENSE) ile yayımlanır.

G1 ve G7 sürüklenme tabloları [py-ballisticcalc](https://github.com/o-murphy/py-ballisticcalc) projesindeki `drag_tables.py` dosyasından JavaScript dizilerine dönüştürülmüştür (Copyright © 2023 Yaroshenko Dmytro). Tabloların [LGPL-3.0](LICENSES/LGPL-3.0.txt) lisansı korunur. İlgili [GPL-3.0](LICENSES/GPL-3.0.txt) metni de depoda yer alır.
