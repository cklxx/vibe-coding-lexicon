# 03d · Mobile Frontend (iOS / Android / React Native / Flutter)

> Foundation words stop AI from squeezing desktop layouts onto phones. Mastery words unlock Apple-grade spring physics, 120Hz zero-jank pipelines, and hardware thermal resilience.
>
> - **🟢 Foundation Tier**: Safe areas, touch targets, gestures, lifecycle & offline basics
> - **🔥 Mastery Tier**: Velocity projection math, interruptible fluid interfaces, ProMotion LTPO & thermal throttling

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Safe Area (Notch / Dynamic Island / Home Indicator)** | Interactive bounds clearing hardware cutouts and bottom gesture bars | "Respect Safe Area insets everywhere so bottom CTAs never collide with the Home Indicator." |
| **Thumb Zone & Hit Slop (`44pt`/`48dp`)** | Place frequent actions in lower thumb reach; expand small icon hit areas | "Move frequent controls into the bottom thumb zone and add `hitSlop` to meet 44pt targets." |
| **Bottom Sheet & Detents** | Finger-tracking drawer snapping cleanly to half/full heights | "Replace centered desktop modals with a gesture-driven Bottom Sheet with medium/large detents." |
| **Haptic Feedback** | Tiered linear-actuator taps on switches, thresholds, and confirmations | "Trigger subtle haptics on swipe-delete thresholds, toggles, and errors." |
| **Gesture Disambiguation** | Keep horizontal carousels, iOS back-swipe, and vertical scroll from fighting | "Configure gesture disambiguation so horizontal cards never hijack iOS edge back-swipe." |
| **Keyboard Avoidance** | Smoothly lift inputs and support interactive drag-to-dismiss | "Implement keyboard avoidance with interactive drag-to-dismiss on chat screens." |
| **App Lifecycle & State Restoration** | Save battery in background and restore exact scroll/form state if OS kills the app | "Pause polling on background, reconnect sockets on resume, and restore deep scroll state." |
| **Offline-First & Optimistic Sync Queue** | Actions succeed immediately in tunnels and sync idempotently later | "Write offline mutations to a durable local queue with idempotent background sync." |
| **Universal Links / Keychain / Biometric** | Seamless HTTPS deep links + hardware-encrypted token storage | "Wire Universal/App Links and store refresh tokens strictly in Keychain/Keystore." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **Velocity Projection (Deceleration Projection)** | The math behind why iOS gestures feel alive: on release, project final resting position from *release velocity* rather than naive current coordinates | "Snap Bottom Sheets and carousels using the velocity deceleration projection formula, not static midpoint checks." |
| **Interruptible Fluid Gestures** | Catch a mid-flight animation with your finger and seamlessly redirect it preserving momentum (Apple WWDC *Fluid Interfaces* bible) | "Make every sheet and transition an interruptible spring animation with velocity hand-off." |
| **Rubber-Banding Formula (Logarithmic Resistance)** | Non-linear boundary stretch resistance that feels physically elastic instead of hitting a brick wall | "Use the classic asymptotic rubber-banding resistance curve for pull-overscroll physics." |
| **Continuous Corner Curvature & Concentric Radii** | `.continuous` squircles paired with `outerRadius = innerRadius + padding` — the hidden rule behind Apple's visual harmony | "Enforce continuous corner curvature and concentric radii on nested cards and buttons." |
| **ProMotion Adaptive Refresh (10–120Hz LTPO)** | Drop to 10Hz while reading static text to save battery; surge to 120Hz (8.3ms budget) during active finger drag | "Declare Preferred Frame Rate Ranges (80–120Hz) for scroll/springs and drop static views to save power." |
| **Predictive Back Gesture** | Modern Android standard: edge-swiping smoothly scales and previews the previous screen/home before committing | "Support Android Predictive Back Gesture instead of bluntly intercepting the back button." |
| **Zero-Jank Image Downsampling (`ImageIO` Thumbnail)** | Decoding a raw 12MP photo burns 48MB RAM and triggers instant OOM kills; downsample *during decode* to display pixels to cut RAM 95% | "Decode feed thumbnails off the main thread directly to target pixel bounds via `ImageIO` / `inSampleSize`." |
| **Viewport Cell Prefetching & Recycling Pool** | Pre-decode images and pre-measure layouts 2 screens ahead during fast flicks so cells appear with zero white flashes or dropped frames | "Wire a Prefetching DataSource + async height cache for zero-jank fast feed scrolling." |
| **Thermal State Throttling (`ProcessInfo.thermalState`)** | Proactively reduce frame rate and defer background indexing when the device heats up so the OS doesn't throttle you to a slideshow | "Observe OS thermal state and gracefully shed heavy animations and background sync when Serious/Critical." |
| **Passkeys (WebAuthn / FIDO2) & Secure Enclave** | Phishing-proof hardware public-key auth with FaceID — private keys never leave silicon | "Make Passkeys (WebAuthn) first-class login backed by hardware Secure Enclave." |
| **App Clip / Instant App & On-Demand Resources** | Split 200MB cold assets into on-demand downloads so initial install shrinks 70% and QR launches hit core value in 3 seconds | "Move bulky levels and models into On-Demand Resources to keep initial binary lean." |
