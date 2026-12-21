# 03b · Web 前端 (Web Frontend)

> 基础词让你写出「不卡不丑的现代网站」；高阶词直接解锁 Linear、Vercel、Figma 级别的浏览器渲染黑科技与零延迟体感。
>
> - **🟢 基础组**：Web 渲染、状态、样式与无障碍基本功
> - **🔥 高阶提升组**：浏览器底层调度、极速动画与本地优先同步架构（含 🥔 `@poteto` 原话收录）

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Core Web Vitals (LCP / INP / CLS)** | 核心网页指标 | 最大内容绘制 / 交互响应延迟 / 累积布局偏移 | 「排查首屏 CLS 抖动，给所有图片和异步区块预留明确宽高比」 |
| **Perceived Latency** 🥔 `@poteto` | 感知延迟 | 用户主观觉得有多快，往往比真实接口耗时更关键 | 「通过 Skeleton、乐观更新和悬停预取压低 Perceived Latency」 |
| **Optimistic UI** 🥔 `@poteto` | 乐观更新 | 操作瞬间生效，接口失败再丝滑回滚并提示 | 「给点赞、勾选待办加上 Optimistic UI 和失败回滚机制」 |
| **Critical Rendering Path** | 关键渲染路径 | 浏览器从拿到 HTML/CSS/JS 到首次绘出像素的最短链路 | 「优化 Critical Rendering Path：内联关键 CSS、延后非首屏脚本」 |
| **Layout Thrashing / Reflow / Repaint** | 布局抖动 / 回流 / 重绘 | 交替读写 DOM 几何属性逼迫浏览器反复强制同步重排 | 「把循环里的 DOM 几何读取批量提前，彻底消除 Layout Thrashing」 |
| **Compositor-Only Animation** | 合成层动画 | 只动 `transform` 和 `opacity`，稳跑 60/120fps | 「动效禁止改 `top/left/width`，全改成 GPU 合成层的 `transform`」 |
| **Virtualized List / Windowing** | 虚拟列表 | 十万条数据只渲染视口内可见的几十个 DOM | 「日志流和长列表超过 1000 条必须上 Virtualized List」 |
| **Single Source of Truth & URL as State** | 单一事实来源与 URL 即状态 | 派生状态实时计算；筛选/分页放进 URL 刷新不丢可分享 | 「删掉冗余派生 state，把筛选条件和 Tab 改成 URL as State」 |
| **SWR & `AbortController`** | 过期先用与请求取消 | 立即展示缓存后台静默刷新 + 取消过时搜索请求防乱序覆盖 | 「列表用 SWR，搜索切换用 `AbortController` 取消前一次请求」 |
| **Container Queries & Stacking Context** | 容器查询与层叠上下文 | 组件按父容器而非整屏适配 + 用 Portal 避开 `z-index` 遮挡 | 「卡片用 CSS Container Queries，弹窗用 Portal 逃离父级 Stacking Context」 |
| **ARIA / Focus Trap / Reduced Motion** | 无障碍、焦点陷阱与减弱动效 | 原生语义标签、弹窗内锁定 Tab 焦点、尊重系统减弱动画设置 | 「给 Modal 加 Focus Trap 和原生 `<dialog>`，全站适配 `prefers-reduced-motion`」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **FLIP Animation Technique** | First-Last-Invert-Play 魔法 | 把原本必然触发卡顿重排的布局变化（列表重排、网格变详情），逆算成纯 GPU `transform` 丝滑 60fps 动效 | 「列表拖拽排序和卡片展开别用 CSS transition 改宽高，用 FLIP 技巧做成 60fps 合成层动画」 |
| **View Transitions API** | 浏览器原生视图过渡 | 仅几行 CSS + API，让 MPA/SPA 路由切换拥有原生 App 级别的共享元素变形转场 | 「路由切页和主题明暗扩散切换接入原生 View Transitions API，低版本自动 Graceful Degradation」 |
| **Main-Thread Yielding (`scheduler.yield()`)** | 主线程协作让出 | 把长任务拆片并主动把主线程还给浏览器优先响应用户输入，INP 延迟直接从 300ms 干到 16ms | 「重计算和批量渲染循环用 `scheduler.yield()` 分片让出主线程，彻底消灭 INP 卡顿」 |
| **Speculation Rules API (Prerendering)** | 预测性预渲染 | 在用户鼠标刚悬停或即将点击的 100ms 内，浏览器后台提前渲染整张下页，实现**0ms 瞬开** | 「对高频站内导航接入 Speculation Rules API（`moderate` 策略），做到点击瞬开」 |
| **BFCache (Back-Forward Cache)** | 浏览器往返缓存 | 用户点浏览器前进/后退时完整冻结恢复整个 JS/DOM 堆，实现瞬间返回——一个 `unload` 监听就能毁掉它 | 「审计页面是否破坏 BFCache：删掉 `unload` 监听、关闭页前释放未决 WebSocket，确保瞬时后退」 |
| **CSS Containment & `content-visibility: auto`** | CSS 隔离与视口外跳过渲染 | 告诉浏览器"屏外这 500 篇文章的布局渲染先完全跳过"，首屏渲染速度立涨 5–10 倍 | 「超长文档和 Feed 卡片加上 `content-visibility: auto` + `contain-intrinsic-size`」 |
| **Fine-Grained Reactivity (Signals)** | 细粒度响应式信号 | 绕过整棵组件树 Virtual DOM Diff，状态一变直接精准更新那一个文本节点（Solid/Svelte 5/Preact Signals 核心） | 「高频实时表格/股价面板避开全树 re-render，采用 Fine-Grained Reactivity 或原子订阅」 |
| **Resumability (vs Hydration)** | 可恢复性（对比水合） | 传统 SSR 到客户端必须把整页 JS 重跑一遍才能点（Hydration）；Resumability 序列化执行边界，首屏 **0KB JS 立即交互** | 「分析首屏 TTI 瓶颈：把静态内容切到 Islands Architecture 或 Resumability，砍掉无意义 Hydration」 |
| **Local-First Sync Engine (Replicache / Zero / CRDT)** | 本地优先同步引擎 | 浏览器 IndexedDB 里存全量工作集，所有读写 0ms 本地完成、后台增量同步（Linear 丝滑到离谱的真正秘密） | 「把协作应用改造成 Local-First Sync Engine：本地内存/IndexedDB 瞬时读写 + 增量 Mutation 同步」 |
| **OffscreenCanvas & WebGPU Compute** | 离屏画布与浏览器 GPU 计算 | 把重型图表、视频滤镜、万点散点图全丢给 Worker + OffscreenCanvas / WebGPU，主线程纹丝不动 | 「百万点数据可视化移到 Worker + OffscreenCanvas / WebGPU 渲染，彻底解放 UI 主线程」 |
| **Overscroll Chaining (`overscroll-behavior`)** | 滚动链穿透控制 | 弹窗或侧边栏滚到底时防止意外带动背后整个页面跟着乱滚，并禁用移动端下拉误刷新 | 「抽屉和侧边栏全部加上 `overscroll-behavior: contain`，彻底消灭滚动穿透」 |
| **Subpixel Layout & Optical Kerning (`tabular-nums`)** | 等宽数字与排版微调 | 实时倒计时、金额和表格数字跳动晃眼？一行 `font-variant-numeric: tabular-nums` 瞬间变专业金融终端 | 「所有计时器、百分比和金融表格数字强制开启 `font-variant-numeric: tabular-nums`」 |
| **Inert Attribute (`inert`)** | 惰性子树锁定 | 一行原生 HTML 属性让背景页面彻底不可点击、不可 Tab 聚焦、对读屏不可见，替代脆弱的手写遮罩 | 「打开 Modal/Drawer 时给主内容区加原生 `inert` 属性，优雅锁死焦点与交互」 |
| **Concurrent Tearing** | 并发渲染撕裂 | 外部 Store 在并发渲染中途变化，导致同一帧里屏幕上下两处显示出前后矛盾的两个版本数据 | 「自定义外部状态订阅必须通过 `useSyncExternalStore`，彻底杜绝 Concurrent Tearing」 |
| **Scroll-Driven Animations (CSS)** | CSS 原生滚动驱动动画 | 0 行 JS、运行在合成线程的视差与阅读进度条，哪怕主线程卡死依然 120fps 丝滑 | 「阅读进度条和吸顶缩放用 CSS `animation-timeline: scroll()` 实现，零 JS 开销」 |
