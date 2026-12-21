# 05 · Computer Graphics & Real-Time Rendering

> Why does a 3D scene look "plastic," shimmer with aliasing, or tank to 20 FPS? Naming exact GPU pipeline concepts unlocks shader- and architecture-grade fixes immediately.

---

## 1. Pipeline, Shaders & Materials

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **PBR (Physically Based Rendering)** | Energy-conserving material model (Albedo / Metallic / Roughness / Normal) | "Replace legacy Phong shading with metallic-roughness PBR to kill the plastic look." |
| **BRDF** | Bidirectional Reflectance Distribution Function governing surface light reflection (e.g., GGX) | "Tune GGX BRDF roughness remapping for realistic brushed metal highlights." |
| **Shader (Vertex / Fragment / Compute / Mesh)** | Parallel GPU programs for geometry transforms, pixel shading, general compute, and meshlets | "Move the 100k-particle simulation off CPU into a Compute Shader." |
| **Forward+ vs Deferred Shading** | Tiled forward or G-Buffer deferred pipelines to handle hundreds of dynamic lights | "Switch to Forward+ or Deferred Shading once dynamic light count exceeds ~50." |
| **G-Buffer** | Offscreen render targets storing per-pixel normals, albedo, roughness, and depth | "Pack G-Buffer normals with octahedral encoding to slash memory bandwidth." |
| **Draw Call Batching / GPU Instancing** | Draw 10,000 grass blades or asteroids in 1 GPU draw call via an instance buffer | "Render all 10,000 foliage instances with a single GPU Instancing call." |
| **Early-Z / Z-Prepass** | Render depth first to reject occluded pixels before running expensive fragment shaders | "Add a Z-Prepass on dense city/foliage scenes to eliminate heavy pixel overdraw." |
| **Alpha Testing vs Alpha Blending** | Hard cutouts (foliage, fences — no sorting needed) vs translucent glass/smoke (back-to-front sorted) | "Use Alpha-to-Coverage / Alpha Testing for leaves instead of transparent blending." |
| **Normal Mapping / Parallax Occlusion Mapping** | Pixel-level surface bump detail and depth illusion without extra triangles | "Add Normal Maps and Parallax Occlusion Mapping to cobblestone surfaces." |
| **UV Unwrapping & Texel Density** | Mapping 3D surfaces cleanly to 2D textures with uniform pixel density across assets | "Normalize texel density across walls and props so nothing looks randomly blurry." |

---

## 2. Lighting, Shadows & Post-Processing

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Global Illumination (GI) & IBL** | Indirect bounce light + HDRI environment lighting — 80% of photorealism | "Add HDRI IBL plus simple GI probes so shadows aren't pitch-black voids." |
| **Ray Tracing / Path Tracing** | Physically tracing bouncing light rays for accurate reflections, refractions, and soft shadows | "Use a reference path-traced render to calibrate our real-time lighting mood." |
| **BVH (Bounding Volume Hierarchy)** | Tree of bounding boxes accelerating ray-triangle intersections | "Build a SAH-optimized BVH instead of brute-force ray-triangle tests." |
| **Shadow Maps / CSM / PCF / PCSS** | Cascaded shadow maps for large worlds; PCF/PCSS for soft contact-hardening edges | "Use 4-cascade CSM with normal-offset bias to eliminate shadow acne and peter-panning." |
| **Ambient Occlusion (SSAO / GTAO / RTAO)** | Contact darkening in crevices and corners that grounds objects physically | "Enable GTAO so props stop looking like they're floating above the floor." |
| **Screen-Space Reflections (SSR)** | Fast puddle/floor reflections from the current screen buffer with cubemap fallback | "Add SSR on wet asphalt and smoothly fade to cubemap reflection near screen edges." |
| **Tone Mapping (ACES / AgX)** | Compressing HDR luminance cleanly into display SDR without clipped neon highlights | "Compute lighting strictly in linear space and apply ACES or AgX tone mapping before sRGB." |
| **Bloom & Volumetric Fog** | Physically thresholded HDR glow plus atmospheric depth shafts | "Add subtle HDR bloom and exponential height fog for spatial depth." |
| **Color Grading & LUT** | 3D lookup tables unifying cinema-grade color mood at the end of post-processing | "Apply a 3D LUT color grading pass as the final post-process stage." |
| **Subsurface Scattering (SSS)** | Light diffusing softly through skin, jade, wax, or thin leaves | "Add subsurface scattering to character skin and foliage to remove the wax-doll look." |

---

## 3. Geometry, Culling, Math & Anti-Aliasing

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Frustum Culling & Occlusion Culling** | Skip objects outside the camera cone or hidden behind walls before submitting to GPU | "Add frustum culling first, then Hi-Z occlusion culling for dense indoor scenes." |
| **LOD (Level of Detail) & Meshlets** | Swap distant geometry for lower-poly meshes or micro-clusters automatically | "Generate 3 LOD tiers for trees and fade distant ones to billboards." |
| **Mipmapping & Anisotropic Filtering** | Kill distant texture shimmer/moiré while keeping oblique floor textures sharp | "Generate mipmaps for all 3D textures and enable 8x/16x anisotropic filtering." |
| **Anti-Aliasing (MSAA / TAA / FXAA / DLSS / FSR)** | Spatial, temporal, and ML upscaling methods eliminating jagged edges | "Add motion-vector-guided TAA to the deferred renderer." |
| **Signed Distance Field (SDF)** | Analytic distance functions powering crisp infinite-zoom fonts, soft shadows, and smooth booleans | "Render UI text and 2D vector glow with MSDF/SDF so zoom stays razor sharp." |
| **Quaternion & Gimbal Lock** | Singularity-free 3D rotations with smooth SLERP interpolation | "Store 3D camera/bone orientations as quaternions and interpolate with SLERP — never raw Euler angles." |
| **Raymarching & Marching Cubes** | Rendering volumetric clouds/SDFs and converting voxel fields into smooth meshes | "Use Marching Cubes / Dual Contouring to mesh destructible voxel terrain." |
| **Double Buffering & VSync / Frame Pacing** | Eliminating screen tearing and uneven frame delivery intervals (micro-stutter) | "Audit frame-time pacing variance, not just average FPS, to kill micro-stutter." |
