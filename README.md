# IFC Viewer

[![CI](https://github.com/chilldanil/ifc.viewer.app/actions/workflows/ci.yml/badge.svg)](https://github.com/chilldanil/ifc.viewer.app/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)

An open, embeddable BIM platform for the browser and desktop. View, inspect, and edit IFC models, run client-side clash detection, generate concept renders from the 3D viewport, and save reproducible `.ifcproj` bundles — with all parsing and analysis running in-browser.

![IFC Viewer workspace: element properties, 3D viewport, and model tree](docs/images/shot-overview.png)

## Overview

Built on [That Open Components](https://github.com/ThatOpen/engine_components), [Three.js](https://threejs.org), and [web-ifc](https://github.com/ThatOpen/engine_web-ifc) (WebAssembly). One codebase ships in three forms:

| Mode | Delivery | Notes |
| --- | --- | --- |
| **Web app** | Vite SPA | Runs fully in the browser, zero install |
| **Library** | npm package `deployable-ifc-viewer` | Mount into any container via `createIFCViewer()` |
| **Desktop** | Electron (macOS & Windows) | Native file dialogs + OS-encrypted token storage (`safeStorage`) |

## Capabilities

- **IFC loading:** drag-and-drop, file picker, URL, or raw buffer parsed client-side by `web-ifc` WASM; indexed by class, storey, and spatial tree while keeping original bytes for lossless re-export.
- **Navigation & sectioning:** orbit, first-person, and plan cameras; ViewCube, minimap, secondary viewport, category/element hider, clipping planes, section box, and postproduction edges + ambient occlusion.
- **Inspection & semantic editing:** searchable spatial tree with two-way 3D selection; edit attributes, create typed property sets, track change sets per model, and export valid `*_modified.ifc`.
- **Clash detection & BCF 3.0:** sweep-and-prune broad phase over world-space bounding boxes scoped by model or IFC class, classifying hard vs. clearance clashes and exporting BCF API 3.0-style JSON viewpoints with `GlobalId` GUIDs and snapshots.
- **Render Studio (AI visualization):** captures a clean 1–4× supersampled render plate (grid and gizmos stripped) and routes geometry-preserving architectural concept renders through Replicate.
- **Reproducible `.ifcproj` bundles:** single ZIP archive storing model bytes (edits baked in), camera/clipping/visibility/panel state, and generated renders with a versioned manifest.
- **Extensibility:** typed `EventBus`, `PluginRegistry`, programmatic `ViewerAPI`, and runtime design-token theming.

## Render Studio

| Shot setup & render plate | Generated concept render |
| --- | --- |
| ![Render Studio: shot setup and render plate](docs/images/shot-render-studio.png) | ![Generated concept render preserving the building geometry](docs/images/shot-ai-render.png) |

Supported Replicate tiers: **GPT Image 2 (low)** (~$0.012), **Nano Banana 2** (~$0.067), **FLUX.2 Max** (~$0.10+), **FLUX.2 Flex** (~$0.12+). Provide a Replicate token (`r8_...`) in the Render Studio UI or `.env` (`cp .env.example .env`). In Electron builds, requests run over IPC and tokens stay encrypted in OS `safeStorage`.

<details>
<summary>AI visualization pipeline diagram</summary>
<br>

![AI visualization pipeline](docs/diagrams/05-ai-visualization-pipeline.svg)

</details>

## Getting Started

Requires Node.js 18+.

```bash
npm install
npm run dev        # Vite dev server
npm run build      # production / library build (ES + UMD + .d.ts)
npm run preview    # preview production build
```

### Desktop (Electron)

```bash
npm run electron:dev        # develop inside Electron shell
npm run electron:build:mac  # macOS universal .dmg + .zip -> ./release
npm run electron:build:win  # Windows x64 installer + portable -> ./release
```

## Library Usage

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

The returned `ViewerHandle` exposes `loadModelFromUrl`, `loadModelFromFile`, `getCameraState`, `setCameraState`, `captureScreenshot`, `updateConfig`, `updateTokens`, and `unmount`.

## Architecture

Core BIM logic lives in framework-agnostic services so the interactive UI, embeddable library, and Electron build share identical code.

![System architecture](docs/diagrams/01-system-architecture.svg)

<details>
<summary>More diagrams (IFC loading, property export, clash detection, .ifcproj bundle, workflow)</summary>
<br>

**IFC loading & classification**
![IFC loading sequence](docs/diagrams/02-ifc-loading-sequence.svg)

**Property editing & IFC export**
![Property editing sequence](docs/diagrams/06-property-editing-sequence.svg)

**Clash detection**
![Clash detection activity](docs/diagrams/03-clash-detection-activity.svg)

**Project bundle structure**
![Project bundle structure](docs/diagrams/04-project-bundle-structure.svg)

**End-to-end session workflow**
![Viewer workflow](docs/diagrams/09-viewer-workflow.svg)

</details>

<details>
<summary>Positioning comparison</summary>
<br>

| | Web / embeddable | Open source | IFC edit & export | Clash detection | BCF | AI visualization | Reproducible bundle |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **IFC Viewer** | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Commercial suites (Navisworks, Solibri, Trimble Connect) | Partial | No | Partial | Yes | Yes | No | Partial |
| Free desktop viewers (BIMvision, usBIM.viewer+) | No | No | Partial | Partial | Yes | No | No |
| Open toolkits (Speckle, web-ifc / That Open) | Yes | Yes | Partial | Partial | Partial | No | Partial |

</details>

## Development

```bash
npm run type-check
npx tsc --project tsconfig.electron.json --noEmit
npm run lint
npm run format:check
```

Stack: React 18 · TypeScript 5 · Vite 6 · Three.js r175 · `@thatopen/components` 2.4 · `web-ifc` 0.0.68 · `fflate` · Electron 33.

## Limitations

- **Clash detection is box-level:** fast triage aid, not a replacement for mesh-accurate coordination rules.
- **BCF output is JSON:** structurally faithful BCF API 3.0 viewpoints, not yet a `.bcfzip` archive.
- **AI geometry preservation is prompt-enforced:** concept renders only, not construction documentation.
- **Client-only by design:** great for small/medium models; very large federated models are bounded by browser memory.

## License

[MIT](LICENSE)
