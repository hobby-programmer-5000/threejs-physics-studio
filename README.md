# threejs-physics-studio

Real-time WebGL 1.0 simulation studio combining orbital mechanics, shallow-water optics, and architectural lighting in a single `index.html` file (373 KB, zero build step), paired with a zero-JavaScript 19-source technical reference audit (`report.html`).

![Studio Preview](assets/preview-banner.png)

## Live Pages (After Enabling GitHub Pages)

- **Interactive 3D Studio**: `https://hobby-programmer-5000.github.io/threejs-physics-studio/`
- **Technical Reference Audit (19 Primary Sources)**: `https://hobby-programmer-5000.github.io/threejs-physics-studio/report.html`
- **58s Narrated Showcase Video**: [`assets/demo-58s.mp4`](assets/demo-58s.mp4)

## Simulation Modules

| Mode | Core Numerical & Optical Formulation | Verified Benchmark |
| :--- | :--- | :--- |
| **1. Solar Gravity** | 4th-order Yoshida symplectic integrator, 1PN Schwarzschild relativistic perihelion correction, Gladman mutual Hill-radius orbital layout, Claret solar limb darkening (`u = 0.58`, `v = 0.22`), and 26.73 deg Saturn ray-sphere ring shadows | `0` collisions and `0.00002%` relative energy drift (`dE/E0`) across `10,800` simulated days |
| **2. Fluid & Wave** | Explicit 2D wave PDE with negative-Laplacian caustic refraction over procedural river cobbles, Pope & Fry (1997) pure-water spectral absorption (`[0.28, 0.045, 0.015] m^-1`), double-slit diffraction, and Tessendorf trochoidal Gerstner ocean swell (`w^2 = g*k`, Schlick Fresnel `R0 = 0.020`) | Real-time interactive ripple injection and live amplitude/depth response at 60 FPS |
| **3. 3D Interior** | Enclosed architectural cutaway framing exterior foliage through a 3-pane window, 2048px PCF soft shadows with volumetric Tyndall floor shafts by day, and a shallow Count Rumford hearth running a 26-step 3D volumetric raymarched fire shader by night | Zero WebGL shader compile errors; ACES Filmic tone mapping across day/night transitions |

## Controls & Internationalization

- **UI Languages**: English (`EN`, default), Korean (`KO`), Japanese (`JA`), Chinese (`ZH`), and Spanish (`ES`) switchable live without reloading scene state.
- **Keyboard Shortcuts**:
  - `1` / `2` / `3`: Switch between Solar Gravity, Fluid & Wave, and 3D Interior
  - `Space`: Pause or resume physics integration
  - `R`: Reset active simulation state
  - `B` / `Delete`: Spawn or remove test bodies in Solar Gravity
  - `N`: Toggle Daylight Shafts vs. Night Mood in 3D Interior
  - `Z`: Reset camera orbit

## Repository Layout

```text
threejs-physics-studio/
├── index.html              # Single-file 3D WebGL 1.0 studio (Three.js r128 via CDN)
├── report.html             # Static HTML/CSS/SVG technical reference audit (zero JS, WCAG AAA)
├── assets/
│   ├── preview-banner.png  # 1280x640 Open Graph & README overview image
│   └── demo-58s.mp4        # 58-second 720p H.264/AAC showcase video
├── CHANGELOG.md            # Phase 1-6 engineering log from initial crash fix to release
├── CONTRIBUTORS.md         # Role division between Project Lead and AI Pair Engineer
├── LICENSE                 # MIT License
└── .nojekyll               # Disables Jekyll processing on GitHub Pages
```

## Running Locally

No package manager or bundler is required. Serve the directory over HTTP (required by browser CORS rules if inspecting media, or open `index.html` directly with an internet connection for CDN scripts):

```bash
python3 -m http.server 8000
# Open http://localhost:8000/index.html and http://localhost:8000/report.html
```

External runtime scripts loaded over HTTPS CDN in `index.html`:
- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) (MIT)
- [Tailwind CSS Play CDN 3.4.17](https://cdn.tailwindcss.com/3.4.17) (MIT)
- [Lucide Icons 0.460.0](https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js) (ISC)

`report.html` uses zero JavaScript and zero external scripts.

## Development Phases Summary

Full root-cause notes and verification gates are recorded in [`CHANGELOG.md`](CHANGELOG.md).

1. **Phase 1 (Sandbox Stabilization)**: Eliminated runtime hangs and memory leaks during 3D Interior mode initialization.
2. **Phase 2 (Architectural Enclosure & Daylight)**: Removed the detached exterior sky cylinder, enclosed the room envelope around a 3-pane garden window, and added 2048px directional sunlight with Tyndall floor shafts.
3. **Phase 3 (Volumetric Rumford Hearth)**: Replaced flat 2D flame billboards with a shallow splayed Count Rumford firebox and a 26-step 3D volumetric raymarched flame shader wrapping split-oak logs.
4. **Phase 4 (Cross-Domain Physics Upgrade)**: Added 4th-order Yoshida + 1PN N-body integration, Gladman Hill-stable orbits, Saturn ring ray-sphere shadows, Pope & Fry water spectral absorption caustics, double-slit interference, and Gerstner ocean swell.
5. **Phase 5 (Multilingual UI & Primary Source Audit)**: Set English as default with 5-language live switching (`EN/KO/JA/ZH/ES`), added keyboard/fullscreen controls, and compiled the 19-source de-slopped static audit (`report.html`).
6. **Phase 6 (Showcase Media)**: Produced the 58-second narrated HD demo video (`assets/demo-58s.mp4`) with burnt-in captions.

## Contributors

See [`CONTRIBUTORS.md`](CONTRIBUTORS.md) for detailed responsibilities:
- **Project Lead (`@hobby-programmer-5000`)**: Product architecture, visual defect inspection, physical realism critique, localization requirements, and release direction.
- **Gemini (AI Pair Engineer)**: WebGL/GLSL implementation, numerical integrators, automated verification loops, 19-source literature fact-checking, and documentation packaging.

## Primary References Audited in `report.html`

- Orbital Mechanics: [NASA NSSDCA Planetary Fact Sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/), [JPL Approximate Positions of the Planets](https://ssd.jpl.nasa.gov/planets/approx_pos.html), [Yoshida 4th-Order Symplectic Coefficients](https://gist.github.com/aktau/9195266), [Walters (2018) 1PN Schwarzschild Precession](https://arxiv.org/html/1809.02296v1), [Giuppone et al. (2013) Hill Stability](https://arxiv.org/html/1309.6861v1), [Morello & Chiavassa (2021) Solar Limb Darkening](https://arxiv.org/abs/2110.15131).
- Hydrodynamics & Optics: [Pope & Fry (1997) Pure-Water Absorption](https://opg.optica.org/abstract.cfm?uri=ao-36-33-8710), [Mason et al. (2016) UV-Visible Water Absorption](https://opg.optica.org/ao/viewmedia.cfm?uri=ao-55-25-7163&seq=0), [Tessendorf (2002) Simulating Ocean Water](https://jtessen.people.clemson.edu/reports/papers_files/coursenotes2002.pdf), [Schlick (1994) BRDF Fresnel Approximation](https://wiki.jmonkeyengine.org/docs/3.8/tutorials/_attachments/Schlick94.pdf).
- Architectural Lighting & Volumetric Rendering: [Count Rumford Fireplace Geometry](https://en.wikipedia.org/wiki/Rumford_fireplace), [Kerbl et al. (2023) 3D Gaussian Splatting](https://arxiv.org/abs/2308.04079), [Luiten et al. (2023) Dynamic 3D Gaussians](https://arxiv.org/abs/2308.09713).

## License

Released under the [MIT License](LICENSE).
