<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

# 定稿 · Dinggao — 设计师定稿 UI 与 60fps 交互动效组件

**AI only drafts. Designers finalize.**（AI 做的只是草稿，这里给你设计师定稿。）

本仓库开源了由商业视觉设计师 [Vane](https://x.com/VaneAILab) 主理的 **12 件免费单文件 HTML 交互组件**。全部作品遵循极简黑白与克制冷蓝光学规范、原生 60fps 确定性物理动效、零外部运行时依赖——双击浏览器即可满帧运行，也可以直接粘贴给 Grok Build（原 Cursor）、Gemini、Claude Code、Codex 等 AI 编程工具高还原度融入项目。

[![Dinggao Cover](./assets/cover.png)](https://dinggao.design/?utm_source=github&utm_medium=readme)

<p align="center">
  <a href="https://dinggao.design/?utm_source=github&utm_medium=readme">在线画廊与分屏工作台</a>
  &nbsp;&middot;&nbsp;
  <a href="https://dinggao.design/library?utm_source=github&utm_medium=readme">浏览全部 126 件定稿</a>
  &nbsp;&middot;&nbsp;
  <a href="https://dinggao.design/liquid-glass?utm_source=github&utm_medium=readme">WebGL2 液态玻璃指南</a>
  &nbsp;&middot;&nbsp;
  <a href="https://x.com/VaneAILab">X (@VaneAILab)</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/VaneAi888">GitHub (VaneAi888)</a>
</p>

---

## 为什么做定稿

多数 AI 直接生成的页面容易滑向千篇一律的紫粉渐变与廉价过渡动画。定稿希望提供一套干净、克制、可直接交付的视觉与交互参考：

- **单文件、零依赖**：全部组件均基于原生 WebGL2 与 Canvas 2D 编写，不依赖第三方动画库，双击 `index.html` 即可在浏览器中 60fps 运行。
- **为 AI 编程工作流而生**：将任意 `index.html` 直接喂给 Grok Build（原 Cursor）、Gemini、Claude Code、Codex、Windsurf 或 v0，即可保留精准的物理阻尼曲线、折射光学细节与版式比例，快速转写为 React / Vue / Next.js / Tailwind 组件。
- **黑白与冷蓝克制审美**：纯白（`#FFFFFF`）与深空黑（`#050608`）画廊舞台交替，仅以克制的冷蓝光学高光点题。
- **开箱即互动**：所有作品均支持鼠标/触控实时接管，移开指针后平滑回归无缝循环。

---

## 本次开源的 12 件免费组件

以下 12 件为 [dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme) 当前全部免费定稿（官网共收录 126 件定稿，其余 114 件为 Pro 作品，每周持续上新）。

<table>
<tr>
<td width="50%" valign="top">
  <a href="./components/01-liquid-dock">
    <img src="./components/01-liquid-dock/preview.gif" alt="液态玻璃悬浮 Dock" width="100%" />
  </a>
  <br />
  <strong>01. <a href="./components/01-liquid-dock">液态玻璃悬浮 Dock</a></strong><br />
  <sub>WebGL2 实时凸透镜 SDF 折射，鼠标划过图标触发放大与边缘色散。</sub><br />
  <a href="./components/01-liquid-dock/index.html">源码</a> &middot;
  <a href="./components/01-liquid-dock/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-liquid-dock?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
<td width="50%" valign="top">
  <a href="./components/02-specular-command">
    <img src="./components/02-specular-command/preview.gif" alt="光学高光指令栏" width="100%" />
  </a>
  <br />
  <strong>02. <a href="./components/02-specular-command">光学高光指令栏</a></strong><br />
  <sub>暗黑舞台金属边缘高光扫射，适配 AI 对话输入框与命令面板。</sub><br />
  <a href="./components/02-specular-command/index.html">源码</a> &middot;
  <a href="./components/02-specular-command/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-specular-command?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="./components/03-segmented-capsule">
    <img src="./components/03-segmented-capsule/preview.gif" alt="液态玻璃分段胶囊" width="100%" />
  </a>
  <br />
  <strong>03. <a href="./components/03-segmented-capsule">液态玻璃分段胶囊</a></strong><br />
  <sub>WebGL2 凸透镜分段控制器，滑块移动触发 RGB 1.12/1.00/0.88 光学色散。</sub><br />
  <a href="./components/03-segmented-capsule/index.html">源码</a> &middot;
  <a href="./components/03-segmented-capsule/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-segmented-capsule?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
<td width="50%" valign="top">
  <a href="./components/04-damped-dial">
    <img src="./components/04-damped-dial/preview.gif" alt="精密阻尼旋钮" width="100%" />
  </a>
  <br />
  <strong>04. <a href="./components/04-damped-dial">精密阻尼旋钮</a></strong><br />
  <sub>270° 精密仪表盘与 60 根放射刻度，搭配冷蓝弧段与旋转阻尼手感。</sub><br />
  <a href="./components/04-damped-dial/index.html">源码</a> &middot;
  <a href="./components/04-damped-dial/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-damped-dial?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="./components/05-liquid-magnifier">
    <img src="./components/05-liquid-magnifier/preview.gif" alt="液态玻璃轨道放大镜" width="100%" />
  </a>
  <br />
  <strong>05. <a href="./components/05-liquid-magnifier">液态玻璃轨道放大镜</a></strong><br />
  <sub>可抓取拖动的 WebGL2 球面镜片，划过排版文字呈现真实折射与高光。</sub><br />
  <a href="./components/05-liquid-magnifier/index.html">源码</a> &middot;
  <a href="./components/05-liquid-magnifier/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-liquid-magnifier?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
<td width="50%" valign="top">
  <a href="./components/06-dynamic-island">
    <img src="./components/06-dynamic-island/preview.gif" alt="灵动岛液态融合" width="100%" />
  </a>
  <br />
  <strong>06. <a href="./components/06-dynamic-island">灵动岛液态融合</a></strong><br />
  <sub>WebGL2 融球粘连着色器叠加 Canvas 2D 实时音频频谱与卫星环。</sub><br />
  <a href="./components/06-dynamic-island/index.html">源码</a> &middot;
  <a href="./components/06-dynamic-island/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-dynamic-island?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="./components/07-dual-droplet">
    <img src="./components/07-dual-droplet/preview.gif" alt="双液滴光学透镜" width="100%" />
  </a>
  <br />
  <strong>07. <a href="./components/07-dual-droplet">双液滴光学透镜</a></strong><br />
  <sub>两颗水滴在纯白排版上通过 Smooth-Min 融合分离并实时折射字形。</sub><br />
  <a href="./components/07-dual-droplet/index.html">源码</a> &middot;
  <a href="./components/07-dual-droplet/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-dual-droplet?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
<td width="50%" valign="top">
  <a href="./components/08-vernier-scrubber">
    <img src="./components/08-vernier-scrubber/preview.gif" alt="磁力游标精密刻度尺" width="100%" />
  </a>
  <br />
  <strong>08. <a href="./components/08-vernier-scrubber">磁力游标精密刻度尺</a></strong><br />
  <sub>相机镜头级精密刻度游标，带磁吸阻尼反馈与等宽数值读数。</sub><br />
  <a href="./components/08-vernier-scrubber/index.html">源码</a> &middot;
  <a href="./components/08-vernier-scrubber/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-vernier-scrubber?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="./components/09-fluid-toggle">
    <img src="./components/09-fluid-toggle/preview.gif" alt="液态玻璃流体开关" width="100%" />
  </a>
  <br />
  <strong>09. <a href="./components/09-fluid-toggle">液态玻璃流体开关</a></strong><br />
  <sub>玻璃滑块在切换瞬间呈现速度拉伸与阻尼回弹微交互。</sub><br />
  <a href="./components/09-fluid-toggle/index.html">源码</a> &middot;
  <a href="./components/09-fluid-toggle/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-fluid-toggle?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
<td width="50%" valign="top">
  <a href="./components/10-gyro-resonator">
    <img src="./components/10-gyro-resonator/preview.gif" alt="3D 陀螺仪光学谐振器" width="100%" />
  </a>
  <br />
  <strong>10. <a href="./components/10-gyro-resonator">3D 陀螺仪光学谐振器</a></strong><br />
  <sub>纯 Canvas 透视投影驱动的三轴光学陀螺环，支持景深遮挡与脉冲光流。</sub><br />
  <a href="./components/10-gyro-resonator/index.html">源码</a> &middot;
  <a href="./components/10-gyro-resonator/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-gyro-resonator?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="./components/11-liquid-pill">
    <img src="./components/11-liquid-pill/preview.gif" alt="液态玻璃形变操作胶囊" width="100%" />
  </a>
  <br />
  <strong>11. <a href="./components/11-liquid-pill">液态玻璃形变操作胶囊</a></strong><br />
  <sub>WebGL2 融球玻璃胶囊，点击触发弹性展开与状态粘连过渡。</sub><br />
  <a href="./components/11-liquid-pill/index.html">源码</a> &middot;
  <a href="./components/11-liquid-pill/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-liquid-pill?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
<td width="50%" valign="top">
  <a href="./components/12-harmonic-wave">
    <img src="./components/12-harmonic-wave/preview.gif" alt="3D 谐振微点波场" width="100%" />
  </a>
  <br />
  <strong>12. <a href="./components/12-harmonic-wave">3D 谐振微点波场</a></strong><br />
  <sub>纯 Canvas 透视 3D 波浪点阵，随鼠标激发同心谐振涟漪与景深明暗。</sub><br />
  <a href="./components/12-harmonic-wave/index.html">源码</a> &middot;
  <a href="./components/12-harmonic-wave/README.md">说明</a> &middot;
  <a href="https://dinggao.design/design/motion-harmonic-wave?utm_source=github&utm_medium=readme">在线试玩</a>
</td>
</tr>
</table>

---

## 仓库目录结构

```text
.
├── assets/
│   └── cover.png
├── components/
│   ├── 01-liquid-dock/
│   │   ├── index.html     # 单文件零依赖源码
│   │   ├── preview.gif    # 循环动效预览
│   │   └── README.md      # 中英双语简短说明
│   ├── 02-specular-command/
│   ├── 03-segmented-capsule/
│   ├── 04-damped-dial/
│   ├── 05-liquid-magnifier/
│   ├── 06-dynamic-island/
│   ├── 07-dual-droplet/
│   ├── 08-vernier-scrubber/
│   ├── 09-fluid-toggle/
│   ├── 10-gyro-resonator/
│   ├── 11-liquid-pill/
│   └── 12-harmonic-wave/
├── LICENSE                # MIT 协议（仅覆盖本仓库 12 件免费组件）
├── README.md              # 英文主文档
└── README.zh-CN.md        # 简体中文文档
```

---

## 搭配 Grok Build（原 Cursor）、Gemini / Claude Code 等 AI 工具使用

1. 进入任意组件目录，复制 `index.html`（或直接在工程中引用该文件）。
2. 粘贴到 Grok Build（原 Cursor）、Gemini、Claude Code、Codex、Windsurf 或 v0，并附上一段简短指令：

```text
请参照这份单文件 HTML 定稿源码，把它转写为我当前项目中的可复用 React + Tailwind 组件。
完整保留其版式比例、黑白与冷蓝光学配色、物理阻尼曲线以及 60fps 鼠标交互反馈，
不要自行添加多余的渐变或装饰效果。
```

你也可以直接在 [定稿在线工作台](https://dinggao.design/library?utm_source=github&utm_medium=readme) 中实时试玩、切换桌面与手机画框、调整倍速，并一键复制完整的 AI 复刻包。

---

## 关于 dinggao.design 全库

目前 [dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme) 共收录 **126 件定稿作品**，涵盖 18 个动效与界面专题，每周持续上新：

- **12 件免费定稿**：已全部开源在本仓库，官网同样免登录直取。
- **114 件 Pro 定稿**：官网均支持免费在线试玩交互；Pro 会员可解锁全部单文件源码、结构化 AI 复刻包、设计师排版与动效说明、配套生图提示词及后续周更。

---

## 开源协议与范围说明

本仓库采用 [MIT License](./LICENSE)。

**范围说明**：MIT 协议**仅适用于本仓库中包含的这 12 件免费开源组件**。[dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme) 上的 114+ 件 Pro 付费组件及后续周更作品受独立商业授权协议保护，不在本开源协议范围内。

---

## 作者

主理人 **Vane** —— 7 年商业视觉设计师，专注界面视觉、交互动效与品牌体系。

- 官网：[dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme)
- X：[@VaneAILab](https://x.com/VaneAILab)
- GitHub：[VaneAi888](https://github.com/VaneAi888)
- 开源配套生图项目：[vane-gpt-image-skills](https://github.com/VaneAi888/vane-gpt-image-skills)

---

还有更好的 Pro 组件，在 [dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme)，欢迎来试玩。
