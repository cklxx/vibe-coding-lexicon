# 04 · 游戏开发 (Game Development)

> 这正是点燃整个 X 圈「Learn more words」浪潮的引爆点！
> 基础词帮你跑通能玩的游戏，高阶词直接把「AI 玩具」拉升到「Steam 好评如潮的商业手感与工业架构」（完整收录 🥔 `@poteto`、🎙️ `@xQc` 直播连线实战词汇）。
>
> - **🟢 基础组**：手感、核心循环、物理与联机基本功
> - **🔥 高阶提升组**：4 象限 UI、ECS 数据导向架构、动画匹配、关卡视觉牵引与 AI 导演系统

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Game Feel / Juice** | 游戏手感 / 爽感反馈 | 粒子、击退、受击闪白、屏幕微震与音效叠加出的"摸上去就爽"的质感 | 「战斗太干瘪了，补齐完整 Juice（击退、粒子、受击闪白、音效变调）」 |
| **Coyote Time** 🥔 `@poteto` | 土狼时间 | 跑出悬崖边缘后的 ~100ms 宽限期内按跳跃依然生效 | 「平台跳跃加 100ms Coyote Time，解决边缘按跳没反应的挫败感」 |
| **Input Buffering** | 输入缓冲 | 落地或硬直结束前几帧按下的操作被缓存，条件一满足立刻触发 | 「给跳跃和翻滚加 120ms Input Buffering，让连招丝滑跟手」 |
| **Hitstop / Freeze Frame** 🥔 `@poteto` | 顿帧 / 打击停顿 | 命中瞬间极短暂冻结画面（30–80ms），瞬间拉出武器重量感与打击感 | 「重击命中触发 50ms Hitstop + 受击闪白」 |
| **Startup / Active / Recovery Frames** 🥔 `@poteto` | 前摇 / 判定帧 / 后摇 | 一次攻击的三个帧段，决定动作博弈节奏 | 「明确拆出轻重攻击的 Startup、Active 和 Recovery Frames」 |
| **I-Frames & Animation Canceling** | 无敌帧与动作取消 | 翻滚无敌窗 + 允许用闪避打断攻击后摇拉高操作上限 | 「翻滚加前 10 帧 I-Frames，允许在 Recovery 阶段用 Dash 做 Animation Canceling」 |
| **Variable Jump Height & Asymmetric Gravity** | 可变跳高与非对称重力 | 早松键截断上升速度 + 下落重力 1.5x 告别飘忽月球跳 | 「实现 Variable Jump Height，下落重力设为上升的 1.5 倍」 |
| **Core Loop & Find the Fun** 🥔 `@poteto` / 🎙️ `@xQc` | 核心循环与尽早找到乐趣 | 先用 30 秒粗糙原型验证"到底好不好玩"，再谈美术和局外系统 | 「先停掉美术和科技树，聚焦 30 秒 Core Loop 直到亲自玩着停不下来（Find the Fun）」 |
| **Telegraphing** | 攻击前摇预告 | Boss 出大招前用红光、蓄力音、起手姿提前预告，让玩家"输得服气" | 「所有高伤技能必须有清晰视觉 + 音效 Telegraphing，拒绝无前摇偷袭」 |
| **Fixed Timestep & Object Pooling** | 固定物理步长与对象池 | 物理按 60Hz 固定步长推进防高刷穿墙；子弹粒子全进对象池消灭 GC 卡顿 | 「物理主循环用 Fixed Timestep + 渲染插值，子弹粒子 100% 走 Object Pooling」 |
| **Hitbox vs Hurtbox** | 攻击框 vs 受击框 | 玩家攻击框略宽容、受击框略小于视觉模型，大幅提升公平爽感 | 「分离 Hitbox 和 Hurtbox，玩家 Hurtbox 缩小 15%」 |
| **NavMesh / Behavior Tree / Spatial Hash** | 导航网格 / 行为树 / 空间哈希 | NPC 寻路、模块化 AI 决策、以及 $O(N)$ 空间碰撞加速 | 「Boss AI 改成 Behavior Tree，碰撞检测用 Spatial Hash 替换 $O(N^2)$」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Diegetic UI (4-Quadrant UI Taxonomy)** 🥔 `@poteto` | 叙事内 UI（含 Spatial / Meta / Non-Diegetic） | `@poteto` 教 `@xQc` 时亲口点的经典词！把血量/过热/弹药融进角色背包、枪身发光灯和伤痕里，彻底清空屏幕杂乱血条 | 「把弹药和过热改成枪身发光刻度的 Diegetic UI，非必要信息不要贴在 Non-Diegetic HUD 上」 |
| **ECS (Entity Component System) & Archetype Storage** | 实体组件系统与原型内存布局 | 彻底抛弃深层面向对象继承树，把同构组件连续打包进内存数组，同屏 10 万弹幕/单位稳跑 120fps | 「用 Data-Oriented ECS（Archetype 连续内存布局）管理万级弹幕和怪物实体」 |
| **Continuous Collision Detection (CCD / Swept AABB)** | 连续碰撞检测 | 解决高速子弹/冲刺角色一帧直接**穿墙飞过去**的经典物理灾难（Tunneling） | 「高速投射物和冲刺开启 Swept AABB / CCD，彻底杜绝穿墙 Tunneling」 |
| **Inverse Kinematics (IK) & Foot Locking** | 反向运动学与脚步贴地锁止 | 角色踩斜坡、上下楼梯时膝盖和脚掌自动贴合地面，告别"滑冰悬浮塑料腿" | 「给角色双腿加 Two-Bone IK + 地面射线 Foot Locking，上坡下楼梯绝不滑步」 |
| **Motion Matching & Root Motion** | 动作匹配与根骨骼位移 | 现代 3A（《最后生还者》《荣耀战魂》）告别臃肿动画状态机的终极技术：按当前速度姿态实时搜最丝滑的动作帧 | 「角色移动起步/急停改用 Root Motion 或简化版 Motion Matching，消除脚步打滑」 |
| **Procedural Animation (Spring-Damper Rig)** | 程序化弹簧阻尼动画 | 无需美术 K 帧，仅靠几行二阶弹簧物理让角色披风、蜘蛛腿、武器后坐力活灵活现 | 「给武器后坐力、UI 卡片和四足怪物腿部加上 Second-Order Spring-Damper 程序化动画」 |
| **Rollback Netcode (GGPO) & Determinism** | 回滚网络代码与确定性模拟 | 跨洋 150ms 延迟下格斗/动作对战依然零本地输入延迟的行业奇迹：预测执行 + 迟到包瞬间回滚重演 | 「用定点数确定性状态 + Rollback Netcode 实现零本地延迟的实时对战同步」 |
| **Client-Side Prediction, Reconciliation & Lag Comp** | 客户端预测、服务端对账与延迟补偿 | FPS/动作网游三大支柱：本地立刻动、服务端权威纠偏、开枪瞬间服务端按延迟回溯历史 Hitbox | 「射击同步实现 Client-Side Prediction + Server Reconciliation + 服务端历史快照 Lag Compensation」 |
| **GOAP / Utility AI / Influence Maps** | 目标导向规划 / 效用 AI / 影响力热力图 | 让敌人不再像傻瓜机器：按火力热力图自动找掩体包抄、按效用曲线动态权衡"加血 vs 补刀" | 「小队战术敌人引入 Influence Map 避开火力网并寻找侧翼掩体，用 Utility AI 做动态决策」 |
| **Grayboxing / Whiteboxing** | 灰盒关卡验证 | 在做任何精美建模贴图前，先用纯色方块验证跳跃距离、掩体高度、节奏和视野 | 「先用纯粹几何体 Grayboxing 跑通关卡动线和战斗节奏，好玩后再上美术资产」 |
| **Sightlines, Leading Lines & Weenie** | 视线引导、引导线与视觉磁铁 | 迪士尼与《艾尔登法环》的隐藏无字教程：远处的发光巨树（Weenie）和建筑线条天然把玩家吸往主线，不需要满屏任务箭头 | 「关卡构图设计清晰 Sightlines 和远景地标 Weenie，去掉丑陋的 3D 导航大箭头」 |
| **AI Director & Dynamic Pacing Beats** | AI 导演系统与动态节奏节拍 | 《求生之路》传奇设计：实时监控玩家血量、压力和心跳，动态调度尸潮高潮与喘息补给段 | 「加入轻量级 AI Director，根据玩家残血压力和击杀速度动态调整刷怪节奏（Build-Up → Peak → Relax）」 |
| **Hit Confirmation, Whiff Punish & Frame Advantage** | 确认连段、差合反击与帧数差 | 格斗与硬核动作游戏真正有深度的灵魂：打中/被防住后的正负帧差创造出精妙心理博弈 | 「给轻重攻击标清楚 On-Hit / On-Block Frame Advantage，让防御反击和 Whiff Punish 成立」 |
| **Audio Ducking / Sidechain & Acoustic Occlusion** | 音频闪避与声学遮挡 | 爆炸或 Boss 吼叫时自动瞬压背景音乐（Ducking），隔墙的脚步声自动套低通滤波（Occlusion），沉浸感瞬间翻倍 | 「给爆炸/对话加背景音乐 Audio Ducking，隔墙音源自动应用 Low-Pass Acoustic Occlusion」 |
| **Barks (Contextual NPC Voice/Text)** | 情境短台词 | 敌人发现玩家、队友残血、弹药告急时的简短动态反馈，既活络世界又充当无 UI 战场情报 | 「给队友和敌人加带冷却与去重的 Contextual Barks，用语音/气泡传递战况」 |
| **Trauma-Based Camera Shake & Look-Ahead Deadzone** | 创伤值相机震动与前瞻死区 | `shake = trauma² × PerlinNoise` 配合移动方向前瞻偏移，爽感拉满却绝不晕 3D | 「2D/3D 相机集成 Trauma² Perlin Shake + 速度前瞻 Look-Ahead + Deadzone」 |
