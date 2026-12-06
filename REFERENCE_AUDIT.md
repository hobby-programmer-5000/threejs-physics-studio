# Code-Line & Primary Literature Fact-Check Audit (`REFERENCE_AUDIT.md`)

This manifest maps the mathematical integrators, optical shaders, WebGL 2.0 physically based rendering subsystems, and Phase 8 real-time GPU/CPU optimizations in `index.html` and `report.html` to exact local source line ranges and DOI-verified peer-reviewed literature audited via `ref_factcheck` (Tier 0 local line/quote alignment + Tier 1 Crossref metadata verification).

## 1. WebGL 2.0 FP16 HDR Pipeline, IBL, Half-Res Screen-Space Passes, and Multi-Scatter PBR

### Three.js `0.170.0` ES Module Post-Processing Graph & Subpixel Morphological Antialiasing
Post-tonemap subpixel morphological edge antialiasing at 1x cost (Jimenez et al., 2012), half-resolution Ground-Truth Ambient Occlusion (`aoScale = 0.5`) paired with `transmissionResolutionScale = 0.5`, and live Display Rendering Transform selection (`AgXToneMapping`, `NeutralToneMapping`, `ACESFilmicToneMapping`):
> import { GTAOPass } from 'three/addons/postprocessing/GTAOPass.js';
> import { SMAAPass } from 'three/addons/postprocessing/SMAAPass.js';

Verified ES module post-processing imports in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L520-L525).

> renderer.transmissionResolutionScale = 0.5; ... this.aoScale = 0.5;

Verified half-resolution transmission and GTAO scale factors in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L1379-L1395).

> if (mode === 'neutral') this.r.toneMapping = THREE.NeutralToneMapping;

Verified live tone-mapping switcher in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L1513-L1519).

> const aoW = Math.max(2, Math.floor(pw * this.aoScale)); ... this.gtaoPass.setSize(aoW, aoH);

Verified half-resolution `GTAOPass` render-target sizing in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L1569-L1582).

### 16-Bit Half-Float Equirectangular HDRI Synthesis & Split-Sum GGX Prefiltering
High-dynamic-range image-based lighting (Debevec, 1998) and split-sum prefiltered environment mipmaps (McAuley et al., 2013) prevent `1.0` SDR radiance clipping on solar disks and interior window portals, accelerated at startup via precomputed azimuthal lookup tables (`cosPhiLut`, `sinPhiLut`):
> function getStudioEnvMap(variant = 'interior_day') { ... const W = 512, H = 256; const data = new Uint16Array(W * H * 4); const toHF = THREE.DataUtils.toHalfFloat;

Verified implementation in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L1603-L1629).

### Multi-Scatter Smith-GGX Energy Conservation, Tiered PBR Shaders, & Static Mesh Batching
Migrating clearcoated, sheen, and anisotropic surfaces to `MeshPhysicalMaterial` recovers the `62.1%` rough-surface single-scatter energy loss at `r = 1.0, mu = 0.7` via multi-scattering microfacet compensation (Heitz et al., 2016), while routing matte plaster walls and trim to `MeshStandardMaterial` consistent with specular roughness shading budgets (Olano & Baker, 2010), enabling rough microfacet refraction through crystal decanters and hearth glass (Walter et al., 2007) and thin-film iridescence on water droplets and crystal facets (Belcour & Barla, 2017), and merging static same-material PBR meshes (`506 -> 231` draw calls):
> function batchGroupStaticMeshes(rootGroup, protectedGeos = null) {

Verified static PBR mesh batcher in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L1805-L1880).

> const needsPhysical = (opts.clearcoat > 0) || (opts.sheen > 0) || (opts.anisotropy > 0); ... transmission: 0.96, ior: 1.62

Verified tiered material factory and dispersive crystal in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L5618-L5697).

> <td><code>E_ss(0.7, 1.0) = 0.3789</code>; <code>E_ms = 1.0000</code></td>

Verified multi-scatter microfacet constants Table 4 in [report.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/report.html#L665-L700).

## 2. Orbital Mechanics, GPU Asteroid Advection, and Atmospheric Scattering

### Symplectic Integration, Relativistic Precession, Mutual Hill Stability, & GPU Kirkwood Belt
`SolarSystemSim` integrates N-body trajectories with 4th-order symplectic composition coefficients (Yoshida, 1990) augmented by 1PN Schwarzschild perihelion precession (Walters, 2018), spaces adjacent planetary semi-major axes above the mutual Hill-stability criterion (Fang & Margot, 2012; Gladman, 1993), carves Kirkwood resonance gaps in a `1,600`-asteroid belt advected directly on the GPU via `aOrbit` and `uBeltTime` (Minton & Malhotra, 2009), and evaluates Claret nonlinear solar limb darkening (Morello & Chiavassa, 2021):
> float ang = aOrbit.y + aOrbit.z * uBeltTime; vec3 orbPos = vec3(cos(ang) * aOrbit.x, position.y, sin(ang) * aOrbit.x);

Verified GPU asteroid belt shader in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L3552-L3575).

### Wavelength-Dependent Rayleigh & Mie Atmospheric Scattering
Planetary limb shells and outdoor sky domes evaluate $\lambda^{-4}$ Rayleigh optical depth and Cornette-Shanks Mie forward scattering alongside analytic daylight sky distributions (Bruneton & Neyret, 2008; Hošek & Wilkie, 2012; Nishita et al., 1993; Preetham et al., 1999).

## 3. GPU Water Displacement, Shallow-Water Optics, and Volumetric ERT Raymarching

### Pure-Water Spectral Absorption, Schlick Fresnel, R16F VTF, & GPU Gerstner Jacobian Foam
`FluidWaveSim` couples a `160x160` wave grid and `384x384` `HalfFloatType` planar reflection target with pure-water visible/UV spectral absorption coefficients (Mason et al., 2016; Pope & Fry, 1997; Sogandares & Fry, 1997), grazing-angle dielectric reflectance (`R0 = 0.0204`) via the rational Fresnel approximation (Schlick, 1994), single-channel `R16F` [Vertex Texture Fetch](https://developer.nvidia.com/gpugems/gpugems2/part-ii-shading-lighting-and-shadows/chapter-18-using-vertex-texture-displacement) (`51.2 KB/frame`, `-93.75%` PCIe upload), and GPU vertex-shader [trochoidal Gerstner displacement](https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models) with analytical cross-product normals `localN = normalize(cross(B, T))` and Jacobian whitecap foam (`34.52 ms -> 3.62 ms`):
> this.heightData = new Uint16Array(this.N * this.N); ... this.heightTex = new THREE.DataTexture(this.heightData, this.N, this.N, THREE.RedFormat, THREE.HalfFloatType);

Verified `R16F` heightfield and `384x384` planar reflection setup in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L4000-L4071).
> vec3 T = vec3(jxx, dhx, jxz); vec3 B = vec3(jxz, dhz, jzz); localN = normalize(cross(B, T)); float jacDet = jxx * jzz - jxz * jxz;

Verified GPU VTF and analytical Gerstner normal/Jacobian vertex shader in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L4254-L4319).

> <td>GPU Gerstner + analytical <code>B × T</code> normals (<code>9.53x</code> total, <code>155.0x</code> CPU)

Verified empirical optimization telemetry Table 5 in [report.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/report.html#L790-L820).

### 36-Step ERT + IGN Volumetric Rumford Hearth vs. Radiance Field Baselines
`InteriorEditorSim` raymarches buoyant 3D flames inside a splayed Rumford firebox using 36 Interleaved Gradient Noise jittered steps bounded by early ray termination (`trans < 0.02`) for GPU volume rendering acceleration (Krüger & Westermann, 2003), benchmarked in `report.html` against static and dynamic 3D Gaussian Splatting memory footprints (Kerbl et al., 2023; Luiten et al., 2023):
> const int STEPS = 36; ... if (trans < 0.02) break;

Verified volumetric raymarch loop and ERT cutoff in [index.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/index.html#L6243-L6275).

> <li>Krüger, J., &amp; Westermann, R. (2003). ... Acceleration techniques for GPU-based volume rendering

Verified numbered bibliography in [report.html](file:///C:/Users/ckstn/.gemini/antigravity/scratch/Research/threejs-physics-studio/report.html#L828-L853).

## References

- Belcour, L., & Barla, P. (2017). A practical extension to microfacet theory for the modeling of varying iridescence. *ACM Transactions on Graphics*, *36*(4), 1-14. https://doi.org/10.1145/3072959.3073620
- Bruneton, E., & Neyret, F. (2008). Precomputed atmospheric scattering. *Computer Graphics Forum*, *27*(4), 1079-1086. https://doi.org/10.1111/j.1467-8659.2008.01245.x
- Debevec, P. (1998). Rendering synthetic objects into real scenes: Bridging traditional and image-based graphics with global illumination and high dynamic range photography. *Proceedings of the 25th Annual Conference on Computer Graphics and Interactive Techniques*, 189-198. https://doi.org/10.1145/280814.280864
- Fang, J., & Margot, J.-L. (2012). Architecture of planetary systems based on Kepler data: Number of planets and coplanarity. *The Astrophysical Journal*, *751*(1), 23. https://doi.org/10.1088/0004-637X/751/1/23
- Gladman, B. (1993). Dynamics of systems of two close planets. *Icarus*, *106*(1), 247-277. https://doi.org/10.1006/icar.1993.1169
- Heitz, E., Hanika, J., d'Eon, E., & Dachsbacher, C. (2016). Multiple-scattering microfacet BSDFs with the Smith model. *ACM Transactions on Graphics*, *35*(4), 1-14. https://doi.org/10.1145/2897824.2925943
- Hošek, L., & Wilkie, A. (2012). An analytic model for full spectral sky-dome radiance. *ACM Transactions on Graphics*, *31*(4), 1-9. https://doi.org/10.1145/2185520.2185591
- Jimenez, J., Echevarria, J. I., Sousa, T., & Gutierrez, D. (2012). SMAA: Enhanced subpixel morphological antialiasing. *Computer Graphics Forum*, *31*(2pt1), 355-364. https://doi.org/10.1111/j.1467-8659.2012.03014.x
- Kerbl, B., Kopanas, G., Leimkuehler, T., & Drettakis, G. (2023). 3D Gaussian splatting for real-time radiance field rendering. *ACM Transactions on Graphics*, *42*(4), 1-14. https://doi.org/10.1145/3592433
- Krüger, J., & Westermann, R. (2003). Acceleration techniques for GPU-based volume rendering. *IEEE Visualization, 2003. VIS 2003.*, 287-292. https://doi.org/10.1109/VISUAL.2003.1250384
- Luiten, J., Kopanas, G., Leibe, B., & Ramanan, D. (2023). Dynamic 3D Gaussians: Tracking by persistent dynamic view synthesis. *arXiv*. https://doi.org/10.48550/arXiv.2308.09713
- Mason, J. D., Cone, M. T., & Fry, E. S. (2016). Ultraviolet (250-550 nm) absorption spectrum of pure water. *Applied Optics*, *55*(25), 7163-7172. https://doi.org/10.1364/AO.55.007163
- McAuley, S., Hill, S., Martinez, A., & Karis, B. (2013). Physically based shading in theory and practice. *ACM SIGGRAPH 2013 Courses*, 1-8. https://doi.org/10.1145/2504435.2504457
- Minton, D. A., & Malhotra, R. (2009). A record of planet migration in the main asteroid belt. *Nature*, *457*(7233), 1109-1111. https://doi.org/10.1038/nature07778
- Morello, G., & Chiavassa, A. (2021). A shortcut to calculate SPAM limb-darkening coefficients. *arXiv*. https://doi.org/10.48550/arXiv.2110.15131
- Nishita, T., Sirai, T., Tadamura, K., & Nakamae, E. (1993). Display of the earth taking into account atmospheric scattering. *Proceedings of the 20th Annual Conference on Computer Graphics and Interactive Techniques*, 175-182. https://doi.org/10.1145/166117.166140
- Olano, M., & Baker, D. (2010). LEAN mapping. *Proceedings of the 2010 ACM SIGGRAPH Symposium on Interactive 3D Graphics and Games*, 181-188. https://doi.org/10.1145/1730804.1730834
- Pope, R. M., & Fry, E. S. (1997). Absorption spectrum (380-700 nm) of pure water. II. Integrating cavity measurements. *Applied Optics*, *36*(33), 8710-8723. https://doi.org/10.1364/AO.36.008710
- Preetham, A. J., Shirley, P., & Smits, B. (1999). A practical analytic model for daylight. *Proceedings of the 26th Annual Conference on Computer Graphics and Interactive Techniques*, 91-100. https://doi.org/10.1145/311535.311545
- Schlick, C. (1994). An inexpensive BRDF model for physically-based rendering. *Computer Graphics Forum*, *13*(3), 233-246. https://doi.org/10.1111/1467-8659.1330233
- Sogandares, F. M., & Fry, E. S. (1997). Absorption spectrum (340-640 nm) of pure water. I. Photothermal measurements. *Applied Optics*, *36*(33), 8699-8709. https://doi.org/10.1364/AO.36.008699
- Walter, B., Marschner, S. R., Li, H., & Torrance, K. E. (2007). Microfacet models for refraction through rough surfaces. *Eurographics Symposium on Rendering*, 195-206. https://doi.org/10.2312/EGWR/EGSR07/195-206
- Walters, S. J. (2018). A simple exact series representation for relativistic perihelion advance. *Monthly Notices of the Royal Astronomical Society*, *480*(3), 3747-3748. https://doi.org/10.1093/mnras/sty2101
- Yoshida, H. (1990). Construction of higher order symplectic integrators. *Physics Letters A*, *150*(5-7), 262-268. https://doi.org/10.1016/0375-9601(90)90092-3
