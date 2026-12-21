# 05 · 图形学与实时渲染 (Computer Graphics & Real-Time Rendering)

> 基础词告别「塑料光照」与「20 FPS 卡顿」；高阶词直接直达 UE5 Nanite、ReSTIR、Radiance Cascades 和现代 GPU 驱动渲染管线的最前沿。
>
> - **🟢 基础组**：现代实时渲染管线与材质光照基本功
> - **🔥 高阶提升组**：GPU 驱动管线、革命性实时 GI、抗锯齿时域算法与数值防闪烁黑科技

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **PBR (Albedo / Metallic / Roughness / Normal)** | 基于物理的渲染 | 遵循能量守恒的现代材质体系，彻底告别旧式塑料感 | 「把 Phong 光照替换成标准 Metallic-Roughness PBR 工作流」 |
| **BRDF (GGX)** | 双向反射分布函数 | 描述表面微平面高光反射分布的数学核心 | 「调整 GGX BRDF 粗糙度映射，让金属高光过渡更自然」 |
| **Vertex / Fragment / Compute Shader** | 顶点 / 片元 / 计算着色器 | GPU 并行几何变换、像素着色与通用计算管线 | 「把 10 万粒子物理更新从 CPU 迁到 Compute Shader」 |
| **Forward+ vs Deferred Shading (G-Buffer)** | 前向+ vs 延迟渲染 | 多光源场景下通过分块光照或 G-Buffer 把复杂度从 $O(N \times L)$ 压平 | 「动态点光源超过 50 盏，切到 Forward+ 或 Deferred Shading」 |
| **GPU Instancing & Draw Call Batching** | GPU 实例化与合批 | 1 次 Draw Call 画出 10,000 棵草或小行星 | 「这 10,000 根草全部走 GPU Instancing + 矩阵缓冲一次绘制」 |
| **Early-Z / Z-Prepass** | 深度预通道 | 先画纯深度剔除被遮挡像素，消灭昂贵片元 Overdraw | 「密林和城市建筑开启 Z-Prepass 减少 Pixel Shader Overdraw」 |
| **Global Illumination (GI) & IBL** | 全局光照与环境贴图照明 | 间接反弹光与 HDRI 环境光，决定 80% 的真实质感 | 「加上 HDRI IBL + 简易漫反射 GI，别让阴影死黑一片」 |
| **Shadow Maps / CSM / PCF** | 阴影贴图与级联软阴影 | 4 级 CSM 兼顾近景锐利与远景覆盖，PCF 柔化边缘 | 「室外大场景上 4 级 Cascaded Shadow Maps + Normal Bias 消 Shadow Acne」 |
| **Ambient Occlusion (GTAO / SSAO)** | 环境光遮蔽 | 压暗接触缝隙与墙角，让物体真正"踩在地上"不悬浮 | 「加上 GTAO 环境光遮蔽，立刻消除场景物体发飘感」 |
| **Tone Mapping (ACES / AgX) & Linear Space** | 线性空间与电影色调映射 | 全链路线性空间算光，末尾用 ACES/AgX 把 HDR 优雅压回 SDR 防高光死白 | 「光照全程 Linear Space 计算，末尾统一走 AgX / ACES Tone Mapping 再转 sRGB」 |
| **Frustum / Occlusion Culling & LOD** | 视锥/遮挡裁剪与多级细节 | 看不见的直接不画，远处的自动降面数 | 「先加 Frustum Culling + 3 级 LOD，室内再加遮挡裁剪」 |
| **Mipmapping / Anisotropic / Quaternion** | 多级纹理、各向异性过滤与四元数 | 消除远处贴图闪烁、保斜视角清晰、避免 3D 旋转万向节死锁 | 「全纹理生 Mipmap 开 16x Anisotropic，3D 旋转全用 Quaternion + SLERP」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Radiance Cascades** | 辐射度级联 | 近年来实时全局光照最大突破之一：利用"近处重空间分辨率、远处重角度分辨率"的半影定理，**无噪声、零闪烁、100% 实时无限多光源软阴影与 2D/3D GI** | 「2D/2.5D 实时多光源软阴影和全局光照直接上 Radiance Cascades，彻底告别蒙特卡洛噪点」 |
| **ReSTIR (GI / DI)** | 时空蓄水池重要性重采样 | 能在实时 60fps 下渲染**一百万盏动态面光源**的现代光追黑魔法：把像素间和帧间的优秀光线样本互相复用 | 「多光源实时光追引入 ReSTIR DI，用时空蓄水池复用把 1 spp 噪点压到接近收敛」 |
| **Bindless Rendering & GPU-Driven Pipeline (`MultiDrawIndirect`)** | 无绑定资源与 GPU 驱动渲染 | CPU 不再逐个物体做裁剪和绑定纹理，把所有 Mesh 和材质索引塞进大数组，**让 GPU Compute Shader 自己裁剪自己发 Draw Call** | 「重构成 Bindless + Compute Frustum/Hi-Z Culling + `MultiDrawIndirect` GPU-Driven 管线，彻底消灭 CPU Draw Call 瓶颈」 |
| **Visibility Buffer** | 可见性缓冲 | 取代臃肿的 4 张 G-Buffer：几何阶段只往屏幕写 1 个 64-bit `(InstanceID, TriangleID)`，大幅砍掉带宽并完美兼容微三角形 | 「带宽受限的高面数延迟管线改用 Visibility Buffer + Compute 材质分类着色」 |
| **Virtual Geometry / Meshlets (Nanite-style DAG)** | 虚拟几何与微网格簇 | 把百万面模型切成 64–128 三角形一组的 Meshlets，构建无缝衔接的层级 DAG，按屏幕像素误差连续无缝切 LOD，零 Popping | 「探索 Mesh Shader + Meshlet 裁剪（Cluster Cone Backface Culling），按像素误差无缝切换细节」 |
| **Reverse-Z Depth Buffer** | 反向深度缓冲 | 把传统 `[0, 1]` 深度反过来映射成近处 `1`、远处 `0` 配合浮点深度缓冲——**直接把远距离 Z-Fighting 闪烁精度提升数个数量级，近乎零成本** | 「3D 透视相机立刻开启 Reverse-Z Depth Buffer（无限远平面），彻底根治远景 Z-Fighting」 |
| **Blue Noise Dithering** | 蓝噪声抖动 | 替代随机白噪声（满屏难看颗粒感）：蓝噪声把误差推向人眼最不敏感的高频区域，配合 TAA 一帧就像平滑高清 | 「光线步进、体积雾和阴影采样偏移全部换成时空 Blue Noise 蓝噪声纹理」 |
| **Temporal Accumulation & Variance Clipping** | 时域累积与方差裁剪 | TAA / 实时降噪不拖影（Ghosting）的核心秘诀：用 3×3 邻域色彩均值与标准差把历史帧钳制在合理盒内 | 「给 TAA / 实时光追降噪加上 Motion Vectors 校验 + YCoCg 空间 Variance Clipping 消除运动鬼影」 |
| **Render Graph / Frame Graph** | 渲染图 / 帧图架构 | 声明式描述每个 Pass 读写哪些纹理，引擎自动做死 Pass 剔除、显存瞬态别名复用（Aliasing）和精准 Barrier 同步 | 「别再手写脆弱的 Vulkan/DX12 Barrier 了，引入 Render Graph 自动管理显存复用与同步屏障」 |
| **Multiple-Scattering Microfacet Energy Compensation** | 多重散射微平面能量补偿 | 标准 GGX 在高粗糙度金属上会莫名发黑（丢能量）；加上 Kulla-Conty 多重散射补偿立刻恢复真实金属光泽 | 「给高粗糙度 PBR 材质补上 Kulla-Conty Multiple-Scattering 能量补偿项，告别发灰金属」 |
| **Dual-Quaternion Skinning** | 双四元数蒙皮 | 解决传统线性混合蒙皮（LBS）在手腕/腰部大角度扭转时塌陷成"拧糖纸"（Candy-Wrapper Artifact）的优雅数学方案 | 「角色关节扭转变形改用 Dual-Quaternion Skinning 保持体积不塌陷」 |
| **Spherical Harmonics (SH) Irradiance** | 球谐函数光照编码 | 仅用 9 个浮点系数（L2 SH）就把一整张 360° 漫反射环境光压进极小内存，光照探针实时插值飞快 | 「把 HDRI 漫反射环境光预积分成 L2 Spherical Harmonics 系数存进光照探针」 |
| **Signed Distance Smooth-Min (`smin`) & MSDF** | 有向距离平滑融合与多通道 SDF | `smin` 让 3D 几何像液态水银般丝滑融合；MSDF 保留文字锐角不发圆，放大 100 倍依然印刷级锋利 | 「UI 字体和矢量图标用 MSDF 渲染；液态/有机造型用 SDF + Polynomial `smin`」 |
| **Wavefront Path Tracing** | 波前路径追踪 | 解决传统 Megakernel 光追线程发散（Warp Divergence）的神级架构：把光线按材质/阶段分队列紧凑批处理，GPU 利用率翻倍 | 「GPU 路径追踪从递归 Megakernel 重构成按阶段排队的 Wavefront Path Tracing」 |
| **Async Compute Queues** | 异步计算队列 | 在光栅化阴影/几何的 GPU 空隙里并发塞入 SSAO、粒子和后处理 Compute Shader，白嫖 15–25% 免费帧率 | 「把粒子模拟和 GTAO 放进 Async Compute Queue，与 Shadow Pass 重叠执行」 |
