# Development History (Phases 1 to 6)

This log documents the chronological engineering iterations from initial crash recovery to the verified 5-language release.

## Phase 1: 3D Interior Crash Diagnosis & Sandbox Stabilization

- **Problem**: Switching into the 3D Interior scene triggered main-thread freezes and runtime exceptions during geometry and material setup.
- **Changes**:
  - Audited WebGL resource lifecycle across mode switches (`Solar Gravity`, `Fluid & Wave`, `3D Interior`) so geometries, textures, and render targets dispose cleanly without leaking GPU memory.
  - Added deterministic initialization guards and non-blocking procedural texture generation.
- **Verification**: Confirmed clean mode cycling across all three scenes with zero uncaught exceptions or frame-loop stalls.

## Phase 2: Architectural Exterior Enclosure & Window Daylight Shafts

- **Problem**: Visual inspection flagged two architectural defects in 3D Interior mode: an unclipped curved sky/tree backdrop floating outside the room walls, and missing directional daylight entering from outdoors.
- **Changes**:
  - Removed the detached exterior cylinder and framed outdoor foliage and sky strictly behind the left-wall 3-pane window opening.
  - Added a directional sun light aligned with the window mullions (`2048x2048` PCF soft shadow map), projecting crisp 3-pane sunlight patches onto the herringbone oak floor alongside diagonal volumetric Tyndall light shafts.
- **Verification**: Inspected oblique cutaway camera angles to verify zero backdrop bleed above wall cornices and accurate mullion shadow alignment.

## Phase 3: 3D Volumetric Rumford Fireplace Upgrade

- **Problem**: The initial fireplace used flat 2D flame planes that lacked parallax and depth when orbiting the camera.
- **Changes**:
  - Rebuilt the masonry chamber around [Count Rumford's](https://en.wikipedia.org/wiki/Rumford_fireplace) shallow, wide-angled coving geometry to reflect radiant heat into the room.
  - Implemented a custom `ShaderMaterial` performing 26-step 3D volumetric raymarching inside a world-space firebox volume, combining rising multi-octave turbulence, blackbody color temperature (`white-yellow core -> amber -> crimson -> smoke`), and 3D depth occlusion around split-oak logs.
  - Added a dedicated Night Mood lighting preset shifting room balance from outdoor window shafts to warm flickering hearth illumination.
- **Verification**: Checked oblique parallax orbits (`-45 deg` to `+45 deg`) and GLSL WebGL 1.0 shader compilation logs.

## Phase 4: Cross-Domain Physical Photorealism

- **Problem**: Orbital trajectories, water shaders, and surface materials needed literature-backed physical constants and bug fixes for interactive controls.
- **Changes**:
  - **Solar Gravity**: Upgraded integration to a [4th-order Yoshida symplectic scheme](https://gist.github.com/aktau/9195266) with [1PN Schwarzschild relativistic precession](https://arxiv.org/html/1809.02296v1), spaced planetary orbits above the [Gladman mutual Hill stability threshold](https://arxiv.org/html/1309.6861v1), added [Claret nonlinear solar limb darkening](https://arxiv.org/abs/2110.15131), and implemented analytic ray-sphere/ray-plane shadows on Saturn's `26.73 deg` rings against a tilted Milky Way skybox.
  - **Fluid & Wave**: Added negative-Laplacian (`-Lap(h)`) solar caustic focusing onto 3D submerged river cobbles attenuated by [Pope & Fry (1997)](https://opg.optica.org/abstract.cfm?uri=ao-36-33-8710) pure-water absorption, coherent double-slit interference, and [Tessendorf](https://jtessen.people.clemson.edu/reports/papers_files/coursenotes2002.pdf) trochoidal Gerstner swell with [Schlick Fresnel](https://wiki.jmonkeyengine.org/docs/3.8/tutorials/_attachments/Schlick94.pdf) sky reflection. Fixed `oceanSubmode` binding so the wave-amplitude slider updates Gerstner swell height live.
- **Verification**: Measured `0` planetary collisions and `0.00002%` relative energy drift (`dE/E0`) across `10,800` simulated days.

## Phase 5: Multilingual UI, UX Polish & De-Slopped Reference Audit

- **Problem**: The studio needed English default UI with multilingual switching for international sharing, keyboard accessibility, and a rigorously fact-checked reference document free of AI-generated filler prose.
- **Changes**:
  - Added live UI translation across `EN` (default), `KO`, `JA`, `ZH`, and `ES`, keyboard shortcuts (`1-3`, `Space`, `R`, `B`, `N`, `Z`, `Delete`), and a Fullscreen toggle.
  - Authored `report.html` (`83 KB`, pure static HTML/CSS/SVG, zero `<script>`, CSS `:target` 5-language switching) cross-checking every physical constant against 19 primary sources, meeting WCAG AAA (`>= 7.0:1`) contrast, and stripping all promotional buzzwords and em-dashes.
- **Verification**: Passed automated static-HTML, SVG bounding-box, AAA contrast, link-grounding, and lexical anti-slop checks.

## Phase 6: Narrated 58-Second Showcase Video

- **Problem**: Preparing an X (Twitter) post required an under-60-second HD demo video readable both with audio on and in muted autoplay feeds.
- **Changes**:
  - Built a deterministic 24 FPS `1280x720` (`H.264 yuv420p` + `AAC 192 kbps`) video showcase (`assets/demo-58s.mp4`, `58.0s`) pairing natural English voiceover, animated cursor interactions, and burnt-in lower-third captions across all three modes and 5 UI languages.
- **Verification**: Validated frame/glyph layout on a 9-frame contact sheet and verified stream headers via `ffprobe`.
