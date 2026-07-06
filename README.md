<div align="center">

# IFC Viewer

**An open, embeddable BIM platform for the browser and desktop**

View, inspect, and edit IFC models · interactive clash detection · AI-assisted visualization · reproducible project bundles — all parsing and analysis fully client-side.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-r175-000000?logo=three.js&logoColor=white)](https://threejs.org/)
[![web-ifc](https://img.shields.io/badge/web--ifc-WASM-654FF0?logo=webassembly&logoColor=white)](https://github.com/ThatOpen/engine_web-ifc)
[![Electron](https://img.shields.io/badge/Electron-33-47848F?logo=electron&logoColor=white)](https://www.electronjs.org/)

[Getting Started](#getting-started) ·
[Capabilities](#capabilities) ·
[Library API](#using-it-as-a-library) ·
[AI Visualization](#ai-visualization) ·
[Architecture](#architecture) ·
[Limitations](#limitations)

</div>

---

![The IFC Viewer with a loaded model: properties panel, 3D viewport, and model tree](docs/images/shot-overview.png)

## Overview

IFC Viewer is a BIM application built on [That Open Components](https://github.com/ThatOpen/engine_components), [Three.js](https://threejs.org), and the [web-ifc](https://github.com/ThatOpen/engine_web-ifc) WebAssembly parser. It targets the gap between closed commercial coordination platforms and low-level open-source toolkits: a complete, extensible application that is also consumable as a software component.

A single code base ships in three deployment modes:

| Mode | Delivery | Notes |
| --- | --- | --- |
| Web application | Built and served by Vite | Runs entirely in the browser; zero install |
| Embeddable library | npm package `deployable-ifc-viewer` | Mounts into any DOM container via `createIFCViewer()` |
| Desktop application | Electron for macOS and Windows | Native file dialogs, encrypted credential storage |

## Capabilities

| Capability | Description |
| --- | --- |
| IFC loading | Drag-and-drop, file dialog, URL, or buffer. Parsed client-side by web-ifc (WASM); models are indexed by class, storey, and spatial structure on load. The original byte buffer is retained for lossless re-export. |
| Model navigation | Orbit, first-person, and plan modes; view cube, minimap, optional secondary viewport. |
| Inspection | Spatial model tree with search and two-way selection against the 3D scene; property inspection addressed by IFC express identifier. |
| Semantic editing | Edit element attributes, create property sets and typed properties. Every change is recorded in a per-model change set and exported as a valid `*_modified.ifc`, re-serialized from the retained original buffer. |
| Clash detection | Sweep-and-prune broad phase over world-space bounding boxes with source/target scoping (per model, per IFC class). Classifies hard and clearance clashes; reports overlap volumes, distances, scanned pairs, and runtime. |
| BCF export | Findings export as BCF API 3.0-style JSON viewpoints with resolved `GlobalId` GUIDs, camera state, per-element coloring and visibility, and a snapshot. |
| Visibility and sectioning | Category- and element-level visibility, axis-aligned clipping planes, section box, postproduction pass with edges and ambient occlusion. |
| AI visualization | Render Studio captures a clean, supersampled render plate and generates photorealistic concept renders through strictly geometry-preserving image-to-image prompts. Four hosted model tiers. |
| Reproducible projects | `.ifcproj` bundle: one ZIP with model bytes (unsaved edits baked in), full viewer state (camera, clipping, visibility, panels), and all generated renders. Versioned manifest, byte-for-byte session restore. |
| Extensibility | Typed event bus (`modelLoaded`, `selectionChanged`), plugin registry for panels and commands, programmatic viewer API, design-token theming. |

### Positioning

Each individual capability exists somewhere in the ecosystem; the combination in one open, embeddable code base does not. Qualitative positioning against representative tools:

| | Web / embeddable | Open source | IFC edit and export | Clash detection | BCF | AI visualization | Reproducible bundle |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **This project** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Commercial platforms (Navisworks, Solibri, Trimble Connect) | Partial | No | Partial | Yes | Yes | No | Partial |
| Free desktop viewers (BIMvision, usBIM.viewer+) | No | No | Partial | Partial | Yes | No | No |
| Open toolkits (Speckle, web-ifc / That Open) | Yes | Yes | Partial | Partial | Partial | No | Partial |

The comparison measures breadth, not parity: the clash engine is a fast box-level triage aid, not a replacement for mesh-accurate rule checking. See [Limitations](#limitations).

## Getting Started

Requires Node.js 18+.

```bash
npm install
npm run dev        # development server (Vite)
```

```bash
npm run build      # production / library build
npm run preview    # preview the production build
```

### Desktop builds

```bash
npm run electron:dev        # develop inside the Electron shell
npm run electron:build:mac  # macOS universal .dmg + .zip     -> ./release
npm run electron:build:win  # Windows x64 installer + portable -> ./release
```

The Electron shell adds native file dialogs, an application menu, and encrypted credential storage (`safeStorage`), keeping the AI API token out of the renderer process. macOS artifacts must be built on macOS. Unsigned builds run locally; distribution requires code-signing (notarization / Authenticode).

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
  tokens: { colors: { primary: '#ff6600' } },
});

await viewer.loadModelFromUrl('/model.ifc');
```

The returned `ViewerHandle` exposes the full programmatic surface:

| Method | Description |
| --- | --- |
| `loadModelFromUrl(url)` | Load an IFC model from a URL |
| `loadModelFromFile(file)` | Load an IFC model from a `File` object |
| `getCameraState()` / `setCameraState(state)` | Read and restore the camera |
| `captureScreenshot()` | Capture the current view as a data URL |
| `updateConfig(config)` | Change layout, features, and appearance at runtime |
| `updateTokens(tokens)` | Change design tokens (colors, spacing, typography) at runtime |
| `unmount()` | Remove the viewer from its container |

All configuration and token types are exported for full TypeScript support. Theming is token-based: pass a preset (`dark` / `light`) and override any token individually.

## AI Visualization

The Render Studio pipeline: capture a clean render plate (grid and gizmos removed, optional 1–4× supersampling and cropping), wrap the user's style prompt in geometry-preservation instructions, and route the request to a hosted image model on [Replicate](https://replicate.com).

| Mode | Model | Purpose | Est. cost |
| --- | --- | --- | --- |
| Fast preview | GPT Image 2 (low) | Inexpensive preview before a final generation | ~$0.012 / image |
| Standard | Nano Banana 2 | Default visualization mode | ~$0.067 / image |
| Premium | FLUX.2 Max | Highest-fidelity reference-image output | ~$0.10+ / generation |
| Experimental | FLUX.2 Flex | High-control reference-image output | ~$0.12+ / generation |

| Render Studio | Generated concept render |
| --- | --- |
| ![Render Studio: shot setup and render plate](docs/images/shot-render-studio.png) | ![Generated concept render preserving the building geometry](docs/images/shot-ai-render.png) |

Provide a Replicate API token (`r8_...`) in the Render Studio UI, or via environment for development:

```bash
cp .env.example .env   # set REPLICATE_API_TOKEN
```

In the web/dev build, requests pass through a local Vite middleware. In the Electron app they travel over a dedicated IPC channel and the token is stored encrypted — it never reaches the renderer process. Generated renders land in the gallery, can be persisted, embedded in `.ifcproj` bundles, or fed back as the base image for iterative refinement.

<details>
<summary><strong>Diagram — the full AI visualization pipeline</strong></summary>
<br>

![AI visualization pipeline: render plate capture, prompt construction, model routing, and gallery persistence](docs/diagrams/05-ai-visualization-pipeline.svg)

</details>

## Architecture

Four layers with a strict separation between presentation, coordination, and computation. React components never talk to the BIM engines directly for non-trivial operations; they delegate to framework-agnostic services.

```text
┌─────────────────────────────────────────────────────────────────┐
│  React UI                                                       │
│  Layout · Viewport · ModelTreePanel · PropertyEditor            │
│  ClashDetectionSection · RenderStudioModal                      │
├─────────────────────────────────────────────────────────────────┤
│  Shared state and extension layer                               │
│  BIMProvider · RenderGalleryProvider                            │
│  EventBus · PluginRegistry · ViewerAPI · createIFCViewer()      │
├─────────────────────────────────────────────────────────────────┤
│  Core services (no React dependency)                            │
│  IFC loader · property editing · clash detection                │
│  project I/O (.ifcproj) · AI request router · render plate      │
├─────────────────────────────────────────────────────────────────┤
│  Engines                                                        │
│  That Open Components (Fragments, Classifier, Hider, Indexer)   │
│  Three.js · web-ifc (WASM)                                      │
└─────────────────────────────────────────────────────────────────┘
   Optional Electron shell: IPC · file dialogs · safeStorage
```

Because the service layer depends only on the engine APIs, identical code runs behind the interactive UI, the library API, and the Electron build.

![Component-level system architecture: React UI, shared state and extension layer, core services, engines, Electron shell, and external services](docs/diagrams/01-system-architecture.svg)

### Design diagrams

Detailed diagrams for each core mechanism:

<details>
<summary><strong>IFC loading and classification</strong> — sequence from file selection through web-ifc parsing to the model, entity, and storey indexes</summary>
<br>

![IFC loading sequence diagram](docs/diagrams/02-ifc-loading-sequence.svg)

</details>

<details>
<summary><strong>Property editing and IFC export</strong> — change tracking and re-serialization of a valid modified IFC file</summary>
<br>

![Property editing and export sequence diagram](docs/diagrams/06-property-editing-sequence.svg)

</details>

<details>
<summary><strong>Clash detection algorithm</strong> — scope expansion, sweep-and-prune scan, and hard/clearance classification</summary>
<br>

![Clash detection activity diagram](docs/diagrams/03-clash-detection-activity.svg)

</details>

<details>
<summary><strong>Project bundle structure</strong> — the .ifcproj archive layout and save/restore flow</summary>
<br>

![Project bundle structure diagram](docs/diagrams/04-project-bundle-structure.svg)

</details>

<details>
<summary><strong>End-to-end workflow</strong> — how the capabilities compose into a complete user session</summary>
<br>

![End-to-end viewer workflow diagram](docs/diagrams/09-viewer-workflow.svg)

</details>

### Repository layout

```text
src/
├── api/              EventBus, PluginRegistry, ViewerAPI
├── components/
│   ├── bim/          Viewport, SecondaryViewport, Minimap
│   ├── layout/       Layout, toolbars, model tree, Render Studio
│   └── sidebar/      Clash detection, IFC export, performance panels
├── config/           Viewer config, design tokens, theme presets
├── context/          BIMProvider, RenderGalleryProvider
├── core/
│   ├── project/      .ifcproj bundle save/restore
│   └── services/     IFC loader, property editing, clash detection, BCF
├── hooks/            Camera controls, selection, view cube
├── utils/            AI router, render plate, screenshots, bridge
└── viewer.tsx        createIFCViewer() public library entry
electron/             Main process, preload bridge, IPC handlers
```

## Development

| Command | Purpose |
| --- | --- |
| `npm run dev` / `build` / `preview` | Vite development, build, preview |
| `npm run electron:dev` / `electron:build:*` | Desktop development and packaging |
| `npm run lint` / `lint:fix` | ESLint, zero-warning policy |
| `npm run format` / `format:check` | Prettier |
| `npm run type-check` | TypeScript, no emit |

**Stack:** React 18 · TypeScript 5 · Vite 6 · Three.js r175 · @thatopen/components 2.4 · web-ifc 0.0.68 · fflate · Electron 33

## Limitations

Stated plainly, because they define appropriate use:

- **Clash detection is box-level.** Fast and explainable, but conservative — a triage aid that tells you where to look first, not a substitute for mesh-accurate checking.
- **BCF output is a structurally faithful JSON viewpoint**, not a specification-conformant `.bcfzip` archive; round-trip interoperability with other tools is not yet claimed.
- **AI geometry preservation is prompt-enforced**, not structurally guaranteed. Generated images are concept renders, not documentation.
- **Client-only by design.** Excellent for small and medium models; very large federated models will hit browser memory limits before any algorithm does.

## License

[MIT](LICENSE)
