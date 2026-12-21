# 03d · Mobile Frontend (iOS / Android / React Native / Flutter)

> Mobile engineering is governed by thumbs, battery, flaky networks, and OS lifecycles. These words stop AI from squeezing a desktop layout onto a phone screen.

---

## 1. Touch Ergonomics & Mobile UI Patterns

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Safe Area (Notch / Dynamic Island / Home Indicator)** | Interactive bounds that clear system cutouts and bottom gesture bars | "Respect Safe Area insets everywhere so bottom CTAs never collide with the Home Indicator." |
| **Thumb Zone** | Lower-middle area comfortably reachable during one-handed use | "Move frequent actions into the bottom thumb zone instead of the top-left corner." |
| **Hit Slop / Touch Target (`44pt`/`48dp`)** | Expand tappable area beyond small visual icons to prevent mis-taps | "Add `hitSlop` to small icon buttons so every target meets the 44pt minimum." |
| **Bottom Sheet & Detents** | Draggable bottom panel snapping smoothly to half/full heights | "Replace centered desktop modals with a gesture-driven Bottom Sheet with medium/large detents." |
| **Haptic Feedback** | Subtle linear-actuator taps on switches, thresholds, errors, and confirmations | "Trigger tiered haptic feedback on destructive confirmations and swipe-to-delete thresholds." |
| **Rubber-Banding / Overscroll** | Native damped bounce when scrolling past list boundaries | "Preserve native rubber-banding physics instead of hard-clamping scroll containers." |
| **Gesture Disambiguation** | Resolve conflicts between horizontal carousels, iOS back-swipe, and vertical scroll | "Configure gesture disambiguation so horizontal cards never hijack the iOS edge back-swipe." |
| **Keyboard Avoidance** | Smoothly lift input bars and keep messages visible when the soft keyboard rises | "Implement keyboard avoidance with interactive drag-to-dismiss on the chat screen." |
| **Swipe Actions & Pull-to-Refresh** | Finger-tracking row swipe actions and top pull refresh | "Add fluid swipe-to-archive actions and pull-to-refresh to the inbox list." |
| **Dynamic Type / Font Scaling** | Respect OS accessibility text sizes without clipping or overlapping layouts | "Avoid fixed row heights so layouts gracefully handle large Dynamic Type settings." |

---

## 2. Lifecycle, Performance & Flaky-Network Engineering

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **App Lifecycle (Foreground / Background / Suspended)** | Save drafts, pause timers, and reconnect sockets cleanly across OS transitions | "Pause polling on background transition and reconnect WebSockets smoothly on foreground resume." |
| **Cold Start vs Warm Start** | Fresh process launch to interactive frame vs resuming from memory | "Profile cold start and defer non-critical SDK initialization until after the first frame." |
| **Frame Drop / Jank (60Hz / 120Hz ProMotion)** | Missing the 16.6ms (or 8.3ms) frame budget causes visible stutter | "Eliminate list scroll jank by moving image decoding and JSON parsing off the main thread." |
| **Memory Pressure & OOM Kill** | OS silently kills apps that blow memory budgets (often from unresized image caches) | "Downsample images to display dimensions and evict caches on OS memory pressure warnings." |
| **Offline-First & Optimistic Sync Queue** | Actions succeed immediately in subways/elevators and sync idempotently when online | "Persist offline writes to a durable local queue with idempotent background sync." |
| **Universal Links / App Links** | HTTPS URLs open directly in the native app and fall back to web if uninstalled | "Configure iOS Universal Links and Android App Links instead of brittle custom schemes." |
| **Deep State Restoration** | Return to the exact screen and scroll offset if the OS reclaimed the process | "Implement state restoration on long forms and readers so users never lose progress." |
| **Push Notification & Silent Push** | User-visible alerts vs background wakeups that prefetch fresh content | "Use silent pushes to warm unread messages so tapping a notification opens instantaneously." |
| **Biometric Auth & Keychain / Keystore** | FaceID/TouchID paired with hardware-backed secret storage | "Store refresh tokens in Keychain/Keystore — never in plaintext AsyncStorage." |
| **Battery & Wake Lock Discipline** | Coalesce network calls and limit GPS precision to avoid thermal throttling and drain | "Batch telemetry uploads and drop GPS to low-power mode when high accuracy isn't needed." |
