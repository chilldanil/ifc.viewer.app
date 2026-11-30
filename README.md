<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.png" />
  <img alt="IFC Viewer — 3D BIM Viewport to AI Concept Render" src="docs/assets/banner-light.png" width="100%" />
</picture>

<br />

[![CI](https://github.com/chilldanil/ifc.viewer.app/actions/workflows/ci.yml/badge.svg)](https://github.com/chilldanil/ifc.viewer.app/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)

An open, embeddable BIM platform built on [That Open Components](https://github.com/ThatOpen/engine_components), [Three.js](https://threejs.org), and [web-ifc](https://github.com/ThatOpen/engine_web-ifc) (WebAssembly). All IFC parsing, spatial indexing, semantic property editing, and clash triage run **100% client-side**.

One codebase ships in three forms:

| Mode | Delivery | Notes |
| --- | --- | --- |
| **Web app** | Vite SPA | Runs entirely in the browser; zero install |
| **Library** | npm package `deployable-ifc-viewer` | Mount into any container via `createIFCViewer()` |
| **Desktop** | Electron (macOS & Windows) | Native file dialogs + OS-encrypted token storage (`safeStorage`) |

## Workspace & Capabilities

![IFC Viewer workspace: element properties, 3D viewport, and model tree](docs/images/shot-overview.png)

- **IFC loading:** drag-and-drop, file picker, URL, or raw buffer parsed client-side by `web-ifc` WASM; indexed by class, storey, and spatial tree while retaining original bytes for lossless re-export.
- **Navigation & sectioning:** orbit, first-person, and plan cameras; ViewCube, minimap, secondary viewport, category/element hider, clipping planes, section box, and postproduction edges + ambient occlusion.
- **Semantic editing:** edit attributes, create typed property sets, track per-model change sets, and re-serialize valid `*_modified.ifc`.
- **Clash detection & BCF 3.0:** sweep-and-prune broad phase over world-space bounding boxes scoped by model or IFC class, exporting BCF API 3.0-style JSON viewpoints with `GlobalId` GUIDs and snapshots.
- **Render Studio:** captures a clean 1–4× supersampled render plate (grid & gizmos removed) and routes geometry-preserving architectural concept renders through Replicate.
- **Reproducible `.ifcproj` bundles:** single ZIP bundling model bytes (unsaved edits baked in), camera/clipping/visibility state, and generated renders with a versioned manifest.
- **Extensibility:** typed `EventBus`, `PluginRegistry`, programmatic `ViewerAPI`, and runtime design-token theming.

## Render Studio

| Shot setup & render plate | Generated concept render |
| --- | --- |
| ![Render Studio: shot setup and render plate](docs/images/shot-render-studio.png) | ![Generated concept render preserving the building geometry](docs/images/shot-ai-render.png) |

Model tiers on Replicate: **GPT Image 2 (low)** (~$0.012), **Nano Banana 2** (~$0.067), **FLUX.2 Max** (~$0.10+), **FLUX.2 Flex** (~$0.12+). Provide a Replicate token (`r8_...`) in the UI or `.env` (`cp .env.example .env`); Electron keeps tokens encrypted in OS `safeStorage`.

<details>
<summary>AI visualization pipeline diagram</summary>
<br />

![AI visualization pipeline](docs/diagrams/05-ai-visualization-pipeline.svg)

</details>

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

## Architecture

Core BIM logic lives in framework-agnostic services shared by the Web app, embeddable library, and Electron build.

![System architecture](docs/diagrams/01-system-architecture.svg)

<details>
<summary>Detailed design diagrams (IFC loading, property export, clash detection, .ifcproj bundle, workflow)</summary>
<br />

![IFC loading sequence](docs/diagrams/02-ifc-loading-sequence.svg)
![Property editing sequence](docs/diagrams/06-property-editing-sequence.svg)
![Clash detection activity](docs/diagrams/03-clash-detection-activity.svg)
![Project bundle structure](docs/diagrams/04-project-bundle-structure.svg)
![Viewer workflow](docs/diagrams/09-viewer-workflow.svg)

</details>

## Getting Started

Requires Node.js 18+.

```bash
npm install
npm run dev                 # Vite dev server
npm run build               # ES + UMD + .d.ts library build
npm run electron:dev        # Electron desktop shell
npm run electron:build:mac  # macOS universal .dmg + .zip -> ./release
npm run electron:build:win  # Windows x64 installer -> ./release
```

Stack: React 18 · TypeScript 5 · Vite 6 · Three.js r175 · `@thatopen/components` 2.4 · `web-ifc` 0.0.68 · `fflate` · Electron 33.

## Limitations

- **Box-level clash detection:** fast triage aid, not mesh-accurate rule checking.
- **BCF JSON output:** structurally faithful BCF API 3.0 viewpoints, not yet `.bcfzip`.
- **AI visualization:** geometry preservation is prompt-enforced; concept renders only.
- **Client-only:** very large federated models are bounded by browser memory.

## License

[MIT](LICENSE)
