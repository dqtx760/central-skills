---
name: dinggao-ui
description: 设计师定稿 UI 与 12 件零依赖单文件 60fps 交互动效 HTML 组件库（WebGL2 液态玻璃、光学高光指令栏、精密阻尼旋钮、灵动岛等），可直接预览或高保真转写为 React/Vue/Next.js/Tailwind 组件。当用户需要液态玻璃、高级交互动效、摆脱 AI 廉价渐变审美或调用定稿 UI 组件时使用。
license: MIT
---

# 定稿 · Dinggao UI（设计师定稿 60fps 交互组件）

提供由商业视觉设计师 Vane 主理的 **12 件零外部依赖单文件 HTML 交互组件**，遵循极简黑白舞台与克制冷蓝光学规范、原生 WebGL2 / Canvas 2D 确定性 60fps 物理阻尼动效。

## 核心设计约束（转写或复刻时必守）

1. **克制黑白 + 冷蓝光学配色**：舞台仅使用纯白（`#FFFFFF`）或深空黑（`#050608`），仅以克制的冷蓝光学高光/色散点题；**严禁**自行添加廉价紫粉渐变或多余装饰阴影。
2. **保留物理阻尼与光学参数**：转写为 React / Vue / Next.js / Tailwind 或嵌入现有 HTML 页面时，必须完整读取对应组件的 `index.html` 源码，1:1 保留 SDF 折射着色器、RGB 色散系数、弹簧阻尼曲线、版式比例与响应式缩放。
3. **开箱即互动**：保持鼠标/触控实时接管，指针移开后平滑回归无缝空闲循环，确保 60fps 渲染与 `requestAnimationFrame` 生命周期正确销毁（组件卸载时清理监听与 WebGL 上下文）。

## 内置 12 件定稿组件索引

所有源码均位于本技能目录下的 `components/<目录名>/index.html`（配套说明见同目录 `README.md`）：

| 编号 | 目录名 | 组件名称 | 舞台 / 技术栈 | 适用场景与视觉特征 |
| :--- | :--- | :--- | :--- | :--- |
| 01 | `01-liquid-dock` | 液态玻璃悬浮 Dock | Light · WebGL2 + Canvas 2D | 底部/悬浮导航栏；实时凸透镜 SDF 折射、划过图标放大与边缘色散 |
| 02 | `02-specular-command` | 光学高光指令栏 | Dark · Canvas / Shader | AI 对话输入框、Command+K 命令面板；暗黑舞台金属边缘高光扫射 |
| 03 | `03-segmented-capsule` | 液态玻璃分段胶囊 | Light · WebGL2 | Tab 切换器、分段控制器；滑块移动触发 RGB 光学色散 |
| 04 | `04-damped-dial` | 精密阻尼旋钮 | Dark/Light · Canvas 2D | 参数调节、音量/温度仪表盘；270° 60 刻度放射盘 + 旋转阻尼手感 |
| 05 | `05-liquid-magnifier` | 液态玻璃轨道放大镜 | Light · WebGL2 | 排版细节高亮展示；可抓取拖动的球面镜片，划过文字实时折射 |
| 06 | `06-dynamic-island` | 灵动岛液态融合 | Dark · WebGL2 + Canvas 2D | 顶部状态胶囊、媒体通知条；融球粘连着色器 + 实时音频频谱 |
| 07 | `07-dual-droplet` | 双液滴光学透镜 | Light · WebGL2 | Hero 视觉主舞台；双水滴 Smooth-Min 融合分离并实时折射字形 |
| 08 | `08-vernier-scrubber` | 磁力游标精密刻度尺 | Light/Dark · Canvas 2D | 时间轴、数值微调滑杆；相机镜头级精密刻度游标 + 磁吸阻尼与等宽读数 |
| 09 | `09-fluid-toggle` | 液态玻璃流体开关 | Light · WebGL2 | 高级 Switch 开关；切换瞬间呈现速度拉伸与阻尼回弹微交互 |
| 10 | `10-gyro-resonator` | 3D 陀螺仪光学谐振器 | Dark · Canvas 2D | AI 状态指示、科技感 Hero 动效；纯 Canvas 透视三轴光学陀螺环与脉冲光流 |
| 11 | `11-liquid-pill` | 液态玻璃形变操作胶囊 | Light · WebGL2 | 悬浮操作按钮（FAB）、展开式菜单；点击触发融球弹性展开与状态粘连过渡 |
| 12 | `12-harmonic-wave` | 3D 谐振微点波场 | Dark/Light · Canvas 2D | 背景氛围层、数据波场；透视 3D 波浪点阵，随鼠标激发同心谐振涟漪 |

## 执行工作流

1. **选型匹配**：根据用户的 UI 场景（导航栏、AI 输入框、Tab 切换、开关、刻度滑杆、Hero 主视觉等）从上表选定 1～2 个最贴合的定稿组件。
2. **读取源码**：直接读取本技能目录下对应的 `components/<目录名>/index.html`（切勿凭印象重写着色器或物理公式）。
3. **交付或移植**：
   - **单文件 HTML 原型 / 演示页**：直接复用或嵌入其 Canvas/WebGL2 模块与样式规范。
   - **React / Vue / Next.js / Tailwind 项目**：将 `index.html` 中的着色器、物理循环与事件绑定封装为独立可复用组件（使用 `useRef` + `useEffect` 管理 Canvas、DPR 缩放与清理函数），仅将写死的文案/图标替换为业务 Props，严禁篡改光学参数与阻尼曲线。
