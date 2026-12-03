# Contributors & Role Division

## Project Lead (`@hobby-programmer-5000`)
- **Product Vision & Scope**: Defined the unified multi-physics and architectural visualization concept across orbital dynamics, wave optics, and interior lighting.
- **Visual & Physical QA**: Identified the initial 3D Interior execution hang, caught the unclipped exterior backdrop and missing window daylight shafts via screenshot inspection, and critiqued the 2D fireplace planes to require true 3D volumetric depth.
- **Release & Editorial Standards**: Specified English-default 5-language localization (`EN`, `KO`, `JA`, `ZH`, `ES`), enforced strict removal of AI-sounding prose in technical documentation, and directed the `< 60s` showcase format.

## Gemini (AI Pair Engineer)
- **Simulation & Rendering Architecture**: Authored the single-file Three.js WebGL 1.0 studio (`index.html`), including the 4th-order Yoshida symplectic + 1PN N-body solver, 2D shallow-water PDE and Gerstner ocean shaders, and the 26-step 3D volumetric raymarched Rumford fireplace shader.
- **Verification & Bug Resolution**: Built automated validation loops checking long-horizon orbital energy conservation (`0.00002%` drift over `10,800` days), GLSL shader compilation, slider bindings, and multilingual DOM coverage.
- **Literature Audit & Media Packaging**: Cross-checked 19 primary scientific references in the static WCAG AAA reference audit (`report.html`) and generated the 58-second narrated HD demo video (`assets/demo-58s.mp4`).

