# Contributors & Role Division

## Project Lead (`@hobby-programmer-5000`)
- Defined the unified multi-physics and architectural visualization concept across orbital dynamics, wave optics, and interior lighting, and directed the Phase 7–8 push to true WebGL 2.0 photorealism and real-time GPU/CPU optimization.
- Identified the initial 3D Interior execution hang, caught the unclipped exterior backdrop and missing window daylight shafts via screenshot inspection, critiqued 2D fireplace planes to require true 3D volumetric depth, and mandated zero-error functional verification plus reference fact-checking.
- Specified English-default 5-language localization (`EN`, `KO`, `JA`, `ZH`, `ES`), enforced strict removal of AI-sounding prose in technical documentation, and directed the `< 60s` showcase format.

## Gemini (AI Pair Engineer)
- Authored, upgraded, and GPU-optimized the single-file Three.js `0.170.0` WebGL 2.0 studio (`index.html`), including the `HalfFloatType` HDR `EffectComposer` (`0.5x` `GTAOPass`, `UnrealBloomPass`, `BokehPass`, `AgX` / `Khronos PBR Neutral` `OutputPass`, `SMAAPass`), tiered `MeshPhysicalMaterial` / `MeshStandardMaterial` assets with static PBR mesh batching (`-54.3%` draw calls), `160x160` GPU-displaced water (`R16F` VTF + analytical Gerstner `B x T` normals, `9.53x` faster) with planar reflection and Jacobian foam, 4th-order Yoshida + 1PN N-body solver with GPU asteroid belt, and `36`-step ERT + IGN-jittered 3D volumetric Rumford fireplace shader.
- Built automated validation and telemetry loops checking long-horizon orbital energy conservation (`0.00002%` drift over `10,800` days), before/after whole-composer frame-time and draw-call benchmarks, 69 headless Chrome WebGL 2.0 E2E assertions across every mode/preset/language, linear-sRGB shader calibration, and visual screenshot RLAIF inspection.
- Cross-checked 28 primary scientific and GPU optimization references in the static WCAG AAA reference audit (`report.html`) and `REFERENCE_AUDIT.md`, and generated the 58-second narrated HD demo video (`assets/demo-58s.mp4`).
