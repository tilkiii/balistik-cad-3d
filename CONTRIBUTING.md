# Contributing to BallistiScope

BallistiScope runs offline from a single [`index.html`](index.html) file. Read the [model scope and limitations](README.md#model-scope-and-limitations) before proposing a change to the simulator.

## 1. Project requirements

- Cite the source of each new physical model or constant in the pull request and, where relevant, in the README. Include the equation, variable definitions, units, and a reference to a paper, standard, or public dataset.
- Add an acceptance test to `runAllTests()` for new behavior. Preserve existing tests and their acceptance criteria.
- Keep the application self-contained and compatible with WebGL 1. Do not introduce a build step, npm packages, CDNs, or external fonts or images.
- Use SI units for calculations. Convert interface inputs such as mm, g, and MPa at the calculation boundary. Use kelvin for thermodynamic calculations and °C for display.
- Keep models schematic. Exclude manufacturing dimensions, fabrication drawings, STL or STEP exports, and technical specifications for actual weapons.

## 2. Contribution workflow

1. Open a [GitHub issue](https://github.com/tilkiii/ballistiscope/issues) or claim an existing one.
2. Create a branch from `main`. Use a descriptive name such as `feat/chart-labels`, `fix/mobile-layout`, or `docs/readme`.
3. Implement application changes in [`index.html`](index.html). For a new physical model, document its parameter range and sources and add the next numbered test (T11, T12, and so on).
4. Complete the checks in [Section 4](#4-verification-checklist). Update the README and screenshots when the change affects them.
5. Open a pull request and complete the [pull request template](.github/pull_request_template.md).

## 3. Code structure and style

The script in `index.html` groups related functions by responsibility.

| Area | Responsibility | Entry points |
|---|---|---|
| Presets and state | Profile defaults, active parameters, and camera state | `PRESETS`, `params`, `viewState` |
| Physics | Interior ballistics, bolt motion, heat transfer, and exterior ballistics | `runSimulation`, `computeExternalBallistics` |
| Geometry | Procedural mesh generation | `buildHollowTubeX`, `buildHelicalRifling`, `rebuildCadGeometry` |
| WebGL | Shaders and 3D rendering | `initWebGL`, `render3D`, `drawLitMesh`, `drawGasMesh` |
| Overlays and charts | Annotations and 2D plots | `renderCadOverlay`, `renderCharts`, `drawDualPlot` |
| Interface and animation | Parameter changes and playback | `recomputeAll`, `tick` |

- Use plain JavaScript in strict mode, two-space indentation, and `const` or `let`. Avoid `var`.
- Give physical constants descriptive names and document their units in comments. Group them with the related constants in `runSimulation`.
- For new ordinary differential equations, follow the existing fourth-order Runge–Kutta pattern (k1–k4) and document the time step.
- Keep the physics engine independent of the DOM. For the same inputs, `runSimulation` should return the same frames and summary.
- Provide all interface text in English and Turkish. Use `T(tr, en)` for dynamic strings and `I18N_STATIC` for static labels. Code identifiers may be in English.
- Preserve explanatory comments and update them when the corresponding behavior changes.

## 4. Verification checklist

### Browser and interface

- [ ] Open `index.html` directly via `file://` in Chrome and Firefox. Check the console for errors and the network panel for external requests.
- [ ] Check all four profiles with `Fire`. Cover single shots, three-shot bursts, and six-shot sequences in both open- and closed-bolt modes.
- [ ] Confirm that each simulated shot ejects a separate case and that the cycle rate appears during multi-shot playback.
- [ ] Check the charts at the slider limits for rendering errors and non-finite values.

### Acceptance tests

On the Results page, select `Test (T1–T10)` in both English and Turkish. Alternatively, run `window.runAllTests()` in the browser console for each language. Check that `allPass` is true and review the individual results against the [acceptance criteria](README.md#acceptance-tests).

| Test | What to review |
|---|---|
| T1 | Velocity increases at the four sampled lengths. The initial slope exceeds the final slope. |
| T2 | The relative work–energy difference stays below 1%. |
| T3 | Impulse, peak force, and stroke meet the comparison criteria. |
| T4 | The open- and closed-bolt scenarios meet the delay, temperature, and ignition criteria. |
| T5 | The simulation records six shot events and a cycle rate within the expected range. |
| T6 | Selected outputs pass the numerical checks for both extreme parameter combinations. |
| T7 | Reference air densities, humidity effects, supersonic range, and crosswind drift meet the expected conditions. |
| T8 | The maximum absolute vertical error at the four zero distances stays below 0.5 mm. |
| T9 | Spin drift and Coriolis effects follow the expected trends. |
| T10 | Range card values, row counts, and CSV structure agree with the reference scenario. |

### Exports and documentation

- [ ] On the Results page, select `Range card (CSV)` for the reference infantry rifle profile. Expect a header and 17 data rows from 0 to 800 m at 50 m intervals. Compare the 100, 300, and 500 m rows with the exterior ballistics table. Shorter trajectories end at the last available sample.
- [ ] Open the time series exported with `CSV` and verify the column names and order against the header below.
- [ ] Update the [example results](README.md#example-simulation-results) if the reported values change.

```csv
t_ms,shot,phase,pressure_MPa,proj_pos_mm,proj_vel_ms,bolt_pos_mm,recoil_force_N,chamber_temp_C
```

For an optional numerical check outside the browser, you can copy the presets and physics functions into a temporary JavaScript file and run it with Node.js. Keep temporary scripts out of the repository.

## 5. Commits and pull requests

Write short commit messages in Turkish using the imperative mood. Conventional Commits prefixes such as `feat`, `fix`, and `docs` are optional.

When GitHub opens the pull request template, fill in each applicable section. Report the checks you actually ran and note any remaining limitations.

## 6. Versions and screenshots

When changing the version number, update the following locations together.

- The HTML `<title>`, both translations of `document.title` in `translateStatic`, and the `<span class="ver">` in the application header
- The title and any version references in [README.md](README.md)
- Both CSV filename prefixes, currently `ballistiscope_v4_` and `ballistiscope_v4_range_card_`

Capture the four README screenshots in English at the same 1440 × 900 viewport. Save them as JPEG files in [`docs/`](docs/) and preserve the existing filenames and capitalization.

| File | View |
|---|---|
| [hero_cutaway.jpg](docs/hero_cutaway.jpg) | Cutaway with telemetry |
| [live_muzzle_blast.jpg](docs/live_muzzle_blast.jpg) | Muzzle flash with pressure and velocity traces |
| [live_thermal.jpg](docs/live_thermal.jpg) | Thermal cutaway |
| [live_gallery.jpg](docs/live_gallery.jpg) | Exterior view in the 3D Gallery |

Use relative paths when embedding screenshots in the README.

## 7. Questions

Open an [issue](https://github.com/tilkiii/ballistiscope/issues) or comment on the relevant pull request. For questions about the physics model, include a reference to the book, paper, or standard you are discussing.
