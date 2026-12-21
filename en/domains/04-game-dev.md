# 04 · Game Development

> Why does a casual AI prototype feel like a class project while a seasoned builder's vibe-coded game feels like a Steam hit? Almost the entire gap lives in these game-feel, loop, and netcode words.

---

## 1. Game Feel & Juice

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Game Feel / Juice** | Layered visual, audio, micro-shake, particle, and kinetic feedback that makes inputs feel alive | "Combat feels dry — add juice: impact particles, knockback, hit flash, and subtle SFX pitch variation." |
| **Coyote Time** | A ~100ms grace window after walking off a ledge where pressing jump still works | "Add 100ms of coyote time so players stop feeling cheated by edge jumps." |
| **Input Buffering** | Caching jump/dodge pressed a few frames early so it fires the instant the character lands | "Add 120ms input buffering on jump and dash for crisp responsiveness." |
| **Hitstop / Freeze Frame** | A 30–80ms freeze on heavy impact that sells weight and power | "Trigger a 50ms hitstop plus white hit flash on heavy melee impacts." |
| **Startup / Active / Recovery Frames** | The three phases of an attack governing timing, commitment, and counterplay | "Split light/heavy attacks into explicit startup, active, and recovery frames." |
| **I-Frames (Invincibility Frames)** | Brief damage-immunity windows during dodges or post-hit recovery | "Give dodge rolls 10 startup I-frames and 0.5s post-hit invulnerability to prevent stun-lock." |
| **Animation Canceling** | Letting dash or jump interrupt attack recovery frames to raise skill ceiling | "Allow dash animation canceling during the recovery window of melee combos." |
| **Variable Jump Height** | Cutting upward velocity on early button release so tap = short hop, hold = full jump | "Use 1.5x fall gravity and variable jump height on jump-key release." |
| **Screen Shake (Trauma-based)** | Decaying trauma-squared amplitude driving Perlin-noise camera offset | "Implement trauma-based screen shake so big explosions shake organically and settle smoothly." |
| **Knockback & Hitstun** | Impulse displacement and brief action lock on impact | "Differentiate weapons by knockback impulse and hitstun duration." |

---

## 2. Core Loop, Systems & Level Design

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Core Loop & Meta Loop** | Second-to-minute gameplay cycle plus cross-session progression | "Nail a fun 30-second core loop first before touching the meta progression tree." |
| **Telegraphing** | Clear visual/audio wind-up cues before dangerous enemy attacks so losses feel fair | "Add unmistakable visual and audio telegraphing to every high-damage boss move." |
| **Diegetic UI** | Embedding health, ammo, or heat directly into gear/world objects instead of HUD clutter | "Replace the HUD overheat bar with a glowing diegetic UI gauge on the weapon itself." |
| **Flow State & Difficulty Curve** | Pacing peaks and recovery valleys rather than a monotonous linear ramp | "Shape enemy waves on a sawtooth difficulty curve with breathing rooms between spikes." |
| **Risk-Reward Tradeoff** | Letting players take higher danger for disproportionately higher payoff | "Add a close-range parry mechanic with high risk-reward payoff." |
| **Emergent Gameplay** | A few orthogonal systemic rules interacting to create unscripted player solutions | "Make fire, oil, water, and electricity interact systematically for emergent gameplay." |
| **Procedural Generation (PCG / WFC)** | Algorithmically generating constrained maps/dungeons (e.g., Wave Function Collapse, BSP) | "Generate guaranteed-connected roguelike dungeons with BSP or Wave Function Collapse." |
| **Economy Sink & Faucet** | Sources generating currency vs drains removing it so the economy never hyperinflates | "Audit every gold faucet and sink so late-game players always have meaningful spends." |
| **Pity System / Pseudo-Random Distribution** | Smoothing extreme unlucky streaks to make RNG feel fair | "Use Pseudo-Random Distribution (PRD) for crits and add soft/hard pity on drops." |

---

## 3. Physics, Camera, AI, Audio & Netcode

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Fixed Timestep** | Run physics at a fixed `dt` (e.g., 60Hz) and interpolate rendering so 144Hz monitors don't break collision | "Decouple simulation with a fixed timestep accumulator and render interpolation." |
| **Camera Deadzone & Look-Ahead** | Ignore tiny micro-movements and shift camera slightly ahead of player velocity | "Add a deadzone, velocity look-ahead, and critically damped spring follow to the 2D camera." |
| **Spatial Hash / Quadtree / Octree** | Spatial partitioning that replaces $O(N^2)$ brute-force collision checks | "Switch collision checks to a spatial hash grid once entity count exceeds 500." |
| **Hitbox vs Hurtbox** | Generous attack boxes paired with forgiving (slightly smaller) player hurtboxes | "Separate hitboxes from hurtboxes and shrink the player hurtbox by 15% for fair dodges." |
| **NavMesh / Behavior Tree / GOAP** | Industry-standard NPC pathfinding and modular decision architectures | "Refactor the 1,000-line boss `if/else` block into a clean Behavior Tree." |
| **Boids / Flocking & Steering Behaviors** | Separation, alignment, and cohesion so enemy swarms surround naturally without stacking | "Add separation steering to melee enemies so they fan out instead of collapsing onto one pixel." |
| **Client-Side Prediction & Server Reconciliation** | Instant local responsiveness reconciled smoothly against authoritative server snapshots | "Add client-side prediction and server reconciliation for multiplayer movement." |
| **Rollback Netcode** | Keep simulating predicted remote inputs; rewind and resimulate cleanly when late packets arrive | "Use deterministic game state + rollback netcode for crisp 1v1 competitive play." |
| **Entity Interpolation & Lag Compensation** | Smooth remote avatar rendering + server-side historical rewind for hitscan shots | "Render remote players with 100ms entity interpolation and server-side lag compensation." |
| **Object Pooling** | Pre-allocate and recycle bullets, particles, and damage numbers to eliminate GC spikes | "Put bullets, VFX particles, and floating damage text into object pools — zero runtime allocs." |
| **Adaptive Audio & Pitch Randomization** | Seamless exploration-to-combat stems; ±5% random pitch shift kills repetitive "machine-gun" SFX | "Apply ±5% pitch randomization to footsteps and gunfire." |
