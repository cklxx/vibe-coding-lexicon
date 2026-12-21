# 05 · Computer Graphics & Real-Time Rendering

> Foundation words fix plastic lighting and 20 FPS bottlenecks. Mastery words unlock UE5-era GPU-driven pipelines, Radiance Cascades, ReSTIR, and artifact-free temporal rendering.
>
> - **🟢 Foundation Tier**: Core real-time pipeline, PBR, shadows, culling & textures
> - **🔥 Mastery Tier**: GPU-driven indirect rendering, revolutionary real-time GI, Reverse-Z & frame graphs

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **PBR (Albedo / Metallic / Roughness / Normal)** | Energy-conserving material model killing legacy plastic shading | "Replace Phong lighting with standard metallic-roughness PBR." |
| **BRDF (GGX)** | Microfacet reflection distribution governing specular highlights | "Tune GGX BRDF roughness mapping for realistic brushed-metal highlights." |
| **Vertex / Fragment / Compute Shader** | Parallel GPU programs for geometry, pixel shading, and general compute | "Move the 100k-particle simulation off CPU into a Compute Shader." |
| **Forward+ vs Deferred Shading (G-Buffer)** | Tiled forward or G-Buffer deferred lighting scaling to hundreds of lights | "Switch to Forward+ or Deferred Shading once dynamic lights exceed ~50." |
| **GPU Instancing & Draw Call Batching** | Draw 10,000 grass blades or asteroids in 1 GPU draw call | "Batch all 10,000 foliage instances into a single GPU Instancing call." |
| **Early-Z / Z-Prepass** | Render depth first to reject occluded pixels before costly shading | "Enable Z-Prepass on dense geometry to eliminate fragment overdraw." |
| **Global Illumination (GI) & IBL** | Indirect bounce light + HDRI environment lighting (80% of realism) | "Add HDRI IBL + simple diffuse GI probes so shadows aren't pitch-black." |
| **Shadow Maps / CSM / PCF** | Cascaded shadow maps for large worlds + soft PCF filtering | "Use 4-cascade CSM with normal-offset bias to eliminate shadow acne." |
| **Ambient Occlusion (GTAO / SSAO)** | Contact darkening in corners/crevices grounding objects physically | "Enable GTAO so objects stop looking like they float above the floor." |
| **Tone Mapping (ACES / AgX) & Linear Space** | Compute light in linear space and compress HDR cleanly into SDR | "Do all lighting in linear space and finish with AgX/ACES tone mapping before sRGB." |
| **Frustum / Occlusion Culling & LOD** | Skip offscreen/occluded meshes and drop polygon count at distance | "Add frustum culling + 3 LOD tiers, then occlusion culling indoors." |
| **Mipmapping / Anisotropic / Quaternion** | Kill distant texture shimmer, sharpen oblique floors, prevent gimbal lock | "Generate mipmaps with 16x anisotropic filtering; store 3D rotations as quaternions + SLERP." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **Radiance Cascades** | One of the biggest real-time GI breakthroughs of the decade: exploits the penumbra theorem (high spatial res near, high angular res far) for **noise-free, real-time, infinite-light soft shadows & GI** | "Use Radiance Cascades for 2D/2.5D real-time multi-light soft shadows and global illumination with zero Monte Carlo noise." |
| **ReSTIR (GI / DI)** | Renders **1,000,000+ dynamic area lights at 60fps** via spatiotemporal reservoir resampling across neighbor pixels and prior frames | "Adopt ReSTIR DI in the ray-traced direct lighting pass to converge 1 spp noisy lighting in real time." |
| **Bindless Rendering & GPU-Driven (`MultiDrawIndirect`)** | Stop CPU per-object draw submission: index all meshes/textures in huge bindless tables and let a Compute Shader cull and emit indirect draws itself | "Refactor to Bindless + Compute Frustum/Hi-Z Culling + `MultiDrawIndirect` to kill CPU draw-call overhead." |
| **Visibility Buffer** | Replaces fat 4-texture G-Buffers with a single 64-bit `(InstanceID, TriangleID)` pixel ID — slashes bandwidth and loves micro-triangles | "Switch high-poly deferred pipelines to a Visibility Buffer with compute material classification." |
| **Virtual Geometry / Meshlets (Nanite-style DAG)** | Splits million-poly assets into 64–128 tri meshlets in a seamless hierarchical DAG switching detail continuously by screen-space pixel error (zero LOD popping) | "Use Mesh Shaders with Meshlet cone backface culling and pixel-error DAG LOD." |
| **Reverse-Z Depth Buffer** | Flipping depth `[1..0]` (near=1, far=0) with a floating-point depth buffer boosts distant precision by **orders of magnitude** for zero performance cost | "Switch the 3D perspective projection to infinite Reverse-Z depth immediately to wipe out distant Z-fighting." |
| **Blue Noise Dithering** | Pushes sampling noise into high spatial frequencies the human eye ignores — paired with TAA, 1 sample looks smooth instead of grainy | "Replace white-noise jitter in raymarching, volumetrics, and shadows with spatiotemporal Blue Noise." |
| **Temporal Accumulation & Variance Clipping** | Secret to crisp, ghost-free TAA and denoisers: clamp history colors inside the 3×3 neighborhood mean±sigma box in YCoCg space | "Add motion-vector reprojection + YCoCg variance clipping to kill TAA ghosting." |
| **Render Graph / Frame Graph** | Declare each pass's reads/writes; the engine automatically culls dead passes, aliases transient VRAM, and inserts exact Vulkan/DX12 barriers | "Replace manual barrier soup with a declarative Render Graph managing transient aliasing and sync." |
| **Multiple-Scattering Microfacet Compensation** | Standard single-scatter GGX loses energy and looks weirdly dark on rough metals; Kulla-Conty compensation restores true physical brightness | "Add Kulla-Conty multiple-scattering energy compensation to rough PBR metals." |
| **Dual-Quaternion Skinning** | Fixes linear blend skinning's infamous "candy-wrapper" volume collapse when wrists or torsos twist sharply | "Upgrade skeletal joint twisting from LBS to Dual-Quaternion Skinning to preserve volume." |
| **Spherical Harmonics (SH) Irradiance** | Compresses an entire 360° diffuse HDRI environment into just 9 float coefficients (L2 SH) for blazing-fast light-probe interpolation | "Pre-integrate diffuse IBL probes into L2 Spherical Harmonics coefficients." |
| **Signed Distance Smooth-Min (`smin`) & MSDF** | `smin` blends 3D shapes like liquid mercury; multi-channel SDF keeps text corners razor-sharp at 100x zoom | "Render UI text/icons with MSDF and organic morphing geometry with polynomial `smin` SDFs." |
| **Wavefront Path Tracing** | Beats warp divergence in monolithic megakernel raytracers by compacting active rays into material/stage queues, doubling GPU utilization | "Refactor the recursive GPU path tracer into staged Wavefront Path Tracing queues." |
| **Async Compute Queues** | Overlaps SSAO, particles, and post-process Compute Shaders inside GPU bubbles left by shadow/geometry rasterization for 15–25% free FPS | "Schedule particle updates and GTAO on an Async Compute Queue overlapped with the shadow pass." |
