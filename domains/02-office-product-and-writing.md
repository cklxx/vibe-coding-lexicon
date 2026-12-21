# 02 · 办公、产品、设计与表达 (Office, Analytics, Product, UX & Writing)

> 非代码场景同样是 Vibe Coding 主战场。基础词帮你理顺结构，高阶词让你的文档、表格和界面瞬间拥有顶级产品总监与设计大师的审美。
>
> - **🟢 基础组**：日常写作、报表、原型沟通的核心词
> - **🔥 高阶提升组**：心理学定律、视觉光学秘密与顶级决策框架（含 🥔 `@poteto` 原话收录）

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **BLUF (Bottom Line Up Front)** | 结论先行 | 第一段三句话直接给结论和需要拍板的事 | 「按 BLUF 重写这份汇报，第一段直接给结论与行动项」 |
| **MECE** | 相互独立，完全穷尽 | 分类既不重叠也不遗漏 | 「把这 15 条问题按 MECE 归类成 3–4 个根因维度」 |
| **Pyramid Principle** | 金字塔原理 | 中心思想统领分组论点，层层递进 | 「用 Pyramid Principle 重排这份方案的大纲」 |
| **Signal-to-Noise Ratio (SNR)** | 信噪比 | 有效信息与废话套话的比值 | 「删掉所有铺垫和套话，把这段文本的 SNR 拉满」 |
| **Tidy Data / Normalization** | 整洁数据 | 一行一个观测、一列一个变量，拒绝合并单元格 | 「先把这份杂乱 Excel 清洗成 Tidy Data，再做统计脚本」 |
| **Pivot Table / Reconciliation** | 透视表 / 对账 | 多维聚合汇总 + 逐行核对两份账目差异 | 「写脚本对订单表和银行流水做 Reconciliation，导出差异明细」 |
| **Audit Trail** | 审计追踪 | 完整记录每笔修改的来源、时间、操作者与前后值 | 「给自动改表脚本保留 Audit Trail，严禁静默覆盖原数据」 |
| **Cohort / Funnel / Unit Economics** | 留存队列 / 漏斗 / 单位经济 | 按周期追踪留存、定位转化流失节点、算清 LTV/CAC | 「按周画 Cohort 留存热力图，并补一张 LTV/CAC 回本模型」 |
| **Sensitivity Analysis & Waterfall** | 敏感性分析与瀑布图 | 变动关键假设看波动 + 拆解期初到期末的正负贡献 | 「给毛利预测加二维 Sensitivity Analysis 和 Waterfall Chart」 |
| **Visual Hierarchy** | 视觉层级 | 用字号、字重、对比度、留白引导视线按主次扫读 | 「重构仪表盘 Visual Hierarchy，拉开主 KPI 与辅助信息的视觉差距」 |
| **Empty State & Skeleton Screen** | 空状态与骨架屏 | 无数据时的引导页 + 加载时的布局占位轮廓 | 「补全有引导按钮的 Empty State，把转圈 loading 换成 Skeleton Screen」 |
| **Design Tokens** | 设计令牌 | 把颜色、间距、圆角、字号抽象为语义变量统一复用 | 「先定义语义化 Design Tokens，禁止在组件里硬编码色值」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Information Scent** 🥔 `@poteto` | 信息气味 | 用户仅凭文案/图标就能准确嗅出点进去会得到什么，不必盲猜试错 | 「重构导航和按钮文案的 Information Scent，干掉"探索""更多"这类无意义词」 |
| **Progressive Disclosure** 🥔 `@poteto` | 渐进式披露 | 首屏只暴露核心 20%，高级能力按需浮现——同时兼顾"小白秒懂"与"专家强大" | 「按 Progressive Disclosure 改造设置页，把高频 3 项放顶层、其余折叠进高级面板」 |
| **Optical Alignment** | 视觉光学对齐 | 播放键三角形在数学上居中却看起来偏左——顶级 UI 会刻意偏移 1–2px 达成**人眼居中** | 「给播放图标、圆角内的按钮和混排字号做 Optical Alignment，而不是死板几何居中」 |
| **Squircle (Superellipse / Continuous Curvature)** | 超椭圆连续曲率圆角 | Apple 硬件与 iOS 图标看起来高级的核心秘密：角部曲率连续平滑过渡，而非生硬的圆弧切线 | 「圆角卡片和图标采用 Continuous Curvature Squircle，告别廉价生硬圆角」 |
| **Doherty Threshold (<400ms)** | 多尔蒂阈值 | 当系统响应压进 **400ms** 以内，人类心流不会被打断，交互从"工具"跃迁为"肢体延伸" | 「把核心搜索与切换交互压到 Doherty Threshold (400ms) 以内，超时的先给即时骨架/乐观反馈」 |
| **Tesler's Law (Conservation of Complexity)** | 特斯勒定律（复杂度守恒） | 系统的固有复杂度不会凭空消失，只能在「工程师扛」和「用户扛」之间转移 | 「按 Tesler's Law 把格式校验和默认推断揽回后端，别把复杂度甩给用户填 15 个表单框」 |
| **Zeigarnik Effect** | 蔡格尼克效应 | 人类对"已完成"的事秒忘，对"完成 80% 未完结"的进度念念不忘 | 「引导流程利用 Zeigarnik Effect：注册后默认已勾选第 1 步（25% 完成），拉高激活率」 |
| **Peak-End Rule** | 峰终定律 | 用户对整个体验的记忆，几乎只由「最高潮瞬间」和「结尾瞬间」决定 | 「用 Peak-End Rule 打磨支付完成页和导出成功动效，把结尾做成记忆点」 |
| **Von Restorff Effect (Isolation Effect)** | 冯·雷斯托夫效应（孤立效应） | 一组相似元素中，唯一与众不同的那个会被大脑瞬间锁定并牢记 | 「定价页用 Von Restorff Effect 只高亮一个推荐档位，不要三个方案全都花里胡哨」 |
| **Aesthetic-Usability Effect** | 美感可用性效应 | 视觉越克制优雅的产品，用户主观上会觉得它越流畅、越容忍小瑕疵 | 「拉齐排版网格、字重比例和 8pt 间距体系，吃满 Aesthetic-Usability Effect」 |
| **Spatial Continuity / Shared Element Transition** | 空间连续性与共享元素转场 | 列表卡片点击后原地平滑展开成详情页，大脑不丢失空间坐标，彻底消除跳页割裂感 | 「列表进详情加上 Spatial Continuity 共享元素过渡，别生硬闪白切页」 |
| **Good Friction vs Bad Friction** | 良性阻力 vs 恶性阻力 | 日常高频路径零阻力，但删库/转账刻意加确认门槛防误触 | 「注册流程去尽 Bad Friction，删除项目加输入名称确认的 Good Friction」 |
| **Premortem** | 事前验尸 | 别问"这方案有什么风险"，改问**"假设半年后这项目彻底失败了，复盘报告里第一条死因是什么？"** | 「对这份产品方案做一次 Premortem：假设上线 3 个月凉透了，列出最致命的 5 个死因」 |
| **Chesterton's Fence** | 切斯特顿栅栏 | 拆掉任何看起来"多余"的老规则/老代码前，必须先弄明白当年为什么建它 | 「按 Chesterton's Fence 审计这段历史兼容逻辑，确认原约束已失效再删」 |
| **Two-Way Door vs One-Way Door** | 双向门 vs 单向门决策 | 可逆决定（Two-Way Door）5 分钟拍板快跑；不可逆决定（One-Way Door，如公开 API/数据格式）才花重兵评审 | 「把架构改动按 One-Way / Two-Way Door 分类，单向门才做严格 RFC」 |
| **Steelmanning** | 最强论点反驳 | 先把反对方案补强到最强形态再论证，彻底消灭自嗨和信息茧房 | 「不要敷衍对比，先 Steelman 竞争方案，再证明为什么我们仍选当前路线」 |
| **Base Rate Neglect** | 基础比率忽视 | 看到局部亮眼指标就激动，却忘了整体大盘基线概率的经典认知偏差 | 「评估新功能转化提升前先标出大盘 Base Rate，别被小基数涨幅误导」 |
| **Deslop / Unslop** 🥔 `@poteto` | 去 AI 味 | 清除空洞排比、破折号套话、"不仅…而且…"、过度修饰与假大空总结 | 「对全文做一次彻底 Unslop：删掉所有 AI 腔过渡句、空洞形容词和总结废话」 |
