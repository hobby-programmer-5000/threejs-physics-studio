# threejs-physics-studio

Real-time WebGL 2.0 hyperrealistic simulation studio combining orbital mechanics, shallow-water & open-ocean optics, and architectural PBR lighting in a single `index.html` file (406.8 KB / 397 KiB, zero build step), paired with a zero-JavaScript 22-source technical reference audit (`report.html`).

![Studio Preview](assets/preview-banner.png)

## Live Pages (After Enabling GitHub Pages)

- Interactive 3D Studio at `https://hobby-programmer-5000.github.io/threejs-physics-studio/`
- Technical Reference Audit (22 Primary Sources) at `https://hobby-programmer-5000.github.io/threejs-physics-studio/report.html`
- Code & Literature Fact-Check Log in [`REFERENCE_AUDIT.md`](REFERENCE_AUDIT.md)
- 58s Narrated Showcase Video in [`assets/demo-58s.mp4`](assets/demo-58s.mp4)

## Simulation Modules

| Mode | Core Numerical, Optical & Hyperrealistic PBR Formulation | Verified Benchmark |
| :--- | :--- | :--- |
| **1. Solar Gravity** | 4th-order Yoshida symplectic integrator, 1PN Schwarzschild relativistic perihelion correction, Gladman mutual Hill-radius orbital layout, Claret solar limb darkening (`u = 0.58`, `v = 0.22`), `1024x512` 16x-anisotropic planet PBR maps (`MeshPhysicalMaterial` ocean clearcoat `0.32`), Cassini/Keeler ring profile, and Nishita/Bruneton Rayleigh (`lambda^-4`) + Mie (`g = 0.76`) limb scattering | `0` collisions and `0.00002%` relative energy drift (`dE/E0`) across `10,800` simulated days |
| **2. Fluid & Wave** | `160x160` (`25,600`-vertex) explicit 2D wave PDE with negative-Laplacian Snell caustic refraction over linear-sRGB river cobbles, Pope & Fry pure-water spectral absorption (`[0.28, 0.045, 0.015] m^-1`), real-time `512x512` `HalfFloatType` planar reflection camera, double-slit diffraction, refractive/iridescent ballistic splash droplets (`ior = 1.333`), and Tessendorf trochoidal Gerstner swell with Jacobian crest-folding whitecap foam (`J = J_xx*J_zz - J_xz^2`) + continuous `560m` Fresnel horizon expanse | Zero square-patch seam; real-time planar reflections & ripple caustics |
| **3. 3D Interior** | Enclosed architectural cutaway with `512x256` `HalfFloatType` HDR environment probes (`PMREMGenerator`), multi-scatter `MeshPhysicalMaterial` (boucle microfiber `sheen: 0.88`, honey-oak polyurethane `clearcoat: 0.38`, brushed brass `anisotropy: 0.75`, refractive + Abbe-dispersive crystal `transmission: 0.96, dispersion: 0.45`), `2048px` PCF soft shadows + `GTAOPass`, and a Count Rumford hearth running a `48`-step IGN-jittered 3D volumetric raymarched fire shader with physical inverse-square Night Mood chiaroscuro | `69/69` headless WebGL 2.0 E2E assertions passed with `0` console, page, or GLSL errors |

## Controls & Internationalization

English (`EN`, default), Korean (`KO`), Japanese (`JA`), Chinese (`ZH`), and Spanish (`ES`) switch live in the top bar without reloading scene state.

The top toolbar switches the Display Rendering Transform live between **AgX Filmic** (default, preserving saturated solar/fire chroma without ACES orange-to-yellow skew), **Khronos PBR Neutral**, and **ACES Filmic**. The Physical Camera card adjusts **Exposure (EV)** (`0.60x–1.60x`) and **Bokeh Depth-of-Field Aperture** (`f/0.9–f/8.4`, auto-focusing on the orbit target).

Keyboard shortcuts:
- `1` / `2` / `3`: Switch between Solar Gravity, Fluid & Wave, and 3D Interior
- `Space`: Pause/resume orbital physics or trigger a center wave pulse
- `R`: Reset camera view
- `G`: Toggle Ground-Truth Ambient Occlusion (`GTAOPass`)
- `B`: Toggle FP16 HDR Optical Bloom (`UnrealBloomPass`)
- `F`: Toggle Physical Camera Bokeh Depth-of-Field (`BokehPass`)
- `N`: Toggle Daylight Shafts vs. Night Mood in 3D Interior
- `Z`: Undo last furniture edit in 3D Interior
- `Delete` / `Backspace`: Remove selected planet or furniture item

## Repository Layout

```text
threejs-physics-studio/
├── index.html              # Single-file 3D WebGL 2.0 studio (Three.js 0.170.0 ES modules via CDN)
├── report.html             # Static HTML/CSS/SVG 22-source technical audit (zero JS, WCAG AAA)
├── REFERENCE_AUDIT.md      # Verbatim code-line & Crossref DOI verification manifest
├── assets/
│   ├── preview-banner.png  # 1280x640 Open Graph & README overview image
│   └── demo-58s.mp4        # 58-second 720p H.264/AAC showcase video
├── CHANGELOG.md            # Phase 1-7 engineering log from initial crash fix to WebGL 2.0 hyperrealism
├── CONTRIBUTORS.md         # Role division between Project Lead and AI Pair Engineer
├── LICENSE                 # MIT License
└── .nojekyll               # Disables Jekyll processing on GitHub Pages
```

## Running Locally

No package manager or bundler is required. Serve the directory over HTTP:

```bash
python3 -m http.server 8000
# Open http://localhost:8000/index.html and http://localhost:8000/report.html
```

External runtime modules loaded over HTTPS CDN in `index.html`:
- [Three.js 0.170.0 ES Modules & Post-Processing Addons](https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js) (`EffectComposer`, `RenderPass`, `GTAOPass`, `UnrealBloomPass`, `BokehPass`, `ShaderPass`, `OutputPass`, `SMAAPass` — MIT)
- [Tailwind CSS Play CDN 3.4.17](https://cdn.tailwindcss.com/3.4.17) (MIT)
- [Lucide Icons 0.460.0](https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js) (ISC)

`report.html` uses zero JavaScript and zero external scripts.

## Development Phases Summary

Full root-cause notes and verification gates are recorded in [`CHANGELOG.md`](CHANGELOG.md).

1. **Phase 1 (Sandbox Stabilization)**: Eliminated runtime hangs and memory leaks during 3D Interior mode initialization.
2. **Phase 2 (Architectural Enclosure & Daylight)**: Framed outdoor foliage strictly behind the 3-pane window and added `2048px` directional sunlight with Tyndall floor shafts.
3. **Phase 3 (Volumetric Rumford Hearth)**: Replaced flat 2D flame billboards with a splayed Count Rumford firebox and a 3D volumetric raymarched flame shader.
4. **Phase 4 (Cross-Domain Physics Upgrade)**: Added 4th-order Yoshida + 1PN N-body integration, Gladman Hill-stable orbits, Saturn ring ray-sphere shadows, pure-water spectral absorption caustics, double-slit interference, and Gerstner ocean swell.
5. **Phase 5 (Multilingual UI & Primary Source Audit)**: Set English as default with 5-language live switching (`EN/KO/JA/ZH/ES`) and compiled the static WCAG AAA reference audit (`report.html`).
6. **Phase 6 (Showcase Media)**: Produced the 58-second narrated HD demo video (`assets/demo-58s.mp4`) with burnt-in captions.
7. **Phase 7 (WebGL 2.0 Hyperrealism & 22-Source Optical/PBR Upgrade)**: Migrated to Three.js `0.170.0` FP16 HDR rendering (`HalfFloatType` IBL + `PMREMGenerator`), multi-scatter `MeshPhysicalMaterial` (transmission, Abbe dispersion, iridescence, clearcoat, sheen, anisotropy), `GTAOPass`, `BokehPass`, `AgX` / `Khronos PBR Neutral` tone mapping, `160x160` planar-reflected water with Jacobian whitecap foam and an edge-feathered `560m` ocean horizon, `48`-step IGN-jittered fire, linear-sRGB shader calibration, and 69-assertion WebGL 2.0 E2E verification.

## Contributors

See [`CONTRIBUTORS.md`](CONTRIBUTORS.md) for detailed responsibilities. Project Lead `@hobby-programmer-5000` directed product architecture, visual defect inspection, physical realism critique, localization requirements, and release direction. Gemini (AI Pair Engineer) implemented the WebGL 2.0 / GLSL pipeline, numerical integrators, automated E2E & visual RLAIF verification loops, 22-source literature fact-checking, and documentation packaging.

## License

Released under the [MIT License](LICENSE).
