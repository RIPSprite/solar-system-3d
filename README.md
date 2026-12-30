# 实时 3D 太阳系（Solar System 3D）

> Interactive 3D Solar System built with Three.js (WebGL), featuring real-time NASA JPL J2000 planetary, asteroid, dwarf planet & comet ephemeris, 4K NASA/SVS textures, 6 real NASA/PDS 3D asteroid shape meshes (`.glb`), J2000-aligned Milky Way & constellations, GMST Earth rotation, and Homepage live-wallpaper/embed modes. Open-source under the MIT License.

基于 **HTML + CSS + Three.js（WebGL）** 的零构建可交互 3D 太阳系可视化项目。所有行星、矮行星、小行星、彗星、月球位置，地球昼夜晨昏线以及银河背景和 20 个星座均严格按照 **NASA JPL 实时天文历算 / ICRF J2000 星表坐标**计算与对齐。内置完整程序化纹理作为首屏瞬时占位与断网兜底，并在后台渐进加载 **NASA 高清 WebP 贴图与实测 3D `.glb` 小行星模型**。

## 核心特性

- **31 个可导航真实天体（NASA JPL 全精度历算）**：
  - **太阳 + 八大行星 + 月球**：NASA JPL Standish Table 1（1800–2050）J2000 开普勒根数 + Halley 三阶求解器（覆盖高偏心率彗星，残差 `< 1e-15`）；月球采用含出差/二均差/周年差修正的 Meeus 模型；地球按 `23.439°` 黄赤交角倾斜并依格林尼治恒星时（GMST）实时自转。
  - **5 颗矮行星**：`冥王星`（New Horizons 实拍地表）、`谷神星`（Dawn）、`妊神星`（高速自转三轴椭球 + 冰环）、`鸟神星`、`阋神星`（当前约 95 AU）。
  - **14 颗著名小行星**（NASA JPL SBDB 瞬时根数）：`智神星`、`婚神星`、`灶神星`、`灵神星`（金属核候选体）、`艳后星`、`艾达星`、`爱神星`、`法厄同`（双子座流星雨母体，近日距 0.14 AU）、`图塔蒂斯`、`丝川`、`迪迪莫斯`（DART 撞击双星系统）、`贝努`、`龙宫`、`阿波菲斯`（已验证 2029-04-13 超近距离安全掠地）。
  - **2 颗著名周期彗星**（动态背阳彗尾）：`1P/Halley 哈雷彗星`（75.3 年逆行轨道）与 `67P/C-G 彗星`（双叶“橡皮鸭”彗核），配备随日心距动态伸缩的**蓝色离子尾 + 暖白尘埃尾 + 彗发**，始终严格背向太阳。
  - **三大天体带**：主小行星带（1,800 个不规则碎石实例 + C/S/M 光谱色）、**木星特洛伊群**（300 个实例实时跟踪木星 L4 / L5 `±60°`）、**柯伊伯带**（900 个外太阳系冰质天体，壁纸模式自动减半至 450）。
- **6 个 NASA / PDS 实测 3D 小行星形状网格（`.glb`）**：
  - `(4) Vesta 灶神星`、`(216) Kleopatra 艳后星`（狗骨头）、`(433) Eros 爱神星`（花生状）、`(4179) Toutatis 图塔蒂斯`、`(25143) Itokawa 丝川`（海獭形）、`(101955) Bennu 贝努`（陀螺形）。
  - 内置轻量 glTF 2.0 `.glb` 解析器，零额外 CDN 依赖；聚焦任意天体时自动切入 **3/4 顺光黄金视角**。
- **4K NASA / SVS 贴图与进阶着色器**：
  - **地球（4K 五件套 + 极光）**：Blue Marble 昼面 + Black Marble 真实城市夜光 + MODIS 动态云层与**地表云影偏移** + 2K 地形法线 + 海洋高光蒙版 + 晨昏线暖橙瑞利散射 + **双极动态极光椭圆**。
  - **月球（4K）**：NASA SVS 4720 CGI Moon Kit（LRO 实拍色图 + LOLA 激光测高生成的 4K 法线图）。
  - **火星（4K + 2K 法线）、冥王星（2K New Horizons）、金星超自转云层、木星/土星真实极扁率与 Cassini 环纹/环缝/球面投影环影、天王星多带冰环、太阳真实光球混合动态 GLSL 等离子与光学眩光**。
  - **银河天球（4K）**：NASA SVS 4851 Deep Star Maps 2020，严格对齐 J2000 坐标系与 20 个星座连线。
- **20 个真实 J2000 星座连线（可点击科普）**：
  - 包含黄道十二星座与 8 个经典亮星座；所有 31 颗天体与 20 个星座均附带**英文/拉丁学名、天文符号、IAU 缩写、代表亮星与中文天文小科普**；左侧导航支持按 `全部 / 行星 / 矮行星 / 小行星 / 彗星` 快速筛选。
- **Homepage / 嵌入式多模式（URL 参数）**：
  - 默认：`index.html` — 完整交互界面，渐进加载高清贴图与 6 个 `.glb` 模型（`~12.2 MB`）。
  - 壁纸背景模式：`index.html?mode=bg` — 隐藏全部 UI 与标签，缓慢自动环绕镜头，自动限帧至约 `30 fps` 并切换 `textures/bg/` 轻量贴图省显存。
  - 卡片嵌入模式：`index.html?mode=embed` — 仅保留左上角迷你状态条（实时时钟、比例切换、`全屏打开` 链接）。
  - 全模式内置 `visibilitychange` 检测，切至后台自动暂停渲染。

## 操作说明

| 操作 | 功能 |
| --- | --- |
| 鼠标左键拖拽 / 单指拖动 | 围绕目标旋转视角（带阻尼平滑） |
| 鼠标右键拖拽 / `Shift` + 左键拖拽 | 平移视角 |
| 滚轮 / 双指捏合 | 指数缩放视角 |
| 左侧分类筛选 / 点击导航或 3D 标签 | 自动以 3/4 顺光角度飞越并跟踪目标，高亮其轨道 |
| 点击任意星座标签 | 在右侧面板查看 IAU 学名、最佳观测季与天文小科普 |
| `Space` | 播放 / 暂停时间演化 |
| `R` | 回到真实此刻（实时 `1×`） |
| `C` | 显示 / 隐藏 20 个星座连线与标签 |
| `0` / `1`–`8` / `9` | 聚焦太阳 / 水星–海王星 / 冥王星 |
| `H` | 隐藏 / 显示 UI 界面 |

## 目录结构

```text
solar-system-3d/
├── index.html          # 主应用（HTML + CSS + JS + GLSL + 历算/星表引擎 + 内置 GLB 解析器）
├── textures/           # 4K/2K/1K WebP 行星、月球、太阳、冥王星、矮行星与 J2000 银河贴图
│   └── bg/             # ?mode=bg 壁纸模式专用轻量 WebP 贴图
├── models/             # 6 个 NASA/PDS 实测单件小行星 3D 形状模型 (.glb)
├── README.md           # 项目说明与素材致谢
├── LICENSE             # MIT 开源协议
└── .gitignore          # 常规忽略规则
```

## 快速使用

- **完整高清模式（推荐）**：用任意静态 HTTP 服务器托管本目录后打开（例如 `python -m http.server 8000`，访问 `http://localhost:8000`），即可自动渐进加载 `textures/` 与 `models/`。
- **直接双击打开**：直接用浏览器打开 `file://.../index.html` 也可运行，将自动使用内置程序化纹理兜底（需联网加载 Three.js CDN，内置 `jsDelivr` / `cdnjs` / `unpkg` 自动回退）。
- **静态部署**：无需构建，可直接部署至 GitHub Pages、Cloudflare Pages、Nginx 或 Homepage（如挂载至 `/app/public/solar` 并配合 `?mode=bg` / `?mode=embed`）。

## 素材来源与版权致谢（Credits & Data Sources）

- **NASA Scientific Visualization Studio (SVS)** — *Public Domain*
  - [CGI Moon Kit (#4720)](https://svs.gsfc.nasa.gov/4720/)：LRO 4K 月球色图与 LOLA 激光测高地形法线数据。
  - [Deep Star Maps 2020 (#4851)](https://svs.gsfc.nasa.gov/4851/)：ICRF/J2000 真实全天银河星图。
- **NASA / JHUAPL / SwRI (New Horizons)** — *Public Domain*
  - [Pluto Global Color Map](https://science.nasa.gov/resource/pluto-global-color-map/)：新视野号冥王星全球拼接色图。
- **NASA 3D Resources & NASA PDS Small Bodies Node** — *Public Domain*
  - [nasa/NASA-3D-Resources](https://github.com/nasa/NASA-3D-Resources)：Vesta、Kleopatra、Toutatis、Bennu 实测形状模型。
  - Gaskell Shape Models（经由 NASA PDS / [3d-asteroids.space](https://3d-asteroids.space/) 归档整理）：433 Eros 与 25143 Itokawa 完整单件实测形状模型。
- **NASA JPL** — 轨道历算数据来自 Standish Table 1 (J2000) 与 Small-Body Database (SBDB) API。
- **Solar System Scope Textures** — *CC BY 4.0*
  - [solarsystemscope.com/textures](https://www.solarsystemscope.com/textures/)：基于 NASA Visible Earth / Magellan / Cassini / Voyager 数据衍生的地球昼夜/云层/法线/海洋高光及行星与矮行星等距柱状贴图。

## 开源协议（License）

项目源代码基于 [MIT License](./LICENSE) 开源；引用的第三方影像与 3D 模型资产分别遵循上述 Public Domain / CC BY 4.0 许可。
