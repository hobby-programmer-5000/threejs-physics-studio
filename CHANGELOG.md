# Development History (Phases 1 to 8)

This log documents the chronological engineering iterations from initial crash recovery to the verified WebGL 2.0 hyperrealistic 5-language release.

## Phase 1: 3D Interior Crash Diagnosis & Sandbox Stabilization

Switching into the 3D Interior scene initially triggered main-thread freezes and runtime exceptions during geometry and material setup.

- Audited WebGL resource lifecycle across mode switches (`Solar Gravity`, `Fluid & Wave`, `3D Interior`) so geometries, textures, and render targets dispose cleanly without leaking GPU memory.
- Added deterministic initialization guards and non-blocking procedural texture generation.

Confirmed clean mode cycling across all three scenes with zero uncaught exceptions or frame-loop stalls.

## Phase 2: Architectural Exterior Enclosure & Window Daylight Shafts

Visual inspection flagged two architectural defects in 3D Interior mode: an unclipped curved sky/tree backdrop floating outside the room walls, and missing directional daylight entering from outdoors.

- Removed the detached exterior cylinder and framed outdoor foliage and sky strictly behind the left/back 3-pane window opening.
- Added a directional sun light aligned with the window mullions (`2048x2048` PCF soft shadow map), projecting crisp 3-pane sunlight patches onto the oak floor alongside diagonal volumetric Tyndall light shafts.

Inspected oblique cutaway camera angles to verify zero backdrop bleed above wall cornices and accurate mullion shadow alignment.

## Phase 3: 3D Volumetric Rumford Fireplace Upgrade

The initial fireplace used flat 2D flame planes that lacked parallax and depth when orbiting the camera.

- Rebuilt the masonry chamber around [Count Rumford's](https://en.wikipedia.org/wiki/Rumford_fireplace) shallow, wide-angled coving geometry to reflect radiant heat into the room.
- Implemented a custom `ShaderMaterial` performing 3D volumetric raymarching inside a world-space firebox volume, combining rising multi-octave turbulence, blackbody color temperature (`white-yellow core -> amber -> crimson -> smoke`), and 3D depth occlusion around split-oak logs.
- Added a dedicated Night Mood lighting preset shifting room balance from outdoor window shafts to warm flickering hearth illumination.

Checked oblique parallax orbits (`-45 deg` to `+45 deg`) and GLSL shader compilation logs.

## Phase 4: Cross-Domain Physical Photorealism

Orbital trajectories, water shaders, and surface materials needed literature-backed physical constants and bug fixes for interactive controls.

- In Solar Gravity, upgraded integration to a [4th-order Yoshida symplectic scheme](https://gist.github.com/aktau/9195266) with [1PN Schwarzschild relativistic precession](https://doi.org/10.1093/mnras/sty2101), spaced planetary orbits above the [Gladman mutual Hill stability threshold](https://doi.org/10.1006/icar.1993.1169), added [Claret nonlinear solar limb darkening](https://arxiv.org/abs/2110.15131), and implemented analytic ray-sphere/ray-plane shadows on Saturn's `26.73 deg` rings against a tilted Milky Way skybox.
- In Fluid & Wave, added negative-Laplacian (`-Lap(h)`) solar caustic focusing onto 3D submerged river cobbles attenuated by pure-water spectral absorption, coherent double-slit interference, and [Tessendorf](https://jtessen.people.clemson.edu/reports/papers_files/coursenotes2002.pdf) trochoidal Gerstner swell with Schlick Fresnel sky reflection. Fixed `oceanSubmode` binding so the wave-amplitude slider updates Gerstner swell height live.

Measured `0` planetary collisions and `0.00002%` relative energy drift (`dE/E0`) across `10,800` simulated days.

## Phase 5: Multilingual UI, UX Polish & De-Slopped Reference Audit

The studio needed English default UI with multilingual switching for international sharing, keyboard accessibility, and a rigorously fact-checked reference document free of AI-generated filler prose.

- Added live UI translation across `EN` (default), `KO`, `JA`, `ZH`, and `ES`, keyboard shortcuts, and a Fullscreen toggle.
- Authored `report.html` (pure static HTML/CSS/SVG, zero `<script>`, CSS `:target` 5-language switching) meeting WCAG AAA (`>= 7.0:1`) contrast and stripping all promotional buzzwords and em-dashes.

Passed automated static-HTML, SVG bounding-box, AAA contrast, link-grounding, and lexical anti-slop checks.

## Phase 6: Narrated 58-Second Showcase Video

Preparing an X (Twitter) post required an under-60-second HD demo video readable both with audio on and in muted autoplay feeds.

- Built a deterministic 24 FPS `1280x720` (`H.264 yuv420p` + `AAC 192 kbps`) video showcase (`assets/demo-58s.mp4`, `58.0s`) pairing natural English voiceover, animated cursor interactions, and burnt-in lower-third captions across all three modes and 5 UI languages.

Validated frame/glyph layout on a 9-frame contact sheet and verified stream headers via `ffprobe`.

## Phase 7: WebGL 2.0 Hyperrealism & 22-Source Optical/PBR Upgrade

Four rendering bottlenecks limited true photorealism in the WebGL 1.0 (`Three.js r128`) build: (1) 8-bit `UnsignedByteType` render targets clamped HDR radiance at `1.0` and bypassed post-processing in 3D Interior mode; (2) single-scattering GGX lost up to `62.1%` directional energy on rough surfaces (`r = 1.0`, `mu = 0.7`); (3) water lacked real-time planar geometry reflections, Jacobian wave-breaking foam, and open-ocean horizon continuity, while custom `ShaderMaterial` palettes suffered double-gamma washout under linear-to-sRGB output passes; and (4) `ACESFilmic` skewed saturated fire and solar corona hues toward yellow.

- Migrated `index.html` to `three@0.170.0` ES modules (`WebGL 2.0`, `SRGBColorSpace`) with an FP16 `HalfFloatType` `EffectComposer` (`HyperrealPostPipeline`) running `RenderPass` -> `GTAOPass` (with custom visibility guards excluding volumetric fire/sunbeams, sprites, and transmissive glass) -> `UnrealBloomPass` -> `BokehPass` -> cinema-optics radial dispersion/vignette `ShaderPass` -> `OutputPass` (`AgXToneMapping` default, live switchable to `NeutralToneMapping` and `ACESFilmicToneMapping`) -> `SMAAPass`.
- Synthesized `512x256` FP16 `HalfFloatType` equirectangular light probes (`getStudioEnvMap`: `outdoor` solar peak `32.0`, `interior_day` window softbox peak `22.6`, `interior_night` localized specular hearth/lamp lobes) pre-convolved via `PMREMGenerator`.
- In Solar Gravity, upgraded planetary textures to `1024x512` `16x`-anisotropic PBR maps, `MeshPhysicalMaterial` Earth ocean clearcoat (`0.32`, `ior = 1.333`) with cloud-shadow shell, `1024x1` Cassini/Keeler ring profile, Nishita/Bruneton Rayleigh (`lambda^-4`) + Mie (`g = 0.76`) limb scattering, and a razor-thin precision selection reticle.
- In Fluid & Wave, expanded grid resolution to `160x160` (`25,600` vertices), added a real-time `512x512` `HalfFloatType` planar reflection render target (`renderPlanarReflection`), implemented Tessendorf Jacobian crest-folding foam (`J = J_xx*J_zz - J_xz^2`), added transmissive/iridescent ballistic splash droplets (`transmission: 0.94, ior: 1.333`), calibrated all custom shaders to linear-sRGB (`pow(col, 2.2)`), and added an edge-feathered `560m` Fresnel open-ocean horizon shader.
- In 3D Interior, upgraded architectural materials to multi-scatter `MeshPhysicalMaterial` (boucle `sheen: 0.88`, honey-oak `clearcoat: 0.38`, brushed brass `anisotropy: 0.75`), added refractive Abbe-dispersive lead crystal (`transmission: 0.96, ior: 1.62, dispersion: 0.45`) and a tempered-glass hearth guard, increased Rumford fire raymarching to `48` IGN-jittered steps, and calibrated true inverse-square (`decay = 2.0`) Night Mood chiaroscuro.
- Expanded `report.html` and `REFERENCE_AUDIT.md` with Section 4, SVG Chart 3 (hemispherical Smith-GGX quadrature), Table 4, and verified Crossref DOIs across 22 primary sources in all 5 languages (`EN/KO/JA/ZH/ES`).

Passed `node --check` ES module syntax gate, `verify_html_gates.py` (zero JS, 3/3 SVGs in-bounds, WCAG AAA `7.83:1–17.74:1`), `slop_engine.py` scan (`low` risk, `0` invisible Unicode), `69/69` headless Chrome WebGL 2.0 D3D11 E2E assertions (`0` console/page/WebGL errors), visual screenshot inspection across all modes, and `ref_factcheck` Tier 0 + Tier 1 Crossref DOI audit.

## Phase 8: Real-Time GPU/CPU Optimization & 28-Source Empirical Telemetry

Whole-composer profiling of the Phase 7 WebGL 2.0 build on headless Chromium (ANGLE Direct3D 11 at `2160x1350` physical pixels, `1440x900 @ 1.5x DPR`) exposed three performance bottlenecks: (1) JavaScript evaluated 5 Gerstner waves across `25,600` vertices, recomputed `50,562` triangle normals on CPU, and uploaded `819.2 KB/frame` over PCIe (`31.63 ms` CPU in Ocean Swell, `15.75 ms` in Creek PDE); (2) 3D Interior submitted ~165 unbatched architectural and furniture sub-meshes across the main, refraction, and GTAO passes (`506` Day / `496` Night draw calls) while evaluating `GTAOPass` and `transmissionRenderTarget` at full `2160x1350` resolution; and (3) `createPlanetMaps` synthesized full `1024x512` maps for minor moons/asteroids without trig lookup tables while `1,600` belt asteroids updated via CPU `Math.cos`/`Math.sin` loops (`12.52 s` boot).

- In Fluid & Wave, moved the 5-component trochoidal Gerstner displacement, analytical partial-derivative `B x T` normal ([Finch, GPU Gems Ch. 1](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models)), two-source radial gradient normal, and Jacobian whitecap determinant into the GPU vertex shader, cutting Ocean Swell CPU time from `31.63 ms` to `0.20 ms` (`155.0x` speedup) and whole-frame time from `34.52 ms` (`29.0 FPS`) to `3.62 ms` (`276.2 FPS`, `9.53x` faster) with `0 KB` per-frame vertex uploads.
- Replaced CPU vertex/normal uploads in 2D Wave PDE mode with single-channel FP16 `R16F` (`THREE.RedFormat` + `HalfFloatType`) Vertex Texture Fetch ([Kryachko, GPU Gems 2 Ch. 18](https://developer.nvidia.com/gpugems/gpugems2/part-ii-shading-lighting-and-shadows/chapter-18-using-vertex-texture-displacement)), reducing PCIe upload volume by `93.75%` (`819.2 KB -> 51.2 KB/frame`), paired with analytical ray-plane pointer picking and a `384x384` planar reflection target (`21.55 ms -> 9.95 ms`, `100.5 FPS`).
- In 3D Interior, added `batchGroupStaticMeshes` to pre-merge static same-material wall, mullion, grate, sunbeam, firebrick, and furniture sub-meshes (`506 -> 231` Daylight draw calls, `-54.3%`; `496 -> 229` Night draw calls, `-53.8%`; geometries `228 -> 141`), configured `0.5x` `GTAOPass` with bilateral Poisson upsampling ([Jimenez et al., SIGGRAPH 2016](https://www.activision.com/cdn/research/Practical_Real_Time_Strategies_for_Accurate_Indirect_Occlusion_NEW%20VERSION_COLOR.pdf)) and `renderer.transmissionResolutionScale = 0.5`, routed non-clearcoat/non-sheen plaster surfaces to `MeshStandardMaterial` ([Olano & Baker, I3D 2010](https://doi.org/10.1145/1730804.1730834)) behind 1x morphological antialiasing ([Jimenez et al., CGF 2012](https://doi.org/10.1111/j.1467-8659.2012.03014.x)), and tuned the Rumford fire shader to `36` IGN-jittered steps with `trans < 0.02` early ray termination ([Krüger & Westermann, IEEE VIS 2003](https://doi.org/10.1109/VISUAL.2003.1250384)), lowering Daylight frame time from `14.32 ms` to `10.44 ms` (`95.8 FPS`) and Night Mood from `15.76 ms` to `11.09 ms` (`90.2 FPS`).
- In Solar Gravity, added azimuthal trig lookup tables (`cosPhiLut`/`cosThetaLut`), latitude crater pre-rejection, angular-size-tiered planet maps (retaining `1024x512` on Earth, Jupiter, and Saturn), zero-allocation `Float32Array` `copyWithin` orbital trails, and GPU Keplerian vertex advection (`aOrbit` + `uBeltTime`) for the `1,600`-body asteroid belt, cutting initial boot latency by `31.7%` (`12.52 s -> 8.55 s`) and CPU physics time by `44.9%` (`1.02 ms -> 0.56 ms`).
- Added Section 5, SVG Chart 4, Table 5, and 6 primary optimization references (`28` sources total) across all 5 languages (`EN/KO/JA/ZH/ES`) in `report.html` and updated `REFERENCE_AUDIT.md`, passing `69/69` WebGL 2.0 E2E assertions, `verify_html_gates.py` (4/4 SVGs in-bounds, WCAG AAA), `slop_engine.py`, and `ref_factcheck` Tier 0 + Tier 1 audits.
