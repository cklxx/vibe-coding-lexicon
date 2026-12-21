# 03d · 移动端前端 (Mobile Frontend: iOS / Android / React Native / Flutter)

> 移动端的核心是「手指、电量、弱网、碎片时间」。下面这些词能让 AI 立刻避开 90% 的"桌面网页硬塞手机屏"通病。

---

## 一、触控手感与移动端专属 UI (Touch UX & Mobile Patterns)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Safe Area (Notch / Dynamic Island / Home Indicator)** | 安全区 | 避开刘海、灵动岛、底部手势条的可交互区域 | 「全屏页面严格适配 Safe Area Insets，底部按钮别被 Home Indicator 挡住」 |
| **Thumb Zone** | 拇指热区 | 单手握持时大拇指最轻松触达的屏幕中下区域 | 「把高频操作移到屏幕底部的 Thumb Zone，不要放在左上角」 |
| **Hit Slop / Touch Target (`44pt`/`48dp`)** | 点击热区扩展 | 视觉图标可以小，但实际可点区域必须 >= 44×44pt 防止误触 | 「给小关闭按钮加上 `hitSlop`，保证符合最小 44pt 触控规范」 |
| **Bottom Sheet & Detents** | 底部抽屉与停靠档位 | 从底部滑出的半屏/全屏面板，支持跟手拖动与吸附高度 | 「把移动端居中弹窗改成支持半屏/全屏 Detents 的可拖拽 Bottom Sheet」 |
| **Haptic Feedback** | 触觉震动反馈 | 在开关切换、长按、报错、到达边界时触发细腻的线性马达震动 | 「在重要确认、滑动删除阈值和错误提示处加上分级 Haptic Feedback」 |
| **Rubber-Banding / Overscroll** | 橡皮筋回弹效果 | 列表滚到头时的阻尼拉伸与自然回弹物理感 | 「保持原生级别的 Rubber-Banding 滚动手感，不要生硬截断」 |
| **Gesture Disambiguation** | 手势冲突消解 | 水平滑动卡片、系统边缘返回与垂直列表滚动互不打架 | 「明确 Gesture Disambiguation 优先级，避免横向轮播拦截 iOS 边缘右滑返回」 |
| **Keyboard Avoidance** | 键盘避让 | 软键盘弹起时自动顶起输入框并保持聊天记录可见 | 「聊天页做好 Keyboard Avoidance + 滚动收起键盘（interactive dismiss）」 |
| **Swipe Actions & Pull-to-Refresh** | 侧滑操作与下拉刷新 | 列表项左滑删除/归档、顶部下拉触发刷新 | 「给邮件/待办列表加上跟手的 Swipe Actions 和 Pull-to-Refresh」 |
| **Dynamic Type / Font Scaling** | 动态字体适配 | 跟随系统无障碍字号缩放布局而不文字截断重叠 | 「布局不要写死固定高度，支持系统 Dynamic Type 放大不爆版」 |

---

## 二、生命周期、性能与弱网工程 (Lifecycle, Performance & Offline)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **App Lifecycle (Foreground / Background / Suspended)** | 应用生命周期 | 切后台、锁屏、被系统挂起或杀掉时的状态保存与恢复 | 「切回 Foreground 时自动重连 WebSocket 并恢复草稿，退后台暂停定时器省电」 |
| **Cold Start vs Warm Start** | 冷启动 vs 热启动 | 进程全新启动到首屏可交互的时间 vs 后台唤醒时间 | 「拆解 Cold Start 耗时，把非首屏 SDK 初始化延后到首帧渲染后」 |
| **Frame Drop / Jank (60Hz / 120Hz ProMotion)** | 掉帧与卡顿 | 单帧耗时超过 16.6ms（或 8.3ms）导致肉眼可见卡顿 | 「排查列表快速滑动时的 Jank，把图片解码和 JSON 解析移出主线程」 |
| **Memory Pressure & OOM Kill** | 内存压力与强杀 | 移动设备内存受限，大图缓存不控上限会直接被系统静默闪退 | 「图片列表做降采样（Downsampling）并响应系统 Memory Pressure 清理缓存」 |
| **Offline-First & Optimistic Sync Queue** | 离线优先与同步队列 | 地铁/电梯断网照常操作，写入本地队列待联网后幂等同步 | 「按 Offline-First 设计打卡/笔记功能，断网提交进本地持久队列」 |
| **Universal Links / App Links** | 通用链接 | 点击 HTTPS 链接直接无缝跳进 App 对应页面，未安装则降级网页 | 「配置 iOS Universal Links 和 Android App Links 替代旧 Scheme 弹窗」 |
| **Deep State Restoration** | 深度状态恢复 | App 被系统回收重启后，回到用户刚才看到的页面与滚动位置 | 「在长表单和阅读页实现 State Restoration，防切后台回来重头开始」 |
| **Push Notification & Silent Push** | 推送通知与静默推送 | 唤醒用户或后台静默拉取增量数据的系统通道 | 「用 Silent Push 提前预热未读消息，点开通知实现秒开」 |
| **Biometric Auth & Keychain / Keystore** | 生物识别与安全存储 | FaceID / TouchID 配合硬件加密存储敏感 Token | 「Refresh Token 存进 Keychain/Keystore，绝不放明文 AsyncStorage」 |
| **Battery & Wake Lock Discipline** | 电量与唤醒约束 | 合并网络请求、节制定位精度与后台常驻，避免发热掉电 | 「定位改成按需低精度 + 批量上报，严禁无休止轮询耗电」 |
