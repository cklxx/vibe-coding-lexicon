# 05 · 图形学与实时渲染 (Computer Graphics & Rendering)

> 画面为什么「塑料感重」「帧率暴跌」「锯齿闪烁」？把图形学管线的词说准，AI 立刻能给出 Shader 级与 GPU 级的正确解法。

---

## 一、渲染管线与材质着色 (Pipeline, Shaders & Materials)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **PBR (Physically Based Rendering)** | 基于物理的渲染 | 遵循能量守恒的现代材质体系（Albedo / Metallic / Roughness / Normal） | 「把旧的 Phong 光照换成标准 Metallic-Roughness PBR 工作流，消除塑料感」 |
| **BRDF** | 双向反射分布函数 | 描述光线击中物体表面后向各个方向反射比例的数学模型（如 Cook-Torrance） | 「微调高光项 GGX BRDF 的粗糙度映射，让金属质感更真实」 |
| **Shader (Vertex / Fragment / Compute / Mesh)** | 着色器 | 在 GPU 上并行执行的顶点变换、像素着色、通用计算与网格着色程序 | 「把大量粒子位置更新从 CPU 迁到 Compute Shader 里跑」 |
| **Forward+ vs Deferred Shading** | 前向+ vs 延迟渲染 | 多光源场景下延迟渲染把几何信息先写入 G-Buffer，再按屏幕像素统一算光照 | 「场景超过 100 盏动态点光源，切到 Forward+ 或 Deferred Shading」 |
| **G-Buffer** | 几何缓冲 | 延迟渲染中存放每个像素位置、法线、反照率、粗糙度的多张离屏纹理 | 「优化 G-Buffer 打包格式，把法线用八面体编码（Octahedral Encoding）省带宽」 |
| **Draw Call Batching / GPU Instancing** | 合批与 GPU 实例化 | 把成千上万棵草/树/子弹合并成 1 次 Draw Call 交给 GPU 绘制 | 「这 10,000 根草别逐个 Draw，用 GPU Instancing + 矩阵缓冲一次画完」 |
| **Early-Z / Z-Prepass** | 提前深度测试 / 深度预通道 | 先画一遍纯深度筛掉被遮挡像素，避免昂贵的片元着色白算（Overdraw） | 「复杂地形和植被开启 Z-Prepass，减少 Pixel Shader Overdraw」 |
| **Alpha Testing vs Alpha Blending** | 透明裁剪 vs 半透明混合 | 镂空树叶用 Cutout（不需排序）；玻璃烟雾用半透明混合（需从后往前排序） | 「铁丝网和树叶用 Alpha-to-Coverage / Alpha Testing，避免透明排序错乱」 |
| **Normal Mapping / Parallax Occlusion Mapping** | 法线贴图 / 视差遮挡贴图 | 不增加多边形数量，在像素级模拟凹凸细节与立体深度 | 「地面砖块加上 Normal Map + Parallax Occlusion Mapping 增加立体感」 |
| **UV Unwrapping & Texel Density** | UV 展开与纹素密度 | 把 3D 表面展平映射到 2D 贴图，并保持各物体表面清晰度一致 | 「检查建筑墙面和柱子的 Texel Density，避免有的地方清晰有的地方糊成马赛克」 |

---

## 二、光照、阴影与后处理 (Lighting, Shadows & Post-Processing)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Global Illumination (GI) & IBL** | 全局光照与基于图像的光照 | 间接反弹光与环境贴图（HDRI）照明，决定画面真实感的 80% | 「加上环境贴图 IBL + 简单漫反射 GI 探针，别让阴影处死黑一片」 |
| **Ray Tracing / Path Tracing** | 光线追踪 / 路径追踪 | 物理追踪光线弹射计算真实反射、折射与软阴影 | 「用 Path Tracing 参考渲染校验实时光栅化场景的光照基调」 |
| **BVH (Bounding Volume Hierarchy)** | 包围体层次结构 | 加速光线求交与碰撞查询的树形空间结构 | 「给自定义 CPU/GPU 光追器建 SAH 优化的 BVH，替代遍历所有三角形」 |
| **Shadow Maps / CSM / PCF / PCSS** | 阴影贴图与软阴影 | 级联阴影（CSM）解决远近分辨率矛盾；PCF/PCSS 消除锯齿实现接触硬化软阴影 | 「大室外场景上 4 级 Cascaded Shadow Maps + Normal Bias 消除 Shadow Acne（阴影粉刺）」 |
| **Ambient Occlusion (SSAO / GTAO / RTAO)** | 环境光遮蔽 | 压暗墙角、缝隙、接触面底部，让物体"真正踩在地上"不发飘 | 「加上 GTAO 环境光遮蔽，立刻消除场景物体悬浮感」 |
| **Screen-Space Reflections (SSR)** | 屏幕空间反射 | 利用当前屏幕缓冲做低开销的积水/地板实时反射 | 「湿润路面加 SSR，并在屏幕边缘平滑回退到 Cubemap 反射」 |
| **Tone Mapping (ACES / AgX)** | 色调映射 | 把 HDR 高动态范围亮度优雅压回显示器 SDR，防高光死白过曝 | 「全链路用 Linear Color Space 计算，最后统一走 ACES / AgX Tone Mapping 再转 sRGB」 |
| **Bloom & Volumetric Fog** | 泛光与体积雾 | 高光溢出柔光与丁达尔光束氛围感 | 「在 HDR 空间加阈值可控的物理 Bloom，加一点高度雾拉开空间纵深」 |
| **Color Grading & LUT** | 调色与颜色查找表 | 通过 3D LUT 统一整场画面的电影级色彩氛围 | 「后处理末尾加一个 3D LUT Color Grading 通道统一视觉风格」 |
| **Subsurface Scattering (SSS)** | 次表面散射 | 光线穿透皮肤、玉石、树叶内部散射出的通透感 | 「角色皮肤和薄树叶开 Subsurface Scattering，告别蜡像感」 |

---

## 三、几何、裁剪、数学与抗锯齿 (Geometry, Culling, Math & AA)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Frustum Culling & Occlusion Culling** | 视锥裁剪与遮挡裁剪 | 视野外的和被高墙挡住的物体直接不送 GPU | 「先做粗粒度 Frustum Culling，室内复杂场景再加 Hi-Z Occlusion Culling」 |
| **LOD (Level of Detail) & Meshlets** | 多细节层次与微网格 | 远处的模型自动切换低面数版本，省下 80% 顶点开销 | 「大场景树木和建筑配 3 级 LOD，远处自动淡入 Billboard」 |
| **Mipmapping & Anisotropic Filtering** | 多级渐远纹理与各向异性过滤 | 消除远处贴图摩尔纹闪烁，并保持斜视角地面的清晰度 | 「所有 3D 纹理生成 Mipmap 并开启 8x/16x Anisotropic Filtering」 |
| **Anti-Aliasing (MSAA / TAA / FXAA / DLSS / FSR)** | 抗锯齿与超分 | 消除边缘狗牙与时间抖动的各类方案 | 「延迟渲染管线加上带运动矢量（Motion Vectors）的 TAA」 |
| **Signed Distance Field (SDF)** | 有向距离场 | 用数学函数表示任意点到物体表面的最近距离，极适合无损字体、布尔融合与软阴影 | 「UI 字体和 2D 霓虹光效改用 MSDF/SDF 渲染，放大 10 倍依然锐利」 |
| **Quaternion & Gimbal Lock** | 四元数与万向节死锁 | 用四元数做 3D 旋转与球面插值（SLERP），彻底避免欧拉角锁死 | 「3D 相机和骨骼旋转全部用 Quaternion + SLERP，别直接对欧拉角插值」 |
| **Raymarching & Marching Cubes** | 光线步进与移动立方体 | 渲染体积云/分形/SDF，以及把体素场转成三角网格的核心算法 | 「做可破坏地形和体素洞穴用 Marching Cubes / Dual Contouring 生成平滑网格」 |
| **Double Buffering & VSync / Frame Pacing** | 双缓冲、垂直同步与帧步调 | 消除画面撕裂并让每一帧间隔均匀，杜绝 Micro-stutter | 「排查明明 120 FPS 却感觉卡顿的问题，检查 Frame Pacing 而不是平均帧率」 |
