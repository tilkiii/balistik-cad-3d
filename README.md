# BallistiScope v4

BallistiScope is an open-source physics simulator that runs in a web browser. It combines an interactive 3D model with time series and numerical results so you can examine interior and exterior ballistics, mechanism motion, and heat transfer across four schematic profiles.

[Open the simulator](https://tilkiii.github.io/ballistiscope/?lang=en) · [Open in Turkish](https://tilkiii.github.io/ballistiscope/?lang=tr)

![Cutaway view with gas pressure and velocity traces in the Tempered Steel theme](docs/hero_cutaway.jpg)

## Getting started

To run BallistiScope offline, download [`index.html`](index.html) and open it in a browser that supports WebGL 1.

| Page | What you can do |
|---|---|
| Simulation | Select a profile and choose `Fire` to start playback. Drag the timeline to inspect a particular instant. `Telemetry` keeps the plots in sync with the 3D view. |
| Results | Plot pressure and velocity against time or position. The other tabs cover recoil, open- and closed-bolt comparisons, exterior ballistics, and a parameter sweep. |
| 3D Gallery | Rotate the model and use `Show internals` to switch between exterior and cutaway views. |

Select the method label on any Results card to see the assumptions behind that quantity, the atmospheric validity range and the current drag model.

The settings panel shows muzzle velocity, energy, and peak pressure. Select `?` for a short explanation of a parameter. A dot marks each modified setting and its tab. Choose `Reset profile` to restore the selected profile’s defaults.

On a phone, drag with one finger to rotate, pinch to zoom, and swipe outside the 3D view to scroll the page. Tap `Live values` to expand the readings. To inspect a plot, move the pointer or your finger over the curve, or focus the chart and use the left and right arrow keys.

## Views and data

`Section` reveals the interior of the model. `Side Section` moves the camera to a side view. Use both controls together for a side-on cutaway. You can toggle labels, wireframe, and thermal rendering independently.

The thermal view maps simulated temperatures to a schematic color distribution. The scale stays fixed during playback but can change between runs. Check its endpoints before comparing colors across simulations.

<table>
  <tr>
    <td width="50%">
      <img src="docs/live_muzzle_blast.jpg" alt="Muzzle flash and synchronized telemetry" width="100%" />
      <p align="center"><b>Muzzle flash</b><br/><sub>Pressure and velocity traces at the instant of the flash</sub></p>
    </td>
    <td width="50%">
      <img src="docs/live_thermal.jpg" alt="Thermal cutaway after 120 simulated shots" width="100%" />
      <p align="center"><b>Thermal view</b><br/><sub>Temperature distribution for the support machine gun profile after 120 simulated shots</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="docs/live_gallery.jpg" alt="Gallery view of the long-barrel precision profile" width="100%" />
      <p align="center"><b>3D Gallery</b><br/><sub>Exterior view and summary for the long-barrel precision profile</sub></p>
    </td>
  </tr>
</table>

On the Results page, `CSV` exports the time series. `Range card (CSV)` exports samples at 50 m intervals from 0 to 800 m. If the simulated trajectory ends earlier, the file stops at the last available sample.

## Reliability and stoppages

Open **Results → Stoppages** to inspect the sampled bolt motion for each simulated shot. Times start at its first recorded frame. Ignition and muzzle exit are model events. Ejection is an animation cue with a fallback time. The stored event does not record its origin, so a match with the fallback is marked uncertain. The short-stroke flag uses maximum travel over the whole run and cannot certify individual cycles.

The Types panel uses schematic illustrations. The simulator does not predict feeding, ignition, extraction or ejection failures. See [FM 3-22.9, Chapter 3](https://www.moore.army.mil/infantry/DoctrineSupplement/ATP3-21.8/PDFs/fm3_22x9.pdf#page=79) for terminology.

Study data uses the U.S. Army’s 2007 Extreme Dust Test III [test design](https://www.army.mil/article-amp/6627/army_tests_carbines_for_the_third_time_in_extreme_dust) and [M4 event counts](https://www.army.mil/article/6649/m_4_carbine_has_high_soldier_confidence_despite_test). The 882 reported events over 60,000 rounds give 1.47 events per 100 rounds. The illustrative [Wilson interval](https://itl.nist.gov/div898/handbook/prc/section2/prc241.htm) treats events as distinct affected rounds and assumes independent trials at constant probability. Repeated observations on ten weapons may be correlated. No estimate is assigned to any simulator profile.

## Model scope and limitations

The calculations use SI units. The interface also displays lengths in mm, pressures in MPa, and temperatures in °C. The presets support comparisons between model scenarios. Some coefficients are calibrated or assumed. These results cannot establish the performance or safety limits of a real system.

WebGL 1 renders the 3D scene. Canvas 2D draws the charts and annotations. The geometry is schematic, and some parts use different scales for clarity in cutaway views. The application does not produce manufacturing drawings, STL files, or STEP files.

| Component | Method | Output |
|---|---|---|
| Interior ballistics | Lumped-parameter thermodynamic model with fourth-order Runge–Kutta integration (RK4) | Pressure and velocity curves |
| Mechanism | Mass–spring–damper model | Bolt position and mount force |
| Heat transfer | Lumped thermal capacitance, convection, and radiation | Barrel and chamber temperatures and a simulated cook-off indicator |
| Atmosphere and exterior ballistics | Altitude-dependent pressure, humidity correction, G1/G7 drag tables, and a 3D trajectory model | Velocity, energy, drop, and lateral drift |

## Equations, assumptions, and references

### Interior ballistics

The model follows the lumped-parameter approach described by Corner (1950), AMCP 706-150, and STANAG 4367.

```math
V_0 = \frac{C}{\Delta}
```

```math
\begin{aligned}
&P\left[V_0 + A x - \frac{C}{\rho_b}(1-\psi) - \eta C\psi\right] \\[4pt]
&\qquad = (1-\varepsilon) F C\psi - \frac{\gamma-1}{2}\,\varphi m_p v^2
\end{aligned}
```

```math
\begin{aligned}
\frac{\mathrm{d}f}{\mathrm{d}t} &= u_{100} \left(\frac{P}{100\,\mathrm{MPa}}\right)^n \\[6pt]
\psi &= (1+\theta)f - \theta f^2 \\[6pt]
\varphi m_p \frac{\mathrm{d}v}{\mathrm{d}t} &= A P \\[6pt]
\varphi &= 1 + 0.05 + \frac{C}{3m_p}
\end{aligned}
```

C is the propellant mass, ψ the burned fraction, F the propellant force, and η the covolume. The model uses a heat loss fraction ε = 0.135 and an exponent n = 0.8 (AMCP 706-150). The Lagrange pressure gradient gives the following breech pressure.

```math
P_{\mathrm{breech}} = P \frac{1+\frac{C}{2m_p}}{1+\frac{C}{3m_p}}
```

In the model, motion begins when the base pressure exceeds 30 MPa. The interior ballistics solver uses an RK4 time step of 0.25 μs.

The original implementation attributes the closed-vessel parameters to Kirshenbaum et al. (1983, ARLCD-TR-83005). The exact material designation and transcription for the M6 class remain unconfirmed. The single-base M6 class uses F = 927 J/g, η = 1.071 cm³/g, and γ = 1.260. The double-base JA2 class uses F = 1140 J/g, η = 0.996 cm³/g, and γ = 1.225. Each profile’s u<sub>100</sub> is calibrated to a selected peak pressure. Agreement with that pressure therefore provides no independent validation. The loading density Δ represents a class of propellants. The model does not specify a real cartridge load.

### Barrel heating

```math
\begin{aligned}
m c_p \frac{\mathrm{d}T}{\mathrm{d}t}
&= Q\dot{n} - h(T) A_{\mathrm{out}}(T-T_\infty) \\
&\quad - \varepsilon_r \sigma A_{\mathrm{out}}(T^4-T_\infty^4) \\
&\quad - h_{\mathrm{in}} A_{\mathrm{in}}(T-T_\infty) \\[6pt]
Q &= \frac{0.135\, F C}{\gamma-1}
\end{aligned}
```

The model uses the Churchill–Chu natural convection correlation for a horizontal cylinder to calculate h(T). It assumes an emissivity ε<sub>r</sub> = 0.8 for oxidized steel. The [barrel heating study](https://doi.org/10.14429/dsj.74.18460) gives a steel density of 7801 kg/m³ and temperature-dependent heat capacity (Table 1). The simulator holds specific heat fixed at the 293 K value of 480.3 J/(kg·K). The study assumes internal convection of 11.35 W/(m²·K). Applying this term only in open-bolt mode is a simulator assumption. The model approximates localized heating near the throat using the following relation.

```math
T_{\mathrm{chamber}} = T_\infty + 1.65\,(T - T_\infty)
```

### Cook-off in a chambered cartridge

The model uses a Semenov thermal runaway criterion.

```math
\begin{aligned}
\frac{\mathrm{d}T_f}{\mathrm{d}t} &= \frac{T_{\mathrm{chamber}}-T_f}{\tau_k} + \frac{Q}{c_p}\, k(T_f)(1-\alpha) \\[6pt]
\frac{\mathrm{d}\alpha}{\mathrm{d}t} &= k(T_f)(1-\alpha) \\[6pt]
k(T) &= A T^m \exp\left(-\frac{E}{RT}\right)
\end{aligned}
```

The representative nitrocellulose kinetics use ln A = 35, m = −2, and E/R = 15400 K. Hobbs et al. (Sandia SAND2022-13247C) reported these parameters for nitrocellulose in an HMX formulation. The model uses Q = F/(γ−1) and c<sub>p</sub> = 1200 J/(kg·K) and assumes a cartridge–chamber thermal time constant τ<sub>k</sub> = 15 s. The numerical search stops when the modeled cartridge temperature exceeds either the chamber temperature by 50 K or an absolute temperature of 900 K. It uses 0.1 s Euler steps over the selected dwell time for the threshold search and up to 3600 s for the separate time estimate. The displayed threshold estimates the lowest chamber temperature meeting a stopping condition within the selected dwell time. Neither condition defines a measured ignition point or a safe operating limit.

### Muzzle brake and recoil

```math
\begin{aligned}
I_{\mathrm{gas}} &= \frac{1}{2} C v_0 + (1-\eta_{\mathrm{brake}}) I_{\mathrm{muzzle}} \\[6pt]
I_{\mathrm{muzzle}} &= \int \left[\dot{m}\,a^* + (p^*-p_\infty)A\right]\,\mathrm{d}t \\[6pt]
I_{\mathrm{total}} &= m_p v_0 + I_{\mathrm{gas}}
\end{aligned}
```

```math
m_b \ddot{x}_b + c\dot{x}_b + k x_b + F_{\mathrm{pre}} = F_{\mathrm{drive}}(t) - F_{\mathrm{stop}}
```

The gas contribution to recoil combines the in-bore gas momentum ½ C v<sub>0</sub> with the post-exit impulse I<sub>muzzle</sub> from the choked-flow approximation (R = F/T<sub>v</sub>). The brake acts only on the latter term in this model. Discharge assumes a fixed ambient pressure of 101,325 Pa even when altitude changes the exterior atmosphere.

The cycle rate uses the first simulated cycle when its duration exceeds 10 ms. Otherwise the fallback duration is the larger of 52 ms and 72% of the natural period. This estimate has no independent calibration.

### Atmosphere and three-dimensional exterior ballistics

The atmosphere model takes the local air temperature as input.

```math
\begin{aligned}
T_k &= T_{\mathrm{amb}} + 273.15 \\[6pt]
P &= P_0 \left(1-\frac{0.0065\,h_{\mathrm{alt}}}{288.15}\right)^{5.2561} \\[6pt]
\rho_{\mathrm{dry}} &= \frac{P}{287.058\,T_k}
\end{aligned}
```

The model applies the humidity correction from [Picard et al. (2008), CIPM-2007](https://www.nist.gov/system/files/documents/calibrations/CIPM-2007.pdf). It calculates the speed of sound from the molar mass and heat capacity ratio of the humid mixture. The density correction uses the ratio of humid to dry air densities.

```math
\rho = \rho_{\mathrm{dry}}\,\frac{\rho_{\mathrm{CIPM}}(\mathrm{RH})}{\rho_{\mathrm{CIPM}}(0)}
```

The recommended range for the [CIPM-2007 equation, Appendix A.3](https://www.nist.gov/system/files/documents/calibrations/CIPM-2007.pdf) is 15–27 °C and 600–1100 hPa. The simulator accepts temperatures from −20 to +50 °C, so part of that range requires extrapolation. Pressure depends on altitude and excludes day-to-day weather variations. The Environment panel and Results page flag extrapolation. For a dry sea-level reference, [NASA/TP-2006-213486, Table 4](https://ntrs.nasa.gov/api/citations/20060053240/downloads/20060053240.pdf#page=32) lists 288.15 K, 101,325 Pa and 1.2250 kg/m³. Temperature is an input and sea-level pressure is prescribed, so only density provides a calculated comparison here.

```math
\begin{aligned}
\frac{\mathrm{d}\mathbf{v}}{\mathrm{d}t} &= \mathbf{g} - \frac{\rho\,C_d(M)\,A}{2m_p}
\left\lVert\mathbf{v}-\mathbf{w}\right\rVert(\mathbf{v}-\mathbf{w}) \\[6pt]
C_d(M) &= i\,C_{d,\mathrm{G7/G1}}(M)
\end{aligned}
```

The G7 (84 points) and G1 (79 points) reference tables match [py-ballisticcalc’s drag tables](https://github.com/o-murphy/py-ballisticcalc/blob/master/py_ballisticcalc/drag_tables.py) (Git blob `6c7e2c07bde30bb47188a7cc971016028eaf009d`). Mach number, drag coefficient and form factor are dimensionless. The G7 factors are model estimates derived from reported data. The original per-point calculations have not been reproduced. The table below lists the sources and sampling methods for the profile form factors.

| Profile | Model | i | Source and sample selection |
|---|---|---:|---|
| 5.56 mm (4.0 g) | G7 | 1.21 | Silton & Howell, [ARL-TR-5182](https://www.govinfo.gov/content/pkg/GOVPUB-D101-PURL-gpo12992/pdf/GOVPUB-D101-PURL-gpo12992.pdf) (2010), M855, Table 8 (C<sub>X0</sub>, M 1.18–2.62) |
| 7.62 mm (9.7 g) | G7 | 1.28 | AD0815788, M80 projectile, Table II (C<sub>D</sub>, M 1.30–2.77, median) |
| 7.62 mm (11.3 g) | G7 | 1.16 | McCoy, BRL-MR-3733 (1988), M118, Table 2 (lower envelope, M 1.40–2.18) |
| 9 mm (8.0 g) | G1 | 0.94 | Representative assumption. No matching independent measurement verifies this factor. |

For 9 mm projectiles, [Courtney et al., Tables 3 and A3](https://arxiv.org/pdf/1608.06500#page=8) report Doppler measurements and compare measured ballistic coefficients with published manufacturer values. A manufacturer specification and a separate flight measurement have different evidentiary roles. Neither establishes a G1 form factor of 0.94 for this generic profile. Projectile identity, reference drag curve and velocity interval must match.

The M80 and M118 table references above are retained from the original documentation pending direct verification. Yaw may contribute to drag in the M118 measurements and affect the estimated form factor.

### Spin drift and Coriolis acceleration

```math
\begin{aligned}
S_g &= \frac{30m}{t^2 d^3 l(1+l^2)}
\left(\frac{v}{2800}\right)^{1/3}
\frac{T_F+460}{519}
\frac{29.92}{P_{\mathrm{inHg}}} \\[8pt]
z_{\mathrm{spin}} &= 1.25\,(S_g+1.2)\,t_{\mathrm{flight}}^{1.83}\quad [\mathrm{in}] \\[6pt]
\mathbf{a}_{\mathrm{Cor}} &= -2\,\boldsymbol{\Omega}\times\mathbf{v}
\end{aligned}
```

The empirical relations from Miller (2005) and Litz (2009) use mass in grains, diameter in inches, and t and l in calibers. The twist rates (178 mm per turn for 5.56 mm and 305 mm per turn for 7.62 mm) and projectile lengths represent broad classes. The 5.56 mm profile uses a projectile length of 23.1 mm from ARL-TR-5182. The 9 mm profile disables spin drift because the Litz relation was developed for rifle projectiles. The model uses Ω = 7.292×10<sup>−5</sup> rad/s. The x-axis points downrange, y points upward, and z points to the right.

## Example simulation results

Each row uses the initial settings of the corresponding profile. Values are rounded to match the interface. The relative difference between the two work–energy calculations is below 0.001% for all four profiles. This measures internal numerical consistency. It does not quantify agreement with physical measurements.

| Profile | Bolt | Shots | Peak pressure (MPa) | Muzzle velocity (m/s) | Energy (J) |
|---|---|---:|---:|---:|---:|
| Compact | Open | 3 | 235 | 383 | 586 |
| Infantry rifle | Closed | 1 | 381 | 886 | 1572 |
| Support machine gun | Open | 6 | 416 | 852 | 3517 |
| Long-barrel precision | Closed | 1 | 423 | 830 | 3893 |

To reproduce a row, select its profile on the Simulation page, choose `Reset profile`, and compare the three readings in the settings panel.

## Numerical convergence

This check measures how much the results change with a smaller solver time step. It covers error from the numerical method only and does not measure agreement with experiments. All inputs are the default profile settings.

The table shows the difference between the default interior ballistics time step (0.25 μs) and a reference run at 0.03125 μs.

| Profile | Peak pressure | Muzzle velocity | Energy |
|---|---:|---:|---:|
| Compact | 0.0122% | 0.0013% | 0.0026% |
| Infantry rifle | 0.0024% | 0.0005% | 0.0011% |
| Support machine gun | 0.0007% | 0.0001% | 0.0002% |
| Long-barrel precision | 0.0071% | 0.0011% | 0.0021% |

Across all tested steps from 0.0625 μs to 1 μs, the difference stayed below 0.05% for peak pressure and below 0.01% for velocity and energy. It does not shrink steadily because events such as the start of motion fall on a discrete time step.

The exterior ballistics solver uses a 2.5 ms time step. The range card interpolates linearly between the two steps on either side of each distance. Compared with a reference run at 0.078 ms, the drop and drift at 100, 300, and 800 m changed by less than 0.05 cm and the velocity by less than 0.01 m/s for all four profiles.

## Acceptance tests

Choose `Test (T1–T10)` on the Results page to run all ten scenarios. You can also inspect the results in the browser console.

```js
const report = window.runAllTests()
console.table(report.results)
```

`report.allPass` is `true` only when all ten scenarios meet their acceptance criteria. The tests check specified software behavior. Experimental validation requires independent measurements and an uncertainty analysis.

| Test | Behavior checked |
|---|---|
| T1 | Velocity increases across four sampled barrel lengths. The slope over the first interval exceeds the slope over the last. |
| T2 | The relative difference between pressure-derived work and the model’s kinetic energy term is below 1%. |
| T3 | The comparison of two brake settings meets the specified thresholds for impulse reduction, peak force reduction, and minimum stroke. |
| T4 | The open- and closed-bolt scenarios compare delay, chamber temperature, and the simulated ignition indicator. |
| T5 | The model records six shot events and the calculated cycle rate falls within the test range. |
| T6 | Two extreme parameter combinations test selected mechanical and trajectory outputs for numerical errors. |
| T7 | The test checks two reference air densities, the effects of humidity, supersonic range, and changes in drift with crosswind. |
| T8 | The largest absolute vertical error across four zero distances is below 0.5 mm. |
| T9 | The test checks the direction and growth of spin drift and how the Coriolis effect varies with latitude and direction. |
| T10 | The reference profile produces 17 range card rows. Selected distances match the results table, and each drop value corresponds to the exact distance. The test also checks trends in velocity, energy, and flight time, along with CSV structure. |

See the [contributing guide](CONTRIBUTING.md) for the code structure and instructions for testing changes.

## License

The project’s own code is available under the [MIT License](LICENSE).

The G1 and G7 drag tables were converted from `drag_tables.py` in [py-ballisticcalc](https://github.com/o-murphy/py-ballisticcalc) to JavaScript arrays (Copyright © 2023 Yaroshenko Dmytro). The tables retain their [LGPL-3.0 license](LICENSES/LGPL-3.0.txt). The repository also includes the corresponding [GPL-3.0 text](LICENSES/GPL-3.0.txt).
