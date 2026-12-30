# 实时 3D 太阳系（Solar System 3D）

> Interactive 3D Solar System built with Three.js (WebGL2), featuring real-time NASA JPL J2000 ephemeris across 38 bodies (planets, major moons, dwarf planets, asteroids & comets), pure WebGL2 HDR Bloom, 3D solar prominences, Lommel-Seeliger lunar shading, analytic planetary ring/eclipse/transit shadows, 4K NASA/SVS textures, 6 real NASA/PDS 3D asteroid `.glb` meshes, comet-fade orbits, zodiacal light, 20 constellations & 6 J2000 deep-sky objects. Open-source under the MIT License.

基于 **HTML + CSS + Three.js（WebGL2）** 的零构建电影级实时 3D 太阳系可视化项目。所有行星、主要卫星、矮行星、小行星、彗星、地球昼夜晨昏线以及银河背景、20 个星座和 6 个深空天体均根据 **NASA JPL 实时历算 / ICRF J2000 星表坐标**计算与对齐。内置程序化纹理作为首屏瞬时占位与断网兜底，并在后台渐进加载 **NASA/USGS/SVS 高清 WebP 贴图与实测 3D `.glb` 小行星模型**（总计约 `12.7 MB`）。

## 核心特性

### 电影级光影管线（零额外 CDN 依赖）
- **纯 WebGL2 HDR 多级泛光（Bloom）+ 画质档位**：内置自研离屏半浮点管线（Bright Extract + 双倍频程 9-tap 高斯模糊 + ACES Filmic 色调映射），右上角提供 `画质: 电影 / 均衡 / 节能` 一键切换（壁纸与嵌入模式默认 `均衡`，无 WebGL2 浮点扩展环境自动回退 `节能`）。
- **3D 动态太阳日珥弧**：5 道基于 `CatmullRomCurve3` + `TubeGeometry` 与流动等离子着色器的磁力拱环，随太阳自转同步运动。
- **Lommel-Seeliger 真实月壤着色**：月球采用 `65% Lommel-Seeliger + 35% Lambert` 与 4K LOLA 法线贴图，呈现真实的满月边缘均匀亮度与锐利晨昏线。
- **物理单次大气散射（Rayleigh + Mie）**：行星与土卫六大气边缘依日照方向、晨昏线暮光及背光前向 Mie 散射动态变化。
- **流光渐变轨道线 & 黄道光微尘带**：每条椭圆轨道沿瞬时偏近点角拖拽由亮渐暗的弧光尾迹；内太阳系添加极淡黄道尘埃光盘（低仰角近景自动淡出，绝不横切行星/月球）。

### 解析级真实阴影（纯 GLSL 数学求交，零锯齿）
- **土星环投射球面阴影**：根据土星实时 `26.73°` 倾角，将主环与卡西尼缝透明度精确投影至土星扁球云带；同时保留土星遮挡后方光环的阴影。
- **真实日食与月食（血月）**：月球经过日地连线时在地表投下本影与半影；月食期间地球大气折射将月面染为铜红色血月。
- **木卫凌木阴影**：四大伽利略卫星实时在木星云顶投射黑色凌木圆影。

### 38 个可导航真实天体
- **太阳 + 八大行星 + 月球**：NASA JPL Standish Table 1（1800–2050）J2000 根数 + Halley 三阶求解器（覆盖高偏心率彗星，残差 `< 1e-15`）；地球依 `23.439°` 倾角与格林尼治恒星时（GMST）实时自转，搭配 4K Blue/Black Marble + MODIS 云层与云影 + 双极动态极光。
- **7 颗主要行星卫星**：木星伽利略卫星（`木卫一 Io`、`木卫二 Europa`、`木卫三 Ganymede`、`木卫四 Callisto`）、土星 `土卫六 Titan`（橙雾大气）与 `土卫二 Enceladus`（南极冰羽喷流）、冥王星伴星 `冥卫一 Charon`。
- **5 颗矮行星**：`冥王星`（New Horizons 实拍）、`谷神星`、`妊神星`（三轴椭球 + 冰环）、`鸟神星`、`阋神星`。
- **14 颗著名小行星**（NASA JPL SBDB 全精度根数）：`智神星`、`婚神星`、`灶神星`、`灵神星`、`艳后星`、`艾达星`、`爱神星`、`法厄同`、`图塔蒂斯`、`丝川`、`迪迪莫斯`、`贝努`、`龙宫`、`阿波菲斯`（已验证 2029-04-13 超近距离安全掠地）。
  - 其中 **6 颗采用 NASA/PDS 实测单件 `.glb` 3D 形状网格**：Vesta、Kleopatra、Eros、Toutatis、Itokawa、Bennu。
- **2 颗周期彗星（动态背阳彗尾）**：`1P/Halley 哈雷彗星`、`67P/C-G 彗星`，随日距动态伸缩蓝色离子尾、暖白尘埃尾与彗发。
- **三大天体带**：主小行星带（1,800）、木星特洛伊群（300，实时跟踪 L4/L5 `±60°`）、柯伊伯带（900 / 壁纸模式 450）。

### 20 个星座 + 6 个深空天体（可点击科普）
- 基于 J2000 真实赤经/赤纬投影，与 NASA SVS 4851 4K 银河严格对齐：黄道十二星座、8 个经典亮星座，以及 **M31 仙女座星系、M42 猎户座大星云、M45 昴星团、LMC 大麦哲伦星云、SMC 小麦哲伦星云、M1 蟹状星云**。
- 左侧导航支持 `全部 / 行星 / 卫星 / 矮行星 / 小行星 / 彗星` 分类筛选；聚焦任意天体自动切入 **3/4 顺光黄金视角**并高亮其流光轨道。

### Homepage / 嵌入式多模式（URL 参数）
- `index.html` — 完整交互界面（默认 `电影` 画质）。
- `index.html?mode=bg` — 壁纸背景模式（无 UI/标签、缓慢环绕、`~30 fps`、`均衡` 画质、`textures/bg/` 轻量贴图）。
- `index.html?mode=embed` — 卡片嵌入模式（左上角迷你状态条与全屏跳转）。
- 全模式支持 `visibilitychange` 后台自动暂停渲染。

## 操作说明

| 操作 | 功能 |
| --- | --- |
| 左键拖拽 / 右键(`Shift`)拖拽 / 滚轮 | 旋转 / 平移 / 指数缩放（支持触控双指捏合） |
| 左侧分类筛选 / 点击导航或 3D 标签 | 3/4 顺光飞越锁定目标并高亮流光轨道 |
| 点击星座或 `✦` 深空天体标签 | 在右侧面板查看学名、距离、星等与中文天文小科普 |
| `画质` 按钮 | 切换 `电影 (HDR 双级泛光)` / `均衡` / `节能` |
| `Space` / `R` / `C` / `H` | 播放暂停 / 回到此刻 / 星座与深空开关 / 隐藏界面 |
| `0` / `1`–`8` / `9` | 聚焦太阳 / 水星–海王星 / 冥王星 |

## 目录结构

```text
solar-system-3d/
├── index.html          # 主应用（HTML + CSS + JS + GLSL + 历算/Bloom/GLB 解析器）
├── textures/           # 4K/2K/1K WebP 行星、8 颗大卫星、太阳、矮行星与 J2000 银河贴图
│   └── bg/             # ?mode=bg 壁纸模式专用轻量 WebP 贴图
├── models/             # 6 个 NASA/PDS 实测单件小行星 3D 形状模型 (.glb)
├── README.md           # 项目说明与素材致谢
├── LICENSE             # MIT 开源协议
└── .gitignore          # 常规忽略规则
```

## 快速使用

- **完整高清模式（推荐）**：用任意静态 HTTP 服务器托管本目录（如 `python -m http.server 8000`）访问即可自动渐进加载 `textures/` 与 `models/`。
- **直接双击打开**：浏览器直接打开 `file://.../index.html` 也可运行（使用内置程序化纹理兜底，需联网加载 Three.js CDN）。

## 素材来源与版权致谢（Credits & Data Sources）

- **NASA Scientific Visualization Studio (SVS)** — *Public Domain*
  - [CGI Moon Kit (#4720)](https://svs.gsfc.nasa.gov/4720/)：LRO 4K 月球色图与 LOLA 激光测高法线。
  - [Deep Star Maps 2020 (#4851)](https://svs.gsfc.nasa.gov/4851/)：ICRF/J2000 真实全天银河星图。
- **NASA / JPL / JHUAPL / SwRI / Cassini / New Horizons** — *Public Domain*
  - [Pluto Global Color Map](https://science.nasa.gov/resource/pluto-global-color-map/)、Enceladus (`PIA12564`)、Charon (`PIA19866`)。
- **USGS Astrogeology Science Center** — *Public Domain*
  - Europa Voyager/GalileoSSI Global Mosaic (`500m`)。
- **NASA 3D Resources & NASA PDS Small Bodies Node** — *Public Domain*
  - [nasa/NASA-3D-Resources](https://github.com/nasa/NASA-3D-Resources)：Vesta、Kleopatra、Toutatis、Bennu 实测形状模型。
  - Gaskell Shape Models（经由 NASA PDS / [3d-asteroids.space](https://3d-asteroids.space/) 归档整理）：433 Eros 与 25143 Itokawa 完整单件实测模型。
- **NASA JPL** — 轨道历算数据来自 Standish Table 1 (J2000) 与 Small-Body Database (SBDB) API。
- **Solar System Scope Textures** — *CC BY 4.0*
  - [solarsystemscope.com/textures](https://www.solarsystemscope.com/textures/)：地球昼夜/云层/法线/海洋高光及行星与矮行星等距柱状贴图。
- **Celestia Community Textures** — *CC BY 3.0 / 4.0*（衍生自 NASA/JPL/USGS/SwRI/MSSS）
  - [CelestiaContent](https://github.com/CelestiaProject/CelestiaContent)：`io.png`（CC BY 4.0）、`ganymede.jpg`（CC BY 3.0）、`titan-clouds.jpg`（CC BY 4.0）。

## 开源协议（License）

项目源代码基于 [MIT License](./LICENSE) 开源；引用的第三方影像与 3D 模型资产分别遵循上述 Public Domain / CC BY 3.0 / CC BY 4.0 许可。
