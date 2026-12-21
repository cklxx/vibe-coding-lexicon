# 03d · 移动端前端 (Mobile Frontend: iOS / Android / React Native / Flutter)

> 基础词让你告别「网页硬塞手机屏」；高阶词直接解锁 Apple 原生级物理阻尼、120Hz 零掉帧与弱网/温控极限工程。
>
> - **🟢 基础组**：移动端触控、安全区、生命周期与离线基础
> - **🔥 高阶提升组**：速度投影物理、连续曲率圆角、预热流水线与温控降级

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Safe Area (Notch / Dynamic Island / Home Indicator)** | 安全区 | 避开刘海、灵动岛和底部手势条的交互安全边界 | 「全屏页面严格适配 Safe Area Insets，底部按钮绝不被 Home Indicator 挡住」 |
| **Thumb Zone & Hit Slop (`44pt`/`48dp`)** | 拇指热区与点击热区扩展 | 高频动作放屏幕中下区；小图标扩展不可见热区防误触 | 「高频操作下沉到 Thumb Zone，小图标按钮加 `hitSlop` 满足 44pt 最小触控」 |
| **Bottom Sheet & Detents** | 底部抽屉与停靠档位 | 跟手拖拽、自动吸附半屏/全屏高度的移动原生弹窗 | 「把移动端居中弹窗改成支持半屏/全屏 Detents 的可拖拽 Bottom Sheet」 |
| **Haptic Feedback** | 触觉震动反馈 | 开关切换、阈值到达、错误提示触发分级线性马达震动 | 「在滑动删除阈值、成功确认和错误提示处加分级 Haptic Feedback」 |
| **Gesture Disambiguation** | 手势冲突消解 | 横向卡片、iOS 边缘返回和纵向滚动互不抢手势 | 「明确 Gesture Disambiguation 优先级，避免横向轮播拦截系统边缘右滑返回」 |
| **Keyboard Avoidance** | 键盘避让 | 软键盘弹起自动顶起输入框并支持跟手下滑收起 | 「聊天页做好 Keyboard Avoidance + interactive drag-to-dismiss」 |
| **App Lifecycle & State Restoration** | 生命周期与深度状态恢复 | 切后台暂停轮询省电，进程被回收重启仍回到刚才页面与滚动位 | 「退后台停定时、回前台重连 Socket，长表单和阅读页做 State Restoration」 |
| **Offline-First & Optimistic Sync Queue** | 离线优先与同步队列 | 地铁断网照常操作，写本地队列待联网后幂等同步 | 「按 Offline-First 设计，断网提交落本地持久队列并支持冲突提示」 |
| **Universal Links / Keychain / Biometric** | 通用链接与安全密钥库 | HTTPS 无缝直达 App 内页；敏感 Token 进硬件加密存储 | 「配 Universal Links/App Links，Refresh Token 严禁明文存，必须进 Keychain/Keystore」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Velocity Projection (Deceleration Projection)** | 惯性速度投影 | iOS 手势感觉"有灵魂"的数学核心：松手瞬间按当前手指速度预测自然滑停终点，直接吸附到那个档位而不是傻傻按当前位置判断 | 「Bottom Sheet 和卡片轮播别只看松手坐标，用 Velocity Projection 公式按甩动速度决定吸附目标 Detent」 |
| **Interruptible Fluid Gestures** | 可随时打断的流体手势 | 动画滑到一半手指一把按住还能无缝接管并继承速度（Apple WWDC *Fluid Interfaces* 圣经），绝不卡死等动画播完 | 「所有转场和抽屉动画必须做成 Interruptible Fluid Gestures（Spring + Velocity Hand-off）」 |
| **Rubber-Banding Formula (Logarithmic Resistance)** | 橡皮筋阻尼公式 | 越拉阻力越大的非线性函数，让边界触碰有物理弹性而不是撞砖墙 | 「下拉和越界拖拽用经典 iOS 非线性 Rubber-Banding 阻尼函数，手感瞬间变原生」 |
| **Continuous Corner Curvature (Squircle)** | 连续曲率圆角 | SwiftUI `.continuous` 风格圆角，与手机物理屏幕 R 角同心嵌套（Concentric Radii） | 「卡片与内嵌按钮遵守 Concentric Radii（外圆角 = 内圆角 + 间距）+ Continuous Curvature」 |
| **ProMotion Adaptive Refresh (10–120Hz LTPO)** | 自适应可变高刷 | 静止阅读自动降到 10Hz 省电，手指滑动瞬间拉满 120Hz（8.3ms 帧预算），动效必须声明帧率范围 | 「为滚动和弹簧动效配置 Preferred Frame Rate Range（80–120Hz），静态页降帧省电」 |
| **Predictive Back Gesture** | 预测性返回手势 | Android 现代标准：边缘侧滑过程中实时缩放预览上一页/桌面，松手前随时可反悔滑回 | 「适配 Android Predictive Back Gesture，别粗暴拦截硬件返回键导致手势失效」 |
| **Zero-Jank Image Downsampling (`ImageIO` Thumbnail)** | 零卡顿按显示尺寸解码降采样 | 一张 12MP 照片直接解码吃掉 48MB 内存直接 OOM 闪退；解码阶段直接按控件像素尺寸降采样，内存立省 95% | 「列表缩略图严禁先全尺寸解码再缩放，改用后台线程 `ImageIO` / Bitmap `inSampleSize` 降采样」 |
| **Viewport Cell Prefetching & Recycling Pool** | 视口单元格预取与复用池 | 在用户滑到第 20 行前提前 2 屏在后台解码图片和计算高度，滑到瞬间零白块零掉帧 | 「给长图文 Feed 加上 Prefetching DataSource + 异步布局预计算，做到高速狂滑零掉帧」 |
| **Thermal State Throttling (`ProcessInfo.thermalState`)** | 硬件温控主动降级 | 手机发烫到 Serious/Critical 时主动降帧率、暂停后台索引与高耗特效，避免系统一刀切强杀或降频卡成 PPT | 「监听系统 Thermal State，过热时自动降低动画帧率并延后非紧急后台任务」 |
| **Passkeys (WebAuthn / FIDO2) & Secure Enclave** | 无密码通行密钥与安全飞地 | 彻底告别短信验证码和密码泄漏：FaceID 一扫完成抗钓鱼的硬件非对称加密登录 | 「登录体系优先接入原生 Passkeys（WebAuthn），私钥永不离开硬件 Secure Enclave」 |
| **App Clip / Instant App & On-Demand Resources** | 轻应用切片与按需资源加载 | 把 200MB 大包的冷门关卡/AR 模型拆成按需下载，让首包体积瘦身 70%、扫码 3 秒直达核心体验 | 「把大体积模型和低频素材拆进 On-Demand Resources，压小初始安装包体积」 |
