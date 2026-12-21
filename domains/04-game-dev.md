# 04 · 游戏开发 (Game Development)

> 为什么 AI 随手写的游戏像「课设 Demo」，而资深开发者的 Vibe Coding 游戏像「Steam 独立佳作」？差距全在下面这些手感、循环与联机术语里。

---

## 一、游戏手感与打击感 (Game Feel & Juice)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Game Feel / Juice** | 游戏手感 / 爽感反馈 | 视觉、音频、微震动、粒子与物理反馈叠加出的「摸上去就爽」的质感 | 「角色移动和攻击太干瘪了，给整体战斗补齐 Juice（粒子、击退、音效微变调）」 |
| **Coyote Time** | 土狼时间 | 角色跑出悬崖边缘后的 ~100ms 宽限窗口内，按跳跃依然生效 | 「平台跳跃加上 100ms Coyote Time，解决玩家觉得"我明明按了跳"的挫败感」 |
| **Input Buffering** | 输入缓冲 | 落地前或硬直结束前几帧按下的指令被缓存，条件一满足立刻触发 | 「给跳跃和翻滚加 120ms Input Buffering，让操作衔接丝滑跟手」 |
| **Hitstop / Freeze Frame** | 顿帧 / 打击停顿 | 命中瞬间极短暂冻结画面（30–80ms），制造强烈重量感与打击感 | 「重击命中敌人时触发 50ms Hitstop + 轻微白色受击闪白（Hit Flash）」 |
| **Startup / Active / Recovery Frames** | 前摇 / 判定帧 / 后摇 | 一次攻击动画的三个阶段，决定动作节奏与博弈窗口 | 「拆清楚轻重攻击的 Startup、Active 和 Recovery Frames，支持后摇闪避取消」 |
| **I-Frames (Invincibility Frames)** | 无敌帧 | 翻滚、受击倒地期间免疫伤害的短暂时间窗口 | 「给翻滚加上前 10 帧 I-Frames，给受击后加 0.5 秒无敌防连续秒杀」 |
| **Animation Canceling** | 动作取消 | 允许特定操作（如闪避、跳跃）打断当前后摇，拉高操作上限 | 「允许玩家在攻击 Recovery 阶段用 Dash 做 Animation Canceling」 |
| **Variable Jump Height** | 可变跳跃高度 | 松开跳跃键时立刻截断上升速度，实现轻点小跳、长按大跳 | 「给重力做上升/下落非对称（下落重力 1.5x），并实现 Variable Jump Height」 |
| **Screen Shake (Trauma-based)** | 屏幕震动（基于创伤值） | 用衰减的 Trauma 平方配合 Perlin Noise 抖动相机，避免机械乱晃 | 「用 Trauma-based Screen Shake，爆炸越大震动越强且平滑衰减」 |
| **Knockback & Hitstun** | 击退与受击硬直 | 命中带来的位移与短暂无法行动时间 | 「给不同武器区分 Knockback 力度和 Hitstun 时长」 |

---

## 二、核心循环、设计与关卡 (Core Loop, Systems & Level Design)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Core Loop & Meta Loop** | 核心循环与外围循环 | 秒级/分钟级玩法循环（打怪→掉宝→变强）+ 天级/局外成长循环 | 「先跑通 30 秒极简 Core Loop，再去加局外 Meta Loop 科技树」 |
| **Telegraphing** | 攻击前摇预告 | Boss 出招前用红圈、蓄力光效、音效提前预告，让玩家"输得服气" | 「所有高伤技能必须有清晰视觉+音效 Telegraphing，拒绝无前摇偷袭」 |
| **Diegetic UI** | 叙事内 UI | 把血量、弹药、体力直接融进角色装备或场景里，而不是贴满 HUD 血条 | 「把武器过热和弹药做成枪身发光指示灯的 Diegetic UI，清空屏幕杂乱 HUD」 |
| **Flow State & Difficulty Curve** | 心流状态与难度曲线 | 挑战与玩家能力动态匹配的节奏起伏（张弛有度，不是单调线性变难） | 「按锯齿状 Difficulty Curve 排布波次，每两波高压战斗后给一个喘息/构筑节点」 |
| **Risk-Reward Tradeoff** | 风险收益博弈 | 走高风险路线/残血贪刀能换来更高回报，激发兴奋感 | 「加一个近身弹反（Parry）机制，制造高 Risk-Reward 博弈」 |
| **Emergent Gameplay** | 涌现式玩法 | 少量正交物理/化学规则互相组合，生出设计师没写死的玩法 | 「让火、油、水、电按统一交互规则运作，产生 Emergent Gameplay」 |
| **Procedural Generation (PCG / WFC)** | 程序化生成 / 波函数坍缩 | 用算法按约束自动生成地图、地牢或关卡 | 「用 Wave Function Collapse 或 BSP 生成保证连通性的 Roguelike 地牢」 |
| **Economy Sink & Faucet** | 经济回收口与产出源 | 游戏内货币/资源的流入源头与消耗出口，防止通胀崩盘 | 「列出所有金币 Faucet 和 Sink，确保后期玩家不会金币溢出无处可花」 |
| **Pity System / Pseudo-Random Distribution** | 保底机制 / 伪随机分布 | 避免极端非酋连空十次，提升玩家主观公平感 | 「暴击和掉落采用 Pseudo-Random Distribution（PRD）并加软硬保底」 |

---

## 三、物理、相机、AI、音频与联机 (Physics, Camera, AI, Audio & Netcode)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Fixed Timestep** | 固定物理步长 | 物理与碰撞按固定 `dt`（如 60Hz）推进，渲染按帧率插值，防止高刷屏穿墙 | 「游戏主循环改成 Fixed Timestep 物理更新 + 渲染插值，彻底解耦帧率」 |
| **Camera Deadzone & Look-Ahead** | 相机死区与前瞻偏移 | 小范围移动不晃镜头，朝向移动方向自动预留前方视野 | 「2D 平台相机加上 Deadzone、Look-Ahead 和平滑阻尼（Spring Damp）」 |
| **Spatial Hash / Quadtree / Octree** | 空间哈希 / 四叉树 / 八叉树 | 避免 $O(N^2)$ 暴力碰撞检测的空间划分加速结构 | 「子弹和敌人超过 500 个时，用 Spatial Hash 替换两层循环碰撞检测」 |
| **Hitbox vs Hurtbox** | 攻击判定框 vs 受击判定框 | 攻击框通常略大于视觉、玩家受击框略小于视觉（让玩家感觉更公平） | 「分离 Hitbox 和 Hurtbox，玩家 Hurtbox 比模型小 15% 提升闪避爽感」 |
| **NavMesh / Behavior Tree / GOAP** | 导航网格 / 行为树 / 目标导向规划 | 游戏 NPC 寻路与智能决策的三大主流架构 | 「别用千行 if-else 写 Boss AI，重构成清晰可读的 Behavior Tree」 |
| **Boids / Flocking & Steering Behaviors** | 群聚算法与转向行为 | 让成群怪物自然包抄、避障、不重叠成一团 | 「给追击小怪加上 Separation Steering Behavior，别全堆在同一个像素点上」 |
| **Client-Side Prediction & Server Reconciliation** | 客户端预测与服务端对账 | 本地按键立即响应不等网络回包，收到服务端权威状态后平滑纠正 | 「多人动作同步上 Client-Side Prediction + Server Reconciliation」 |
| **Rollback Netcode** | 回滚网络代码 | 格斗/快节奏对战先按预测继续跑，迟到输入到达后瞬间回滚重演 | 「双人实时对战采用确定性状态 + Rollback Netcode 抵消网络抖动」 |
| **Entity Interpolation & Lag Compensation** | 实体插值与延迟补偿 | 平滑渲染远端玩家位置 + 射击判定按开枪时刻的历史快照回溯 | 「给远端角色加 100ms 缓冲的 Entity Interpolation，开枪判定加 Lag Compensation」 |
| **Object Pooling** | 对象池 | 预先分配并复用子弹、粒子、敌人实例，消灭 GC 卡顿 | 「子弹、伤害数字和爆炸粒子全部走 Object Pooling，零运行时分配」 |
| **Adaptive Audio & Pitch Randomization** | 动态自适应音频与音高微扰 | 战斗/探索平滑切换音轨；重复音效每次随机微调 ±5% 音高消除机械感 | 「脚步声和射击音效加上 Pitch Randomization，避免连发听起来像电钻」 |
