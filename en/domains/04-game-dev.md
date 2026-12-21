# 04 · Game Development

> The exact domain that sparked the entire X "Learn more words" wave!  
> Foundation words get a playable prototype running; Mastery words turn an AI toy into a Steam-worthy hit (packed with 🥔 `@poteto` & 🎙️ `@xQc` livestream canon).
>
> - **🟢 Foundation Tier**: Game feel, core loops, physics & basic AI
> - **🔥 Mastery Tier**: 4-quadrant UI, ECS data-oriented design, rollback netcode, sightlines & AI Directors

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Game Feel / Juice** | Layered particles, knockback, hit flash, micro-shake & SFX making inputs feel kinetic | "Combat feels dry — add juice: hit flash, knockback, particles, and SFX pitch jitter." |
| **Coyote Time** 🥔 `@poteto` | ~100ms grace window after running off a ledge where pressing jump still registers | "Add 100ms of coyote time so edge jumps feel generous instead of frustrating." |
| **Input Buffering** | Caching jump/dodge pressed slightly early so it fires the instant the character lands | "Add 120ms input buffering on jump and dash for crisp combo chaining." |
| **Hitstop / Freeze Frame** 🥔 `@poteto` | Brief 30–80ms freeze on heavy impact that sells weight and crunch | "Trigger a 50ms hitstop + white hit flash on heavy melee impacts." |
| **Startup / Active / Recovery Frames** 🥔 `@poteto` | The three phases of an attack governing timing, commitment, and counterplay | "Break attacks into explicit startup, active, and recovery frame windows." |
| **I-Frames & Animation Canceling** | Brief dodge invincibility + interrupting recovery frames with dash/jump | "Add 10 startup I-frames to rolls and allow dash canceling out of attack recovery." |
| **Variable Jump Height & Asymmetric Gravity** | Cut upward velocity on early key release + 1.5x fall gravity to kill floaty moon jumps | "Implement variable jump height with 1.5x downward gravity." |
| **Core Loop & Find the Fun** 🥔 `@poteto` / 🎙️ `@xQc` | Validate a genuinely addictive 30-second playable loop *before* building art or meta-trees | "Pause art and progression — iterate the 30-second core loop until we Find the Fun." |
| **Telegraphing** | Clear visual/audio wind-up before heavy boss attacks so every hit feels fair | "Add unmistakable visual and audio telegraphing to every high-damage enemy move." |
| **Fixed Timestep & Object Pooling** | Fixed 60Hz physics with render interpolation + recycled bullet/particle pools (zero GC) | "Run physics on a fixed timestep accumulator and pool all bullets and VFX particles." |
| **Hitbox vs Hurtbox** | Generous attack boxes paired with slightly smaller player hurtboxes | "Separate hitboxes from hurtboxes and shrink the player hurtbox 15% for fair dodges." |
| **NavMesh / Behavior Tree / Spatial Hash** | Pathfinding, modular NPC brains, and $O(N)$ spatial collision partitioning | "Move boss AI into a Behavior Tree and replace $O(N^2)$ collision checks with a spatial hash." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **Diegetic UI (4-Quadrant UI Taxonomy)** 🥔 `@poteto` | `@poteto`'s signature example to `@xQc`! Embed ammo, health, and heat directly into weapons/gear (Diegetic) instead of cluttering the screen with Non-Diegetic HUD bars | "Replace the HUD overheat bar with a glowing Diegetic UI gauge on the weapon model itself." |
| **ECS (Entity Component System) & Archetype Storage** | Abandon deep OOP inheritance trees; pack identical component arrays contiguously in RAM to run 100,000 units/bullets at 120fps | "Architect bullet/enemy simulation with data-oriented Archetype ECS for cache-friendly 120fps scale." |
| **Continuous Collision Detection (CCD / Swept AABB)** | Stops fast bullets or high-speed dashes from silently teleporting right through thin walls (tunneling) | "Enable Swept AABB / CCD on fast projectiles and dash moves to eliminate wall tunneling." |
| **Inverse Kinematics (IK) & Foot Locking** | Plants character feet realistically on stairs and slopes instead of floating/sliding like plastic dolls | "Add Two-Bone leg IK with ground raycast foot locking so characters grip slopes cleanly." |
| **Motion Matching & Root Motion** | Modern AAA technique (*The Last of Us*, *For Honor*) replacing bloated animation state machines by querying the best-matching pose frame in real time | "Use root motion or lightweight Motion Matching to kill foot-sliding on starts and sharp turns." |
| **Procedural Animation (Spring-Damper Rig)** | Zero hand-keyed frames — a few lines of second-order spring physics bring capes, spider legs, and weapon recoil to life | "Drive weapon recoil, camera bob, and quadruped legs with second-order spring-damper procedural animation." |
| **Rollback Netcode (GGPO) & Determinism** | Zero local input lag even across 150ms ocean pings: simulate predicted remote inputs, rewind and resimulate cleanly when late packets arrive | "Use deterministic fixed-point state + GGPO-style rollback netcode for crisp competitive play." |
| **Client-Side Prediction, Reconciliation & Lag Comp** | The FPS/action multiplayer trinity: instant local feel, authoritative server correction, and historical hitbox rewind on shots | "Implement client-side prediction, server reconciliation, and historical-snapshot lag compensation." |
| **GOAP / Utility AI / Influence Maps** | Enemies stop acting brain-dead: flank around fire zones via influence heatmaps and score dynamic priorities via utility curves | "Give squad AI an influence map to avoid kill zones and flank, driven by Utility AI curves." |
| **Grayboxing / Whiteboxing** | Validate jump arcs, sightlines, cover height, and combat pacing with plain untextured blocks before touching 3D art | "Graybox the entire level layout and validate sightlines/pacing before importing final assets." |
| **Sightlines, Leading Lines & Weenie** | Disney & *Elden Ring*'s invisible tutorial: a glowing distant landmark ("Weenie") and architectural lines pull players naturally with zero ugly quest arrows | "Design level composition with clear sightlines and a distant landmark Weenie — delete floating 3D waypoint arrows." |
| **AI Director & Dynamic Pacing Beats** | *Left 4 Dead*'s legendary tension engine: monitors player stress/health to alternate intense crescendos with eerie quiet recovery beats | "Add a lightweight AI Director cycling pacing beats (Build-Up → Peak → Relax) based on player stress." |
| **Hit Confirmation, Whiff Punish & Frame Advantage** | The deep mind-game of great combat: explicit on-hit / on-block frame advantage creates real risk-reward spacing | "Tune explicit on-hit and on-block frame advantage so whiff punishing and spacing matter." |
| **Audio Ducking / Sidechain & Acoustic Occlusion** | Explosions/dialogue momentarily dip music (ducking); footsteps behind walls get low-pass filtered (occlusion) — instant immersion boost | "Sidechain-duck BGM during explosions/VO and apply low-pass acoustic occlusion to sounds behind walls." |
| **Barks (Contextual NPC Lines)** | Short cooldown-gated callouts ("Reloading!", "Flanking left!") that make worlds feel alive while doubling as non-UI tactical telemetry | "Add cooldown-deduped contextual barks so allies and enemies telegraph battlefield state organically." |
| **Trauma-Based Camera Shake & Look-Ahead Deadzone** | `shake = trauma² × PerlinNoise` paired with velocity look-ahead delivers visceral weight without motion sickness | "Use trauma-squared Perlin camera shake with velocity look-ahead and a gentle deadzone." |
