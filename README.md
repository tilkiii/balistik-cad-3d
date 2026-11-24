<div align="center">

# BalistikCAD 3D `v2.0`

**Parametrik 3D İç/Dış Balistik, Gaz Basıncı, Geri Tepme, Termal Cook-Off ve Mekanizma Kinematik Simülatörü**

*Fizik Mühendisliği — Specification-Driven Development (SDD) Projesi*

![Platform](https://img.shields.io/badge/Platform-HTML5%20%7C%20WebGL1%20GLSL%20%7C%20Canvas%202D-0f172a?style=flat-square&logo=webgl&logoColor=38bdf8)
![Bağımlılık](https://img.shields.io/badge/Harici%20Ba%C4%9F%C4%B1ml%C4%B1l%C4%B1k-S%C4%B1f%C4%B1r%20(Offline)-14532d?style=flat-square)
![Çözücü](https://img.shields.io/badge/Say%C4%B1sal%20%C3%87%C3%B6z%C3%BCc%C3%BC-RK4%20(4.%20Mertebe)-78350f?style=flat-square)
![Metodoloji](https://img.shields.io/badge/Metodoloji-SDD%20v2.0-1e3a8a?style=flat-square)

<br />

<img src="docs/hero_cutaway.jpg" alt="BalistikCAD 3D Parametrik Kesit ve İç Balistik Görselleştirmesi" width="100%" />

</div>

---

## Proje Hakkında

**BalistikCAD 3D v2.0**, yapay zekâ destekli **Şartname Odaklı Geliştirme (Specification-Driven Development — SDD)** metodolojisi ile tasarlanmış, **sıfır harici bağımlılıkla** doğrudan tarayıcıda çevrimdışı çalışan SolidWorks/ANSYS tarzı etkileşimli bir 3D mühendislik CAD ve balistik simülatörüdür.

Uygulama, üretime yönelik parça/kalıp çizimi yapmak yerine **Fizik Mühendisliği** odağıyla parametrik 3D mekanizma kesiti üzerinde şu fiziksel süreçleri gerçek zamanlı ve süper ağır çekimde modelleyip görselleştirir:

- **İç Balistik & CFD Gaz Basıncı:** Yanma odasından namlu ağzına kadar $P(x)$ ve $P(t)$ basınç profilleri, politropik gaz genleşmesi ($\gamma = 1.25$), Lagrange eksenel basınç gradyanı shader'ı ve gaz portu/piston darbesi.
- **Namlu Ağız Freni & Mach Şok Halkaları:** Parametrik 2 veya 3 odacıklı 3D namlu ağız freni ($\eta_{\text{brake}} \in [0\%, 60\%]$), yanlara püsküren gaz jetleri, Mach şok halkaları, genişleyen Fresnel basınç dalgası ve kıvılcım izleri.
- **Çoklu Atış (Tekli / 3'lü Burst / 6'lı Seri) & Kovan Fırlatma:** Çevrimsel atış hızı (RPM), Open-Bolt / Closed-Bolt API geri tepme karşılaştırması, tetik/horoz/tırnak mekanizması ve her atışta parabolik 3D yörüngeyle dönerek fırlayan pirinç kovan.
- **FLIR Termal Kamera & Cook-Off Analizi:** 4140 çelik namlu ısı kapasitesi ve ön seri atış yükü ($N_{\text{pre}}$) ile eksenel namlu sıcaklık haritası; Closed-Bolt ($T_{\text{cook-off}} = 185^\circ\text{C}$) ve Open-Bolt baca etkisi soğuma farkı.
- **Dış Balistik (0–800 m):** 100 m sıfırlamalı 2D nokta-kütle RK4 yörünge çözücüsü, Mach sayısına bağlı sürüklenme katsayısı $C_d(M)$, düşüş $y(R)$, kalan hız $v(R)$, kinetik enerji ve süpersonik menzil ($M > 1$).

---

## Canlı Uygulama Ekran Görüntüleri (`v2.0`)

<table>
  <tr>
    <td width="50%">
      <img src="docs/live_combustion.png" alt="İç Balistik Yanma ve 3D CAD Kesit Görünümü" width="100%" />
      <p align="center"><b>1. İç Balistik Yanma &amp; 3D CAD Kesit</b><br/><sub>PBR metalik gölgelendirme, 45° kesit taraması, helisel yiv-set, Lagrange gaz gradyanı ve canlı CAD ölçüleri</sub></p>
    </td>
    <td width="50%">
      <img src="docs/live_muzzle_blast.png" alt="Namlu Çıkışı, Mach Şok Halkaları ve Namlu Ağız Freni Jetleri" width="100%" />
      <p align="center"><b>2. Namlu Ağzı Freni &amp; Şok Dalgası</b><br/><sub>Mach şok halkaları, yan gaz jetleri, Fresnel basınç dalgası, kıvılcım izleri ve uçuşta çekirdek</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="docs/live_thermal_ext.png" alt="FLIR Termal Kamera Modu, 3D Kovan Fırlatma ve 0-800m Dış Balistik" width="100%" />
      <p align="center"><b>3. FLIR Termal Kamera (Ironbow), 3D Pirinç Kovan Fırlatma &amp; Dış Balistik (0–800 m)</b><br/><sub>7.62mm Ağır Destek profili, seri atış sırasında eksenel namlu sıcaklık dağılımı ve 0–800 m yörünge düşüş/hız analizi</sub></p>
    </td>
  </tr>
</table>

---

## Sistem Mimarisi

```mermaid
flowchart LR
    A["Parametrik Girdiler<br/>(L, d, t_w, η_brake, P_max, m_b, k, c, N_pre)"] --> B["3D Prosedürel CAD Kernel<br/>(Yivli Namlu, Gaz Pistonu, Fren, Şarjör, 3D Yay)"]
    A --> C["Çoklu Atış RK4 + Termal + Dış Balistik Motoru<br/>(SI Birimleri, 4. Mertebe RK4)"]
    B --> D["Native WebGL1 (3 GLSL Shader)<br/>(Studio PBR / FLIR Termal / CFD Mach Gaz)"]
    C --> D
    D --> E["3D→2D CAD Ölçü & Etiket Katmanı"]
    C --> F["5 Sekmeli Senkronize 2D Grafikler & CSV"]
```

---

## Fiziksel Modelleme Özeti

- **İç Balistik Gaz Basıncı & Çekirdek Kinematiği (Lagrange Yaklaşımı):**
  $$P(x) = \begin{cases} P_{\text{start}} + (P_{\max} - P_{\text{start}})\sin\!\left(\frac{\pi x}{2 x_p}\right), & 0 \le x \le x_p \\ P_{\max}\left(\frac{V_0 + A x_p}{V_0 + A x}\right)^{\gamma}, & x_p < x \le L \end{cases}, \qquad \frac{dv_p}{dt} = \frac{\eta \, P(x_p) \, A}{m_p + \frac{1}{3}m_c}$$
- **Namlu Ağız Freni & Geri Tepme Dinamiği (RK4):**
  $$\beta_{\text{eff}} = \beta_0(1 - \eta_{\text{brake}}), \qquad I_{\text{toplam}} = m_p v_0 + \beta_{\text{eff}} m_c v_0, \qquad m_b \ddot{x}_b + c\dot{x}_b + k x_b + F_{\text{pre}} = F_{\text{drive}}(t) - F_{\text{stop}}$$
- **Termal Cook-Off & Dış Balistik (0–800 m):**
  $$T_{\text{ch}}(N_{\text{pre}}) = T_{\text{amb}} + \tau_s\!\left(1 - e^{-N_{\text{pre}}/\tau_s}\right)\Delta T_{\text{shot}}\cdot 1.65 \cdot \kappa_{\text{cool}}, \qquad \frac{d\mathbf{v}}{dt} = \mathbf{g} - \frac{\rho_{\text{air}} C_d(M) A}{2 m_p} |\mathbf{v}|\mathbf{v}$$

---

## Doğrulanmış Profil Sonuçları (v2.0 RK4 Çıktıları)

Tüm profillerde iş–enerji tutarlılığı bağıl hatası $< \%0.05$ ve tüm uç değerlerde sıfır `NaN`/`Infinity` olarak doğrulanmıştır:

| Hazır Profil | Mod & Fren | $v_0$ | $E_k$ | RPM | Closed $F_{\text{peak}}$ | Open $F_{\text{peak}}$ (API) | 300 m Düşüş | Süpersonik Menzil |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **1. Kompakt Hafif (9mm)** | 3'lü · %15 Fren | 477 m/s | 912 J | 1084 | 1481 N | 939 N (**−%36.6**) | −222.4 cm | 168 m |
| **2. Standart Piyade (5.56mm)** | Tekli · %35 Fren | 753 m/s | 1133 J | 645 | 872 N | 420 N (**−%51.8**) | −72.5 cm | 616 m |
| **3. Ağır Destek (7.62mm)** | 6'lı Seri · %40 Fren | 819 m/s | 3250 J | 1000 | 2003 N | 1428 N (**−%28.7**) | −54.3 cm | > 800 m |
| **4. Hassas Uzun Namlu (7.62mm)** | Tekli · %50 Fren | 845 m/s | 4034 J | 593 | 6189 N | 5122 N (**−%17.3**) | −48.7 cm | > 800 m |

*Termal Cook-Off Doğrulaması (5.56mm, $N_{\text{pre}} = 110$ ön atış + 6'lı seri):* **Closed-Bolt** yatak sıcaklığı **259.1 °C** ile Cook-Off eşiği ($185^\circ\text{C}$) üstünde alarm verirken, **Open-Bolt** açık yatak baca soğutmasıyla **160.9 °C** seviyesinde güvenli kalır.

---

## Hızlı Başlangıç

Kurulum, derleme veya internet bağlantısı gerektirmez:

1. Depoyu klonlayın veya ZIP olarak indirin.
2. [`index.html`](index.html) dosyasını Chrome, Edge, Firefox veya Safari ile doğrudan açın.
3. Üst menüden profil, mekanizma (**Closed-Bolt / Open-Bolt**) ve atış modunu (**Tekli / 3'lü / Seri 6**) seçip **Ateşle** butonuna tıklayın.
4. Sol panelden **Namlu Ağız Freni** veya **Ön Seri Atış Yükü ($N_{\text{pre}}$)** kaydırıcılarını değiştirip **Termal Kamera** ve **Dış Balistik** sekmelerini inceleyin.

---

## Depo Yapısı

```text
balistik-cad-3d/
├── README.md                     # Proje dokümantasyonu, ekran görüntüleri ve doğrulama tablosu
├── CONTRIBUTING.md               # Katkı rehberi (SDD akışı, kurallar, doğrulama kontrol listesi)
├── 1_sartname_promptlari.md      # SDD Teslim Belgesi 1 — Şartname oluşturma promptları
├── 2_teknik_sartname.md          # SDD Teslim Belgesi 2 — v2.0 detaylı teknik şartname
├── index.html                    # Tek dosya 3D WebGL CAD & İç/Dış Balistik Simülatörü (v2.0)
└── docs/
    ├── sozlu_sinav_soru_cevap.md # Sözlü sınav hazırlık soru-cevapları (kod referanslı)
    ├── hero_cutaway.jpg          # Konsept 3D kesit kapak görseli
    ├── live_combustion.png       # v2.0 canlı ekran görüntüsü — İç balistik & 3D kesit
    ├── live_muzzle_blast.png     # v2.0 canlı ekran görüntüsü — Namlu freni & şok dalgası
    └── live_thermal_ext.png      # v2.0 canlı ekran görüntüsü — FLIR termal & dış balistik
```

---

> **Akademik Uyarı:** Bu proje yalnızca Fizik Mühendisliği eğitimi kapsamında iç/dış balistik, gaz dinamiği, ısı transferi ve mekanizma kinematiğini görselleştirmek için geliştirilmiş şematik bir simülasyon aracıdır; gerçek üretim ölçüsü veya imalat dosyası içermez.
