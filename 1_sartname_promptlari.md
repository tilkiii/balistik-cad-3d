# Şartname Oluşturma Promptları (SDD Süreci)

> **Not:** Bu belge yalnızca teknik şartnamenin (`.md`) oluşturulması ve v2.0/v2.1 geliştirmeleri sürecinde yapay zekâya yöneltilen kullanıcı komutlarını (prompt) içermektedir. Yapay zekâ çıktıları dâhil edilmemiştir.

---

## Prompt 1 — Kapsam, Problem Tanımı ve Sistem Mimarisi

Fizik Mühendisliği bölümü dersi kapsamında, Specification-Driven Development (SDD) yöntemiyle geliştirilecek interaktif ve 3 boyutlu (3D) bir "Parametrik İç/Dış Balistik ve Mekanizma Kinematik CAD Simülatörü (BalistikCAD 3D)" için kapsamlı bir teknik şartname (.md) hazırlamanı istiyorum.

Amacımız gerçek bir silahın üretime yönelik mekanik parça çizimlerini (STL/STEP) çıkarmak değil; akademik ve mühendislik odaklı bir 3D parametrik şematik kesit CAD modeli üzerinde farklı namlu/mekanizma tasarımlarının iç balistik, gaz basıncı, mermi çıkış hızı, geri tepme, namlu ısınması ve dış balistik fiziğini görselleştirmektir.

İlk aşamada şartnamenin şu ana bölümlerini yapılandır:
1. Proje amacı, akademik kapsam ve sınırlar (üretim çizimi değil, fiziksel/kinematik simülasyon odaklı).
2. Kurulum gerektirmeden tarayıcıda çevrimdışı çalışabilecek tek dosya HTML/JS/WebGL teknik mimarisi (harici CDN bağımlılığı olmadan).
3. Kullanıcının seçebileceği 4 farklı parametrik tasarım profili (Kompakt Hafif 9mm, Standart Piyade 5.56mm, Ağır Destek 7.62mm, Hassas Uzun Namlu 7.62mm) ve her profilde değiştirilebilecek CAD/balistik/termal parametreleri.

---

## Prompt 2 — Fiziksel ve Matematiksel Modellerin Detaylandırılması

Şartnamenin "Fiziksel ve Matematiksel Modelleme" bölümünü Fizik Mühendisliği standartlarına uygun şekilde tüm denklemleri, SI birimleri, değişken tanımları ve sayısal çözüm yöntemleriyle detaylandır. Özellikle şu 6 fiziksel alt modeli içermeli:

1. **İç Balistik Gaz Basıncı Modeli:** Namlu boyunca çekirdek konumuna bağlı basınç profili $P(x)$ için yanma fazı (ateşleme basıncından tepe basıncı $P_{\max}$ değerine çıkış) ve politropik gaz genleşme fazı ($\gamma = 1.25$) denklemleri.
2. **Mermi Çekirdeği Kinematiği:** Lagrange gaz kütlesi düzeltmesi ($m_{\text{eff}} = m_p + m_c/3$) ve namlu sürtünme/ısı kaybı verimi ($\eta$) dâhil edilerek ivme $a(t)$, hız $v(t)$, namlu çıkış hızı $v_0$ ve kinetik enerji $E_k$ hesabı.
3. **Geri Tepme Mekaniği ve Namlu Ağız Freni:** Momentumun korunumu, namlu ağız freni verimliliği ($\eta_{\text{brake}} \in [0, 0.60]$) ile modüle edilen gaz jeti itkisi ($\beta_{\text{eff}} = \beta_0(1-\eta_{\text{brake}})$), sürgü–yay–sönümleyici sisteminin RK4 çözümü ve çoklu atışta çevrimsel atış hızı (RPM) hesabı.
4. **Open-Bolt ve Closed-Bolt Çoklu Atış Kinematiği:** Tekli, 3'lü Burst ve 6'lı Seri atış modlarında tetik gecikmesi (lock-time), Open-Bolt ileri sürgü momentumunun (API) ilk geri tepme itkisini azaltması, çevrim sonunda sürgünün açık/kapalı kilitlenmesi.
5. **Namlu/Yatak Isıl Modeli ve Cook-Off Analizi:** Barut kimyasal enerjisinden çelik namlu duvarına aktarılan ısı, ön seri atış yükü ($N_{\text{pre}}$) altında taşınımlı/ışınımlı ısıl denge, Closed-Bolt ($T_{\text{cook-off}} = 185^\circ\text{C}$) ve Open-Bolt baca etkisi soğuma farkı.
6. **Dış Balistik (0–800 m) Yörünge Modeli:** 100 m sıfırlamalı 2 boyutlu nokta-kütle hareketi, Mach sayısına bağlı sürüklenme katsayısı $C_d(M)$, menzile göre düşüş $y(R)$, kalan hız $v(R)$, kinetik enerji $E_k(R)$ ve süpersonik menzil ($M > 1$).

---

## Prompt 3 — Gelişmiş 3D CAD Görselleştirme, Efektler ve Arayüz Gereksinimleri

Şartnameye SolidWorks/ANSYS düzeyinde 3D CAD görselleştirme ve kullanıcı arayüzü (UI/UX) gereksinimlerini ekle:

- **3D WebGL PBR Metalik Gölgelendirme ve Kesit Tarama:** Kavisli yüzeylerde pürüzsüz vertex normalleri, prosedürel stüdyo ortam yansıması, 3D Kesit (Cutaway) düzlemlerinde 45° teknik CAD kesit taraması ve CAD kenar (crease) çizgileri.
- **Detaylı Parametrik Mekanizma Parçaları:** Kademeli namlu ve namlu içi helisel yiv-set kanalları, üstte gaz bloğu/gaz portu/piston, parametrik 2 veya 3 odacıklı 3D namlu ağız freni, Picatinny raylı gövde, sürgü ve gerçek zamanlı sıkışan 3D sarmal yay, tampon, altta mühimmat beslemeli kesit şarjör, animasyonlu tetik/horoz (Closed-Bolt) veya tetik tırnağı (Open-Bolt) ve ateşleme sonrası parabolik yörüngeyle 3D dönerek fırlayan pirinç kovan.
- **CFD Gaz, Mach Şok Halkaları ve Termal Kamera Modu:** Namlu içinde Lagrange eksenel basınç gradyanı shader'ı, gaz portundan pistona ilerleyen sıcak gaz darbesi, namlu çıkışında Mach şok halkaları, namlu freninden yanlara püsküren gaz jetleri, genişleyen küresel basınç dalgası (Fresnel) + kıvılcımlar ve namlu/yatak sıcaklığını FLIR/Ironbow paletiyle gösteren **Termal Kamera** modu.
- **3D Ölçü/Parça Etiketleri ve 5 Sekmeli Grafikler:** 3D sahneye projekte edilen canlı CAD ölçü okları ($L$, Strok) ve parça etiketleri; eşzamanlı $P(t)$, $P(x)$, $F(t)/x_b(t)$, Open vs Closed karşılaştırması ve 0–800 m Dış Balistik grafikleri + CSV telemetri ihracı.

---

## Prompt 4 — Doğrulama, Test Senaryoları ve Model Varsayımları

Şartnameyi tamamlamak için doğrulama testleri ve akademik sınırlamalar bölümlerini ekle ve tüm belgeyi tutarlı tek bir Markdown (`.md`) teknik şartnamesi (v2.0) olarak düzenle:

1. **Doğrulama ve Kabul Kriterleri:** Namlu boyu etkisi, iş–enerji tutarlılığı ($< \%1$), yay–kütle doğal periyodu, Open-Bolt vs Closed-Bolt API kuvvet azalımı ve cook-off sıcaklık farkı, namlu freni geri tepme düşüşü, dış balistik enerji azalımı ve uç değerlerde sayısal kararlılık testleri.
2. **Model Varsayımları ve Akademik Sınırlamalar:** 1D iç balistik, sabit politropik üs, nokta-kütle dış balistik (rüzgâr/Coriolis hariç), toplu-parametre (lumped-capacitance) eksenel profilli termal yaklaşım ve şematik 3D CAD geometrisi kabullerini açıkça belirt.

---

## Prompt 5 — v2.1 Geliştirmeleri (T3 Düzeltmesi, Atmosfer Modeli, Yan Rüzgâr, Sıfırlama, Parametre Tarama ve Test Paneli)

Şartnameyi ve simülatörü v2.1 sürümüne yükseltmek için şu 6 yeni gereksinimi önce teknik şartnameye (`2_teknik_sartname.md`), ardından tek dosya uygulamaya (`index.html`) ekle (harici bağımlılık eklemeden):

1. **T3 Namlu Ağız Freni Düzeltmesi:** Namlu ağız freni verimliliği ($\eta_{\text{brake}}$) arttığında yalnızca toplam geri tepme itkisi değil, gövdeye iletilen tepe geri tepme kuvveti ($F_{\text{peak}}$) de anlamlı biçimde düşmeli; ancak mekanizma sürgü çevrimi ve tam strok tamamlanması bozulmamalı.
2. **Yan Rüzgâr Sapması:** Dış balistik modelini 3 boyutlu nokta-kütle hareketine genişleterek yan rüzgâr hızına ($w_{\text{wind}}$) bağlı yanal sapma $z(R)$ hesabını ve grafiğini ekle.
3. **Atmosfer Modeli (ISA):** Ortam sıcaklığı ($T_{\text{amb}}$) ve irtifaya ($h_{\text{alt}}$) göre barometrik hava yoğunluğu $\rho(h, T)$ ve ses hızı $a(T)$ hesabını dış balistik çözücüsüne entegre et.
4. **Ayarlanabilir Sıfırlama Mesafesi:** Sabit 100 m yerine kullanıcının seçebileceği sıfırlama mesafesi ($R_{\text{zero}} \in [50, 300]\text{ m}$) için nişan açısı çözücüsü ekle.
5. **Parametre Tarama Grafiği:** Namlu boyuna ($L \in [150, 750]\text{ mm}$) karşı mermi çıkış hızı $v_0(L)$ ve kinetik enerji $E_k(L)$ eğrilerini gösteren yeni bir grafik sekmesi ekle.
6. **Tek Tuşla Otomatik Doğrulama Paneli:** Tarayıcı içinde tek tuşla T1–T6 şartname kabul testlerini koşturup başarı/hata durumlarını özetleyen bir doğrulama paneli ekle.

