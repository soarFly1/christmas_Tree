# 🎄 3D 交互式手势圣诞树 (Interactive 3D Gesture Christmas Tree)

一个基于 **Three.js** 与 **MediaPipe Hand Landmarker** 打造的纯前端 3D 交互式圣诞树网页应用。无需构建工具，打开浏览器即可通过摄像头手势实时控制 3D 圣诞树的形态变化、旋转视角、聚焦照片记忆、燃放烟花，以及触发树顶小熊维尼送信彩蛋。

## ✨ 核心特性

- **电影级 3D 视觉表现**
  - 由 **1,500** 个 3D 装饰粒子（松绿与鎏金礼盒、金红珠光球、多款螺旋彩条拐杖糖）组成的螺旋锥形圣诞树。
  - 内置 **2,500** 颗金色氛围星尘、**380** 片六角飘雪、夜空金色流星与多彩粒子烟花系统。
  - 采用 Three.js `EffectComposer` + `UnrealBloomPass` 辉光后处理及 `RoomEnvironment` 物理环境反射。
  - 树顶定制 3D 小熊维尼（Winnie the Pooh）造型，内置隐藏红金信封与展开信件动画彩蛋。
- **AI 实时手势交互**
  - 基于 `@mediapipe/tasks-vision` 支持单手与双手实时关键点检测。
  - 内置本地 `hand_landmarker.task` 模型文件（加载失败时自动回退至云端模型），支持 **GPU / CPU** 推理后端一键切换。
  - 右侧 `GESTURE HUD` 面板实时显示摄像头预览、手部骨架连线、当前识别状态与模式切换。
- **3D 鎏金照片墙（Memories）**
  - 支持通过页面底部 `ADD MEMORIES` 按钮实时批量上传照片，自动按原图比例生成双面鎏金相框并悬挂于树身外圈。
  - 支持自动加载 `photos/` 目录中的内置照片（兼容 `photos/manifest.json`、GitHub Pages API 自动扫描与本地 HTTP 目录扫描）。
- **零构建纯原生架构**
  - 单文件 HTML + ES Modules（Import Map），无任何打包或安装依赖步骤，可直接部署到 GitHub Pages 或任意静态托管平台。

## 🖐️ 手势与交互指南

### 摄像头手势控制

| 手势 | 识别标识 | 交互效果 |
| :--- | :--- | :--- |
| ✊ **握拳** | `FIST` | 聚合成经典 3D 圣诞树形态（`TREE`） |
| 🖐️ **张开手掌** | `OPEN_HAND` | 圣诞树粒子散落漂浮至球形星空（`SCATTER`） |
| 🤏 **捏合 / 👌 OK** | `PINCH` | 按手掌指向抓图放大（带冷却避重），松开再捏可直接切下一张（`FOCUS`） |
| ✌️ **剪刀手** | `PEACE` | 持续在树顶维尼周围燃放绚丽烟花（`FIREWORK`） |
| 🫶 **双手比心** | `TWO_HAND_HEART` | 触发彩蛋：树顶小熊维尼跃至镜头前，打开红金信封展开祝福信件 |
| 👋 **移动手掌** | `ROTATE` | 随手掌位置实时旋转圣诞树视角（未检测到手时自动缓慢旋转） |

> 💡 **无摄像头也可完整体验**：右侧 `GESTURE HUD` 面板中的所有模式与特效按钮均支持鼠标直接点击；点击 3D 树顶的小熊维尼同样可以触发送信彩蛋。

### 键盘快捷键

| 按键 | 功能 |
| :--- | :--- |
| `1` | 切换至圣诞树模式（`TREE`） |
| `2` | 切换至散落模式（`SCATTER`） |
| `3` | 切换至照片聚焦模式（`FOCUS`） |
| `4` | 燃放一次烟花 |
| `5` | 触发 / 收起维尼送信彩蛋 |
| `H` | 隐藏 / 显示界面 UI 控件 |
| `F` | 进入 / 退出沉浸式全屏 |
| `Esc` | 收起维尼信件 |

## 🚀 快速开始

由于浏览器安全策略限制，开启摄像头（`getUserMedia`）以及通过 `fetch` 加载本地模型与照片需要运行在 `http://localhost` 或 `HTTPS` 环境下，**请勿直接双击 `index.html`（`file://` 协议）打开**。

### 方式一：本地启动（推荐）

克隆仓库并在项目根目录启动任意本地静态服务器：

```bash
git clone https://github.com/soarFly1/christmas_Tree.git
cd christmas_Tree

# 使用 Python 3 启动本地服务
python3 -m http.server 8000
```

在浏览器中访问：`http://localhost:8000` 并允许摄像头权限即可体验。

> 也可以使用 Node.js：`npx serve .` 或 VS Code 的 **Live Server** 插件启动。

### 方式二：GitHub Pages 在线部署

项目根目录已包含 `index.html` 与 `.nojekyll` 文件，可直接在 GitHub 仓库的 **Settings → Pages** 中选择 `main` 分支根目录一键发布。

## 🖼️ 自定义照片与祝福信件

### 添加默认照片墙

将图片（支持 `.jpg` / `.jpeg` / `.png` / `.webp` / `.gif` / `.bmp` / `.avif`）放入 `photos/` 目录即可：

- **本地开发（如 `python3 -m http.server`）**：页面会自动扫描 `./photos/` 目录下的图片。
- **GitHub Pages**：页面会自动通过 GitHub Contents API 发现 `photos/` 文件夹中的图片。
- **其他静态托管平台**：将文件名写入 `photos/manifest.json` 数组中，例如：
  ```json
  [
    "photo1.jpg",
    "photo2.png"
  ]
  ```

也可以在页面打开后，直接点击底部的 **`ADD MEMORIES`** 按钮临时上传本地照片（纯浏览器本地读取，不会上传到任何服务器）。

### 自定义信件祝福语

如需修改小熊维尼展开的信件文案，在 `index.html` 中找到 `createLoveLetterTexture()` 函数并修改其中的文字内容即可。

## 📁 项目结构

```text
.
├── index.html              # 主入口文件（完整 3D 场景、着色材质、UI 与手势识别逻辑）
├── 圣诞树.html             # 同版本中文命名备份文件
├── hand_landmarker.task    # MediaPipe 手部 21 关键点检测模型文件（离线优先加载）
├── photos/                 # 照片墙内置图片目录
│   └── manifest.json       # 静态托管用照片清单文件
├── .nojekyll               # 禁用 GitHub Pages Jekyll 处理，保证静态资源原样部署
└── README.md               # 项目说明文档
```

## 🛠️ 技术栈

- **[Three.js (v0.160.0)](https://threejs.org/)**：WebGL 3D 渲染、物理材质（`MeshPhysicalMaterial`）、粒子系统与辉光后处理（`UnrealBloomPass`）
- **[MediaPipe Tasks Vision (v0.10.3)](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)**：浏览器端实时双手 21 点骨骼追踪
- **HTML5 Canvas & ES Modules**：程序化材质绘制（拐杖糖条纹、默认贺卡、祝福信纸）与原生模块化加载

## ❓ 常见问题

1. **摄像头无法开启？**
   请确保通过 `http://localhost` 或 `HTTPS` 地址访问页面，并检查浏览器及系统设置中是否已授予摄像头权限。
2. **手势识别初始化失败或画面卡顿？**
   点击右侧 `GESTURE HUD` 面板中的 **「切换 CPU / 切换 GPU」** 按钮即可切换 MediaPipe 推理模式。
3. **首次加载较慢？**
   Three.js 模块与 MediaPipe WASM 运行时通过 `jsDelivr` CDN 加载，请确保网络可正常访问 `cdn.jsdelivr.net`。
