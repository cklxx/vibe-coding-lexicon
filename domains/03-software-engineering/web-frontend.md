# 03b · Web 前端 (Web Frontend)

> Web 前端的分水岭不在于"会写几个 React 组件"，而在于浏览器渲染管线、状态一致性、性能体感与无障碍细节。

---

## 一、渲染管线与性能优化 (Rendering & Performance)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Core Web Vitals (LCP / INP / CLS)** | 核心网页指标 | 最大内容绘制 / 交互到下一帧延迟 / 累积布局偏移 | 「排查首屏 CLS 抖动，给所有图片和异步区块预留明确尺寸」 |
| **Perceived Latency** | 感知延迟 | 用户主观觉得有多快，往往比真实耗时更重要 | 「通过 Skeleton、乐观更新和预加载降低 Perceived Latency」 |
| **Critical Rendering Path** | 关键渲染路径 | 浏览器从拿到 HTML/CSS/JS 到首次绘制像素的必经链路 | 「优化 Critical Rendering Path：内联关键 CSS、延迟加载非首屏脚本」 |
| **Layout Thrashing / Reflow / Repaint** | 布局抖动 / 回流 / 重绘 | 交替读写 DOM 几何属性导致浏览器反复强制同步重排 | 「把循环里的 `offsetHeight` 读取批量提前，消除 Layout Thrashing」 |
| **Compositor-Only Animation** | 合成层动画 | 只动 `transform` 和 `opacity`，绕过布局与绘制稳跑 60fps | 「动效不要改 `top/left/width`，全改成 GPU 合成层的 `transform`」 |
| **Virtualized List / Windowing** | 虚拟列表 | 上万条数据只渲染视口内可见的几十个 DOM 节点 | 「聊天记录和日志流超过 1000 条必须上 Virtualized List」 |
| **Code Splitting & Lazy Loading** | 代码分割与懒加载 | 按路由或交互按需加载 JS bundle，减小首屏体积 | 「把重型图表库和编辑器做 Route-level Code Splitting」 |
| **Tree Shaking** | 摇树优化 | 打包时静态剔除未被引用的死代码 | 「检查第三方库是否支持 ESM Tree Shaking，别把全量包打进来」 |
| **SSR / SSG / ISR / Streaming SSR** | 服务端渲染生态 | 不同粒度的服务端渲染与增量静态再生策略 | 「营销页走 SSG，个性化仪表盘走 Streaming SSR + Suspense」 |
| **Hydration / Hydration Mismatch** | 水合 / 水合不匹配 | 客户端 JS 接管服务端 HTML；两端输出不一致会引发闪烁或重渲染 | 「修复时间格式化和随机数引发的 Hydration Mismatch」 |
| **Debounce vs Throttle** | 防抖 vs 节流 | 停止输入 N ms 后执行一次 vs 每 N ms 最多执行一次 | 「搜索框联想用 Debounce，滚动监听用 Throttle + `requestAnimationFrame`」 |

---

## 二、状态管理与数据流 (State & Data Fetching)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Single Source of Truth (SSOT)** | 单一事实来源 | 每份状态只存一份，派生数据实时计算而非手动同步 | 「删掉冗余的 `filteredList` state，保持 Single Source of Truth，直接从原列表派生」 |
| **Optimistic UI / Optimistic Update** | 乐观更新 | 点赞/发送后立刻更新界面，请求失败再静默回滚并提示 | 「给点赞、勾选待办加上 Optimistic UI 和失败回滚机制」 |
| **Stale-While-Revalidate (SWR)** | 过期先用后台刷新 | 立即展示本地缓存，同时后台拉取最新数据无缝更新 | 「列表接口用 SWR 策略，切回标签页时自动无感刷新」 |
| **Request Deduplication & Cancellation** | 请求去重与取消 | 同参数并发请求只发一次；旧查询用 `AbortController` 取消防乱序覆盖 | 「搜索切换时用 `AbortController` 取消前一次请求，杜绝旧结果覆盖新结果」 |
| **URL as State** | URL 即状态 | 把筛选、排序、分页、Tab 放进 URL query，刷新不丢、链接可分享 | 「把筛选条件和分页改成 URL as State，支持复制链接直接复现视图」 |
| **State Colocation** | 状态就近放置 | 状态放在离使用者最近的最小公共父组件，别什么都塞全局 Store | 「把弹窗开关和表单草稿从全局 Store 移回组件内部，做好 State Colocation」 |
| **Normalized State** | 范式化状态 | 按 ID 字典存实体，避免深层嵌套导致更新一处要遍历整棵树 | 「评论树和协作者信息用 Normalized State 存储」 |

---

## 三、布局、样式与无障碍 (CSS, Interaction & Accessibility)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Container Queries** | 容器查询 | 组件按自身父容器宽度自适应，而非按整个屏幕宽度 | 「卡片组件用 CSS Container Queries，放进侧边栏或主区都能优雅适配」 |
| **Stacking Context** | 层叠上下文 | 决定 `z-index` 实际生效范围的隔离层级（常是弹窗被遮挡的元凶） | 「用 Portal 把 Modal/Tooltip 挂到根节点，避开父级 `overflow` 和 Stacking Context」 |
| **Fluid Typography (`clamp()`)** | 流式字号 | 随视口平滑缩放字号，不再依赖生硬的断点跳跃 | 「标题用 CSS `clamp()` 实现 Fluid Typography」 |
| **Spring Physics Animation** | 弹簧物理动效 | 用刚度/阻尼替代生硬的线性/贝塞尔时长，支持中途自然打断 | 「抽屉和卡片拖动用 Spring Physics，保证中途松手能丝滑接续速度」 |
| **ARIA / Semantic HTML / A11y** | 语义化与无障碍 | 用原生 `<button>`/`<dialog>` 和 ARIA 属性支持读屏与键盘 | 「所有交互元素使用 Semantic HTML，补全 `aria-label` 和对比度校验」 |
| **Focus Trap & Roving Tabindex** | 焦点陷阱与漫游焦点 | 弹窗内按 Tab 焦点不跑出背景；列表/菜单支持方向键切换 | 「给 Modal 加 Focus Trap，关闭后把焦点还给触发按钮」 |
| **Prefers-Reduced-Motion** | 减弱动态效果偏好 | 尊重系统无障碍设置，为眩晕敏感用户关闭大幅动画 | 「所有动画都加上 `@media (prefers-reduced-motion: reduce)` 降级」 |
| **Responsive vs Adaptive** | 响应式 vs 自适应 | 同一套流式布局连续变形 vs 针对桌面/移动切换不同交互形态 | 「表格在窄屏别硬横向滚动，用 Adaptive 设计切换成卡片视图」 |
