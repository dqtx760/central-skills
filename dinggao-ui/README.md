<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

# Dinggao — Finalized UI & 60fps Motion Components

**AI only drafts. Designers finalize.**

[![Live Playground](https://img.shields.io/badge/Live_Playground-dinggao.design-111111?style=flat-square)](https://dinggao.design/?utm_source=github&utm_medium=readme)
[![Finals](https://img.shields.io/badge/Curated_Finals-126_(12_Free_MIT_%2B_114_Pro)-0284c7?style=flat-square)](https://dinggao.design/library?utm_source=github&utm_medium=readme)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0_KB_(Single_HTML)-111111?style=flat-square)](#why-dinggao)
[![License: MIT](https://img.shields.io/badge/Open--Source_Tier-MIT-111111?style=flat-square)](./LICENSE)

12 open-source, zero-dependency single-file HTML UI and WebGL2 motion finals curated by [Vane](https://x.com/VaneAILab). Built with monochrome studio surfaces, restrained cold-blue optics, and deterministic 60fps physics — ready to run directly in the browser or paste into **Gemini Canvas**, **Grok Build (ex-Cursor)**, **Claude Code**, and **Codex** for faithful reproduction.

[![Dinggao Cover](./assets/cover.png)](https://dinggao.design/?utm_source=github&utm_medium=readme)

<p align="center">
  <a href="https://dinggao.design/?utm_source=github&utm_medium=readme"><strong>Live Gallery &amp; Workbench</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://dinggao.design/library?utm_source=github&utm_medium=readme">Browse All 126 Finals</a>
  &nbsp;&middot;&nbsp;
  <a href="https://dinggao.design/liquid-glass?utm_source=github&utm_medium=readme">WebGL2 Liquid Glass Guide</a>
  &nbsp;&middot;&nbsp;
  <a href="https://dev.to/vaneailab/why-css-backdrop-filter-cant-do-real-apple-liquid-glass-and-how-to-build-it-in-one-60fps-webgl2-572p">Shader Deep-Dive</a>
  &nbsp;&middot;&nbsp;
  <a href="https://x.com/VaneAILab">X (@VaneAILab)</a>
</p>

---

## Why Dinggao

Most AI-generated interfaces drift toward generic templates, heavy purple gradients, and sluggish transitions. Dinggao takes the opposite approach:

- **Single-file, zero runtime dependencies**: Every component is a self-contained HTML file (~12–22 KB) using native WebGL2 (`#version 300 es`) and Canvas 2D. Double-click `index.html` to run locally at locked 60fps.
- **Built for AI coding workflows**: Paste any `index.html` (or one-click **AI Rebuild Pack** from the workbench) into **Gemini Canvas**, **Grok Build (formerly Cursor)**, **Claude Code**, **Codex**, or **Antigravity** to port exact spring curves, optical refraction, and layout proportions into React, Vue, Next.js, or Tailwind.
- **Monochrome & cold-blue restraint**: Alternating light (`#FFFFFF`) and dark (`#050608`) studio surfaces accented only with calibrated ice-blue optical highlights (`#38BDF8 → #2563EB`).
- **Interactive by default**: Every piece responds immediately to pointer and touch input, then settles cleanly back into its seamless deterministic loop.

---

## The 12 Open-Source Components (MIT)

These 12 components are the complete free MIT collection from [dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme) (out of **126 total finalized pieces**, with **114 Pro pieces** and weekly drops on the site).

<table>
<tr>
<td width="50%" valign="top">
<a href="./components/01-liquid-dock">
<img src="./components/01-liquid-dock/preview.gif" alt="WebGL2 Liquid Glass Floating Dock" width="100%" />
</a>
<br />
<strong>01. <a href="./components/01-liquid-dock">Liquid Glass Floating Dock</a></strong><br />
<sub>WebGL2 convex SDF refraction across monochrome dock icons.</sub><br />
<a href="./components/01-liquid-dock/index.html">Source</a> &middot;
<a href="./components/01-liquid-dock/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-liquid-dock?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
<td width="50%" valign="top">
<a href="./components/02-specular-command">
<img src="./components/02-specular-command/preview.gif" alt="Optical Specular-Beam Command Bar" width="100%" />
</a>
<br />
<strong>02. <a href="./components/02-specular-command">Optical Specular-Beam Command Bar</a></strong><br />
<sub>Dark studio command bar with specular edge-beam illumination.</sub><br />
<a href="./components/02-specular-command/index.html">Source</a> &middot;
<a href="./components/02-specular-command/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-specular-command?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./components/03-segmented-capsule">
<img src="./components/03-segmented-capsule/preview.gif" alt="WebGL2 Liquid Glass Segmented Capsule" width="100%" />
</a>
<br />
<strong>03. <a href="./components/03-segmented-capsule">Liquid Glass Segmented Capsule</a></strong><br />
<sub>WebGL2 segmented control with RGB chromatic dispersion (1.12/1.00/0.88).</sub><br />
<a href="./components/03-segmented-capsule/index.html">Source</a> &middot;
<a href="./components/03-segmented-capsule/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-segmented-capsule?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
<td width="50%" valign="top">
<a href="./components/04-damped-dial">
<img src="./components/04-damped-dial/preview.gif" alt="Precision Damped Dial" width="100%" />
</a>
<br />
<strong>04. <a href="./components/04-damped-dial">Precision Damped Dial</a></strong><br />
<sub>270-degree instrument dial with 60 radial ticks and rotational damping.</sub><br />
<a href="./components/04-damped-dial/index.html">Source</a> &middot;
<a href="./components/04-damped-dial/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-damped-dial?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./components/05-liquid-magnifier">
<img src="./components/05-liquid-magnifier/preview.gif" alt="WebGL2 Liquid Glass Orbital Magnifier" width="100%" />
</a>
<br />
<strong>05. <a href="./components/05-liquid-magnifier">Liquid Glass Orbital Magnifier</a></strong><br />
<sub>Draggable WebGL2 spherical glass lens with edge refraction over typography.</sub><br />
<a href="./components/05-liquid-magnifier/index.html">Source</a> &middot;
<a href="./components/05-liquid-magnifier/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-liquid-magnifier?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
<td width="50%" valign="top">
<a href="./components/06-dynamic-island">
<img src="./components/06-dynamic-island/preview.gif" alt="WebGL2 Dynamic Island Liquid Morph" width="100%" />
</a>
<br />
<strong>06. <a href="./components/06-dynamic-island">Dynamic Island Liquid Morph</a></strong><br />
<sub>WebGL2 smooth-min metaball fusion layered with Canvas 2D equalizer UI.</sub><br />
<a href="./components/06-dynamic-island/index.html">Source</a> &middot;
<a href="./components/06-dynamic-island/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-dynamic-island?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./components/07-dual-droplet">
<img src="./components/07-dual-droplet/preview.gif" alt="WebGL2 Dual-Droplet Optical SDF Lens" width="100%" />
</a>
<br />
<strong>07. <a href="./components/07-dual-droplet">Dual-Droplet Optical SDF Lens</a></strong><br />
<sub>Two optical glass droplets fusing via smooth-min SDF over crisp type.</sub><br />
<a href="./components/07-dual-droplet/index.html">Source</a> &middot;
<a href="./components/07-dual-droplet/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-dual-droplet?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
<td width="50%" valign="top">
<a href="./components/08-vernier-scrubber">
<img src="./components/08-vernier-scrubber/preview.gif" alt="Precision Magnetic Vernier Scrubber" width="100%" />
</a>
<br />
<strong>08. <a href="./components/08-vernier-scrubber">Magnetic Vernier Scrubber</a></strong><br />
<sub>Camera-dial vernier scrubber with magnetic tick damping and tabular numerals.</sub><br />
<a href="./components/08-vernier-scrubber/index.html">Source</a> &middot;
<a href="./components/08-vernier-scrubber/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-vernier-scrubber?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./components/09-fluid-toggle">
<img src="./components/09-fluid-toggle/preview.gif" alt="WebGL2 Liquid Glass Fluid Toggle" width="100%" />
</a>
<br />
<strong>09. <a href="./components/09-fluid-toggle">Liquid Glass Fluid Toggle</a></strong><br />
<sub>Velocity-stretched liquid glass switch with tactile optical highlights.</sub><br />
<a href="./components/09-fluid-toggle/index.html">Source</a> &middot;
<a href="./components/09-fluid-toggle/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-fluid-toggle?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
<td width="50%" valign="top">
<a href="./components/10-gyro-resonator">
<img src="./components/10-gyro-resonator/preview.gif" alt="3D Gyroscopic Optical Resonator" width="100%" />
</a>
<br />
<strong>10. <a href="./components/10-gyro-resonator">3D Gyroscopic Optical Resonator</a></strong><br />
<sub>Canvas 3D perspective triple-axis gyroscope with depth-sorted rings.</sub><br />
<a href="./components/10-gyro-resonator/index.html">Source</a> &middot;
<a href="./components/10-gyro-resonator/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-gyro-resonator?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./components/11-liquid-pill">
<img src="./components/11-liquid-pill/preview.gif" alt="WebGL2 Liquid Glass Morphing Action Pill" width="100%" />
</a>
<br />
<strong>11. <a href="./components/11-liquid-pill">Liquid Glass Morphing Action Pill</a></strong><br />
<sub>WebGL2 morphing action capsule with smooth SDF fusion and spring overshoot.</sub><br />
<a href="./components/11-liquid-pill/index.html">Source</a> &middot;
<a href="./components/11-liquid-pill/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-liquid-pill?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
<td width="50%" valign="top">
<a href="./components/12-harmonic-wave">
<img src="./components/12-harmonic-wave/preview.gif" alt="3D Harmonic Micro-Dot Wave Field" width="100%" />
</a>
<br />
<strong>12. <a href="./components/12-harmonic-wave">3D Harmonic Micro-Dot Wave Field</a></strong><br />
<sub>Perspective-projected 3D dot matrix with harmonic pointer ripples.</sub><br />
<a href="./components/12-harmonic-wave/index.html">Source</a> &middot;
<a href="./components/12-harmonic-wave/README.md">Notes</a> &middot;
<a href="https://dinggao.design/design/motion-harmonic-wave?utm_source=github&utm_medium=readme">Live Workbench</a>
</td>
</tr>
</table>

---

## Using with Gemini, Grok Build (ex-Cursor) & Claude Code

1. Open any component folder and copy `index.html` — or click **Copy Prompt + Tuned Source** inside the [Dinggao Workbench](https://dinggao.design/library?utm_source=github&utm_medium=readme).
2. Press `Cmd+V` into **Gemini Canvas**, **Grok Build (formerly Cursor)**, **Claude Code**, **Codex**, or **Antigravity** with one sentence:

```text
Adapt this finalized single-file HTML component into a reusable React + Tailwind
component for my project. Preserve the exact layout proportions, monochrome and
cold-blue palette, spring/damping curves, and 60fps pointer interaction. Do not add
extra neon gradients or unrequested styling.
```

Want to inspect the WebGL2 SDF refraction shader math behind the Liquid Glass components? Read our breakdown on [dinggao.design/liquid-glass](https://dinggao.design/liquid-glass?utm_source=github&utm_medium=readme) or [Dev.to](https://dev.to/vaneailab/why-css-backdrop-filter-cant-do-real-apple-liquid-glass-and-how-to-build-it-in-one-60fps-webgl2-572p).

---

## Repository Structure

```text
.
├── assets/
│   └── cover.png
├── components/
│   ├── 01-liquid-dock/
│   │   ├── index.html   # Zero-dependency single-file source
│   │   ├── preview.gif  # Looping motion preview
│   │   └── README.md    # Brief English & Chinese notes
│   ├── 02-specular-command/
│   ├── ...
│   └── 12-harmonic-wave/
├── LICENSE              # MIT (12 free components only)
├── README.md            # English (primary)
└── README.zh-CN.md      # Simplified Chinese
```

---

## Full Library on dinggao.design

Dinggao currently hosts **126 curated finals** across 20+ motion and UI series, updated weekly:

- **12 Free Finals (MIT)** — Open-sourced in this repository and available on [dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme) with no login required.
- **114 Pro Finals** — Interactive live previews are free to play with in the browser. Pro unlocks single-file HTML source, structured AI Rebuild Packs, typography/motion design notes, matching image-gen prompts, and all weekly drops (`$9/mo` — `$4.9` first month with code `FIRST5`, `$39/yr`, or `$49` Founding Lifetime for the first 100 seats).

---

## License & Scope

Released under the [MIT License](./LICENSE).

**Important scope note:** This MIT License applies **only to the 12 free components included in this repository**. The 114+ Pro components and weekly drops on [dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme) are commercial works covered by a separate commercial license and are not part of this open-source release.

---

## Author

Curated by **Vane** — commercial visual designer with 7 years of experience in UI, motion, and brand systems.

- Website: [dinggao.design](https://dinggao.design/?utm_source=github&utm_medium=readme)
- Liquid Glass Guide: [dinggao.design/liquid-glass](https://dinggao.design/liquid-glass?utm_source=github&utm_medium=readme)
- X: [@VaneAILab](https://x.com/VaneAILab)
- GitHub: [VaneAi888](https://github.com/VaneAi888)
- Related open-source project: [vane-gpt-image-skills](https://github.com/VaneAi888/vane-gpt-image-skills)
