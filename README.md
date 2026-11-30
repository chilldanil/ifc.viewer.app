<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.png" />
  <img alt="IFC Viewer — Open, embeddable BIM platform for the browser and desktop" src="docs/assets/hero-light.png" width="100%" />
</picture>

<br />
<br />

[![CI](https://github.com/chilldanil/ifc.viewer.app/actions/workflows/ci.yml/badge.svg)](https://github.com/chilldanil/ifc.viewer.app/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5-1e293b?style=flat-square&logo=typescript&logoColor=60a5fa)
![React](https://img.shields.io/badge/React-18-312e81?style=flat-square&logo=react&logoColor=a5b4fc)
![Three.js](https://img.shields.io/badge/Three.js-r175-0f172a?style=flat-square&logo=three.js&logoColor=white)
![web-ifc](https://img.shields.io/badge/web--ifc-WASM-4f46e5?style=flat-square&logo=webassembly&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-33-1e293b?style=flat-square&logo=electron&logoColor=93c5fd)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](LICENSE)

<br />

[Overview](#overview) · [Capabilities](#capabilities) · [AI Render Studio](#ai-render-studio) · [Library API](#using-it-as-a-library) · [Architecture](#architecture) · [Getting Started](#getting-started) · [Limitations](#limitations)

</div>

---

## Overview

**IFC Viewer** is an open-source BIM platform built on [That Open Components](https://github.com/ThatOpen/engine_components), [Three.js](https://threejs.org), and the [web-ifc](https://github.com/ThatOpen/engine_web-ifc) WebAssembly parser. It bridges the gap between closed commercial coordination suites and low-level rendering toolkits: a complete, extensible application that also ships as a drop-in library.

All IFC parsing, spatial indexing, property editing, and clash triage execute **100% client-side**. One codebase builds into three targets:

| Target | Delivery | Highlights |
| :--- | :--- | :--- |
| **Web App** | Vite SPA | Zero install; drag-and-drop IFC models directly in the browser |
| **Embeddable Library** | npm package `deployable-ifc-viewer` | Mount into any DOM container via `createIFCViewer()` with custom design tokens |
| **Desktop App** | Electron (macOS & Windows) | Native file dialogs, application menus, and OS-encrypted credential storage (`safeStorage`) |

<p align="center">
  <img src="docs/images/shot-overview.png" alt="IFC Viewer workspace showing element properties, 3D BIM viewport, ViewCube, and searchable model tree" width="100%" />
</p>

---

## Capabilities

| Capability | What it does |
| :--- | :--- |
| **Client-side IFC loading** | Drag-and-drop, file dialog, URL, or raw buffer parsed in-browser by `web-ifc` (WASM). Indexed by IFC class, storey, and spatial hierarchy while retaining the original byte buffer for lossless re-export. |
| **3D Navigation & Sectioning** | Orbit, first-person, and plan cameras; ViewCube, minimap, optional secondary viewport, category/element hider, clipping planes, section box, and postproduction edges + ambient occlusion. |
| **Inspection & Semantic Editing** | Searchable spatial model tree with two-way 3D selection; edit attributes, create typed property sets, track per-model change sets, and re-serialize a valid `*_modified.ifc`. |
| **Clash Detection & BCF 3.0** | Sweep-and-prune broad phase over world-space bounding boxes scoped by model or IFC class. Classifies hard & clearance clashes with overlap metrics and exports BCF API 3.0-style JSON viewpoints with `GlobalId` GUIDs and snapshots. |
| **AI Render Studio** | Captures a clean, 1–4× supersampled render plate (gizmos & grid stripped) and routes geometry-preserving architectural concept renders across four hosted Replicate model tiers. |
| **Reproducible `.ifcproj` Bundles** | Single ZIP archive bundling model bytes (unsaved edits baked in), full camera/clipping/visibility/panel state, and generated renders with a versioned manifest for byte-for-byte session restore. |
| **Plugin & Token Extensibility** | Typed `EventBus` (`modelLoaded`, `selectionChanged`), `PluginRegistry` for custom panels & commands, programmatic `ViewerAPI`, and runtime design-token theming. |

<details>
<summary><strong>Ecosystem Positioning Matrix</strong> (breadth comparison against commercial &amp; open tools)</summary>

<br />

| Platform | Web / embeddable | Open source | IFC edit &amp; export | Clash detection | BCF | AI visualization | Reproducible bundle |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **IFC Viewer** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Commercial suites *(Navisworks, Solibri, Trimble Connect)* | Partial | No | Partial | Yes | Yes | No | Partial |
| Free desktop viewers *(BIMvision, usBIM.viewer+)* | No | No | Partial | Partial | Yes | No | No |
| Open toolkits *(Speckle, web-ifc / That Open)* | Yes | Yes | Partial | Partial | Partial | No | Partial |

*Measures breadth, not parity — the clash engine is a fast box-level triage aid, not a mesh-accurate rule checker. See [Limitations](#limitations).*

</details>

---

## AI Render Studio

Turn a live BIM viewport into an architectural concept render without leaving the viewer: capture a clean 1–4× supersampled plate, crop any region, choose a style/time of day, and route to [Replicate](https://replicate.com).

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>1. Shot Setup &amp; Supersampled Render Plate</h4>
      <img src="docs/images/shot-render-studio.png" alt="Render Studio shot controls, model tiers, supersampling, and live plate preview" width="100%" />
    </td>
    <td width="50%" valign="top">
      <h4>2. Geometry-Preserving Concept Render</h4>
      <img src="docs/images/shot-ai-render.png" alt="Photorealistic golden-hour concept render preserving the IFC building geometry" width="100%" />
    </td>
  </tr>
</table>

| Tier | Model | Use case | Est. cost |
| :--- | :--- | :--- | :--- |
| **Fast preview** | GPT Image 2 (low) | Quick framing & lighting checks | ~$0.012 / image |
| **Standard** | Nano Banana 2 | Default architectural visualization | ~$0.067 / image |
| **Premium** | FLUX.2 Max | Highest-fidelity reference-image output | ~$0.10+ / image |
| **Experimental** | FLUX.2 Flex | High-control reference-image output | ~$0.12+ / image |

Provide a Replicate API token (`r8_...`) directly in the Render Studio UI or via `.env` (`cp .env.example .env`). In Electron builds, requests travel over IPC and credentials stay encrypted in OS `safeStorage` — never exposed to the renderer process.

<details>
<summary><strong>Diagram — AI visualization pipeline</strong></summary>
<br />

![AI visualization pipeline](docs/diagrams/05-ai-visualization-pipeline.svg)

</details>

---

## Using It as a Library

```typescript
import { createIFCViewer } from 'deployable-ifc-viewer';
import 'deployable-ifc-viewer/styles';

const viewer = createIFCViewer({
  container: document.getElementById('viewer')!,
  onModelLoaded: (meta) => console.log('Loaded:', meta),
  onObjectSelected: (selection) => console.log('Selected:', selection),
  config: {
    theme: { preset: 'dark' },
    layout: { panels: { aiVisualizer: { enabled: false } } },
  },
  tokens: { colors: { primary: '#6366f1' } },
});

await viewer.loadModelFromUrl('/model.ifc');
```

<details>
<summary><strong><code>ViewerHandle</code> Programmatic API</strong></summary>

<br />

| Method | Description |
| :--- | :--- |
| `loadModelFromUrl(url)` | Load an IFC model from a URL |
| `loadModelFromFile(file)` | Load an IFC model from a browser `File` object |
| `getCameraState()` / `setCameraState(state)` | Read and restore camera position and target |
| `captureScreenshot()` | Capture the active 3D view as a data URL |
| `updateConfig(config)` | Modify layout, panels, and features at runtime |
| `updateTokens(tokens)` | Override color, spacing, and typography tokens at runtime |
| `unmount()` | Cleanly dispose WebGL resources and unmount from the DOM |

</details>

---

## Architecture

Four decoupled layers ensure identical BIM services power the Web SPA, the embeddable npm library, and the Electron desktop shell:

<p align="center">
  <img src="docs/diagrams/01-system-architecture.svg" alt="Component-level system architecture: React UI, shared state and extension layer, framework-agnostic core services, BIM engines, and Electron shell" width="100%" />
</p>

### Design & Sequence Diagrams

<details>
<summary><strong>IFC loading &amp; spatial classification</strong> — file selection through web-ifc WASM to class &amp; storey indexes</summary>
<br />

![IFC loading sequence diagram](docs/diagrams/02-ifc-loading-sequence.svg)

</details>

<details>
<summary><strong>Property editing &amp; lossless IFC export</strong> — change-set tracking and re-serialization</summary>
<br />

![Property editing and export sequence diagram](docs/diagrams/06-property-editing-sequence.svg)

</details>

<details>
<summary><strong>Clash detection algorithm</strong> — scope expansion, sweep-and-prune broad phase, and classification</summary>
<br />

![Clash detection activity diagram](docs/diagrams/03-clash-detection-activity.svg)

</details>

<details>
<summary><strong>Reproducible <code>.ifcproj</code> bundle</strong> — archive layout and save/restore flow</summary>
<br />

![Project bundle structure diagram](docs/diagrams/04-project-bundle-structure.svg)

</details>

<details>
<summary><strong>End-to-end session workflow</strong> — how core capabilities compose</summary>
<br />

![End-to-end viewer workflow diagram](docs/diagrams/09-viewer-workflow.svg)

</details>

<details>
<summary><strong>Repository layout</strong></summary>

<br />

```text
src/
├── api/              EventBus, PluginRegistry, ViewerAPI
├── components/
│   ├── bim/          Viewport, SecondaryViewport, Minimap
│   ├── layout/       Layout, toolbars, model tree, Render Studio
│   └── sidebar/      Clash detection, property editor, IFC export
├── config/           Viewer config, design tokens, theme presets
├── context/          BIMProvider, RenderGalleryProvider
├── core/
│   ├── project/      .ifcproj bundle save/restore
│   └── services/     IFC loader, property editing, clash detection, BCF
├── hooks/            Camera controls, selection, ViewCube, Electron IPC
├── utils/            AI router, render plate, screenshots, bridge
└── viewer.tsx        createIFCViewer() public library entry
electron/             Main process, preload bridge, safeStorage IPC
docs/                 Screenshots, SVG diagrams, and branding assets
```

</details>

---

## Getting Started

Requires **Node.js 18+**.

```bash
# Web application & library
npm install
npm run dev            # Vite dev server
npm run build          # TypeScript declarations + ES/UMD library build
npm run preview        # Preview production build
```

```bash
# Electron desktop application
npm run electron:dev        # Run inside Electron shell
npm run electron:build:mac  # macOS universal .dmg + .zip     -> ./release
npm run electron:build:win  # Windows x64 installer + portable -> ./release
```

```bash
# Quality checks
npm run type-check          # TypeScript check (web & library)
npm run lint                # ESLint
npm run format:check        # Prettier
```

**Core stack:** React 18 · TypeScript 5 · Vite 6 · Three.js r175 · `@thatopen/components` 2.4 · `web-ifc` 0.0.68 · `fflate` · Electron 33.

---

## Limitations

> [!NOTE]
> Stated plainly so the tool is used where it shines:
> - **Box-level clash detection:** Fast and explainable triage aid to surface problem regions — not a substitute for mesh-accurate coordination rules.
> - **BCF JSON output:** Structurally faithful BCF API 3.0-style viewpoints, not yet a specification-conformant `.bcfzip` archive.
> - **AI concept visualization:** Geometry preservation is prompt-enforced rather than structurally constrained; renders are conceptual, not construction documentation.
> - **Client-only execution:** Ideal for small and medium IFC files; very large federated models are bounded by browser WebGL/WASM memory.

---

<div align="center">

Released under the [MIT License](LICENSE)

</div>
