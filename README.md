# 📊 Chartre
> **Modern Client-Side Dual-Engine Diagram Workspace**  
> *100% Client-Side Pure Web Architecture • Auto-Detected PlantUML & Mermaid • VS Code-Grade Shiki TextMate Highlighting • Zero-Backend Compressed Sharing (`#chart/...`)*

[![Deploy to GitHub Pages](https://github.com/a-chhiong/Chartre/actions/workflows/deploy.yml/badge.svg)](https://github.com/a-chhiong/Chartre/actions/workflows/deploy.yml)
[![Version: v1.0.0](https://img.shields.io/badge/version-v1.0.0-emerald.svg)](./package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

---

## 🌟 What is Chartre?

**Chartre** is a lightweight, fully client-side diagram editor and live vector previewer built with Web Components. It unifies **PlantUML** and **Mermaid** inside a single glassmorphism workspace that compiles, highlights, exports, and shares diagrams entirely in the browser—with zero backend servers, Java runtimes, or external API calls.

* ⚙️ **Unified Auto-Gear Dual Rendering Engines**: Write PlantUML or Mermaid directly in one editor with zero manual mode toggles. `SyntaxRegistry` automatically detects the diagram family and routes `@start*` diagrams to **PlantUML** (`@plantuml/core` + Graphviz `viz-global.js`) and Mermaid keywords to **Mermaid** (`v12`), pre-warming both engines on startup behind `<app-loader>`.
* 🎨 **VS Code-Grade Shiki TextMate Highlighting**: Powered by **Shiki** (Oniguruma WebAssembly) and **26 TextMate grammars** sourced from `vscode-plantuml` and `vscode-mermaid-chart`. Each Mermaid diagram is dynamically routed to its exact specialized sub-grammar (`mermaid-flowchart`, `mermaid-sequenceDiagram`, `mermaid-erDiagram`, etc.) using a shared GitHub Primer Light/Dark CSS variable palette (`--syntax-*`).
* 🔗 **Zero-Backend Compressed Sharing (`#chart/...`)**: Diagram code continuously persists to `localStorage` and syncs into the URL hash using `lz-string` URL-safe compression. Copy and share full diagrams in a single link (also accepts legacy `#uml/...`, `?chart=`, and `?uml=` links).
* 📋 **14 Built-In Diagram Templates & Local File I/O**: Insert starter templates in one click across **PlantUML** (`Sequence`, `Class`, `UseCase`, `Activity`, `State`, `Component`, `MindMap`) and **Mermaid** (`FlowChart`, `Sequence`, `Class`, `State`, `ERD`, `Gantt`, `MindMap`). Open local `.puml`, `.uml`, `.txt`, `.mmd`, or `.mermaid` files and download source files with auto-detected extensions (`.puml` / `.mmd`).
* 🖐️ **Interactive Canvas & Frosted-Glass Lightbox**: Smooth pointer-drag panning, wheel pan, `Ctrl` + wheel / trackpad pinch zoom (`10%`–`1000%`), `1:1` actual-size reset, double-click `Fit to Screen`, and a fullscreen `<lightbox-modal>` vector inspector with multi-touch pinch gestures.
* 📤 **Multi-Format Vector & Print Exports**: Export theme-matched, orientation-aware **PDF** documents (`3x` canvas rasterization via `jsPDF`), download clean **SVG** files, or copy raw SVG XML directly to the clipboard.
* 🌗 **Responsive Glassmorphism Workspace & Themes**: Synced **Light / Dark** theme across UI surfaces, Shiki tokens, Shoelace dialogs, PlantUML `{ dark }` mode, and Mermaid `neutral`/`dark` themes; draggable split pane (`15%`–`85%`) with responsive desktop horizontal and mobile vertical layouts, independent panel visibility toggles, native/faux fullscreen, and iOS standalone web-app support.

---

## 🏛️ Frontend Architecture & Data Flow

Chartre separates its **Lit 3 Web Components & Reactive Controllers** from its **stateless service engines** and **grammar assets**, with `syntax-registry.js` acting as the dependency-free single source of truth for both rendering and syntax highlighting:

```mermaid
flowchart TB
    subgraph UI_Layer ["1. UI & Components Layer (Lit 3 + Shadow DOM + Shoelace)"]
        App["chartre-app<br/>AppController • Split Layout • URL & Storage Sync"]
        Header["header-component<br/>HeaderController • panel-toggles • Share • Theme • Fullscreen"]
        Editor["editor-component<br/>EditorController • Line Gutter • Shiki Backdrop • Templates • File I/O"]
        Viewer["viewer-component<br/>ViewerController • Pan & Zoom • PDF & SVG Export • Error Extraction"]
        Modals["Overlays<br/>lightbox-modal • app-loader • sl-dialog"]
    end

    subgraph Services_Layer ["2. Core Services Layer (src/services/)"]
        Registry["syntax-registry.js<br/>buildRegistry() • detectDiagramType()"]
        DiagramEngine["diagram-engine.js<br/>renderDiagram() • detectFamily() • initializeEngines()"]
        TextMateEngine["textmate-engine.js<br/>ensureTextMateEngine() • highlightTextMate()"]
    end

    subgraph Assets_Runtimes ["3. Grammars & In-Browser Runtimes"]
        Grammars["public/syntaxes/<br/>26 TextMate Grammars (PlantUML + 25 Mermaid)"]
        Presets["public/syntax-template.js<br/>PLANTUML_PRESETS • MERMAID_PRESETS"]
        Runtimes["Bundled Engines<br/>@plantuml/core + viz-global.js • mermaid • shiki • jspdf • lz-string"]
    end

    App --> Header
    App --> Editor
    App --> Viewer
    App --> Modals
    Editor -->|"Highlight & Detect"| TextMateEngine
    Editor -->|"Detect Extension"| DiagramEngine
    Editor -->|"Load Presets"| Presets
    Viewer -->|"Compile SVG"| DiagramEngine
    DiagramEngine -->|"Detect Family"| Registry
    TextMateEngine -->|"Build & Query Keywords"| Registry
    TextMateEngine -->|"Fetch JSON"| Grammars
    DiagramEngine -->|"Lazy Load"| Runtimes
```

---

## 🧠 Grammar-Driven Auto-Detection

Chartre requires no language dropdown. `detectDiagramType(code)` in [`src/services/syntax-registry.js`](./src/services/syntax-registry.js) inspects only the cleaned head of the input through a layered pipeline:

1. **Head Cleaning**: Strips leading whitespace, YAML frontmatter (`--- ... ---`), Mermaid config directives (`%%{...}%%`), and leading `%%` comment lines.
2. **Layer 1 — PlantUML**: Matches `@start[a-z]` (e.g., `@startuml`, `@startmindmap`) and routes to `@plantuml/core` and the `plantuml` TextMate grammar.
3. **Layer 2 — Mermaid Sub-Grammars**: Extracts the first leading keyword (including hyphenated types like `xychart-beta` or `stateDiagram-v2`) and matches it against the keyword map built at runtime from `repository.typeKeywords` across the **24 Mermaid sub-grammars**.
4. **Layers 3 & 4 — Resilient Fallbacks**: Falls back to the master `mermaid` grammar for known base keywords or during the initial async grammar load window.

---

## ⌨️ Workspace Controls, Gestures & URL State

### Interactive Canvas & Lightbox

| Control / Gesture | Action | Notes |
| :--- | :--- | :--- |
| **Drag** (Canvas / Lightbox) | Pan diagram | Pointer-captured smooth drag across the viewport |
| **Mouse Wheel / Trackpad Scroll** | Pan diagram | Translates canvas vertically and horizontally (`deltaX` / `deltaY`) |
| <kbd>Ctrl</kbd> + **Wheel** / **Trackpad Pinch** | Zoom at cursor | Smooth zoom from `10%` to `1000%` anchored to pointer position |
| **Two-Finger Pinch** (Touch) | Pinch-to-zoom | Multi-touch zoom anchored to pinch midpoint in `<lightbox-modal>` |
| **Double-Click** / **Fit Button** | Fit to screen | Centers diagram with `10%` padding (capped at `1.5x` in viewer, `5.0x` in lightbox) |
| **1:1 Button** | Actual size (`100%`) | Centers the diagram at native `1.0` scale |
| <kbd>Esc</kbd> | Close Lightbox | Dismisses the fullscreen `<lightbox-modal>` overlay |

### Workspace Persistence & Toolbar Actions

| Feature | Details |
| :--- | :--- |
| **Panel Toggles & Splitter** | Toggle Editor and Viewer independently; drag the splitter between `15%` and `85%`. Layout switches automatically between desktop side-by-side (`(w >= 1366 && h >= 768) \|\| w / h >= 1.2`) and mobile stacked views. |
| **Templates & File I/O** | Load 14 built-in templates, open `.puml`/`.uml`/`.txt`/`.mmd`/`.mermaid` files, toggle the line-number gutter (`chartreShowLineNumbers`), or download source named from the diagram `title` with `.puml` or `.mmd` extension. |
| **URL & Storage Sync** | On load, resolves `#chart/<lz>` → `#uml/<lz>` → `?chart=` / `?uml=` → `localStorage` (`chartreCode`). Edits update both `localStorage` and `#chart/<lz>` via `history.replaceState`. |
| **Theme Sync** | Persists `chartreTheme` (`light` / `dark`), updating CSS custom properties, Shiki `--syntax-*` variables, Shoelace `.sl-theme-dark`, PlantUML `{ dark }`, and Mermaid (`neutral` / `dark`). |
| **Exports** | **PDF** (`3x` rasterized canvas via `jsPDF` with `#ffffff` / `#1e2433` background and auto orientation), **Download SVG**, and **Copy SVG** XML to clipboard. |
| **Fullscreen** | Uses native Fullscreen / `webkitRequestFullscreen` with an automatic `faux-fullscreen` CSS fallback for iOS Safari / WebKit. |

---

## 📂 Repository Structure

```text
Chartre/
├── .github/workflows/
│   └── deploy.yml                             # Automated GitHub Pages CI/CD pipeline
├── .docs/
│   └── editor_extension_highlighter_evaluation.md  # TextMate vs. Monarch evaluation notes
├── .icon/                                     # Source SVG brand & engine icon assets
├── .labs/
│   └── rebrand.js                             # Legacy repository rebranding utility
├── .tools/                                    # Grammar sync & syntax parity tooling
│   ├── package.json
│   ├── fetch-grammars.mjs                     # Pulls PlantUML & Mermaid TextMate grammars
│   └── token-parity-test.mjs                  # Shiki vs. CodeMirror token comparison bench
├── public/
│   ├── favicon.svg                            # Chartre brand SVG icon
│   ├── syntax-template.js                     # Built-in PlantUML & Mermaid preset templates
│   └── syntaxes/                              # 26 TextMate grammars (1 PlantUML + 25 Mermaid)
├── src/
│   ├── main.js                                # App entry, Shoelace setup & theme hydration
│   ├── components/
│   │   ├── app-loader.js                      # Startup engine warm-up progress overlay
│   │   └── lightbox-modal.js                  # Fullscreen frosted-glass SVG zoom/pan modal
│   ├── features/
│   │   ├── app-component.js                   # <chartre-app> shell, splitter & status bar
│   │   ├── app-controller.js                  # State, URL hash compression & layout logic
│   │   ├── header/
│   │   │   ├── header-component.js            # Top bar with share, fullscreen & theme controls
│   │   │   ├── header-controller.js           # Clipboard share, fullscreen & theme switching
│   │   │   └── panel-toggles.js               # Editor / Viewer visibility toggle pills
│   │   ├── editor/
│   │   │   ├── editor-component.js            # Code editor with Shiki backdrop & gutter
│   │   │   └── editor-controller.js           # Scroll sync, templates, file open/save & clear
│   │   └── viewer/
│   │       ├── viewer-component.js            # Interactive diagram canvas & PDF/SVG exports
│   │       └── viewer-controller.js           # Debounced compilation, timeouts & error parsing
│   ├── services/
│   │   ├── syntax-registry.js                 # Grammar-derived keyword registry & auto-detection
│   │   ├── diagram-engine.js                  # Unified PlantUML + Mermaid lazy render engine
│   │   └── textmate-engine.js                 # Shiki WASM initialization & highlighting API
│   └── styles/
│       ├── main.css                           # Global reset, scrollbars & faux-fullscreen
│       ├── variables.css                      # Light / Dark glassmorphism design tokens
│       └── syntax-tokens.css                  # GitHub Primer Light/Dark syntax variables
├── index.html                                 # HTML entry & iOS standalone web-app metadata
├── package.json                               # Dependencies & Vite scripts
├── vite.config.js                             # Base path, Terser minification & viz chunking
└── LICENSE                                    # MIT License
```

---

## 🛠️ Quick Start & Local Development

### Prerequisites
* **Node.js** (GitHub Actions CI uses **Node.js 22**)
* **npm**

### Setup & Run
```bash
# Install dependencies
npm install

# Start Vite development server (opens http://localhost:3000/Chartre/)
npm run dev

# Build optimized production static bundle into dist/
npm run build

# Preview the production build locally
npm run preview
```

> **Build Notes**: [`vite.config.js`](./vite.config.js) configures `base: '/Chartre/'`, uses **Terser** (`minify: 'terser'`) so Graphviz C++-compiled loops in `viz-global.js` compress safely, splits `@plantuml/core/viz-global.js` into a separate `viz-engine` chunk, and injects `@plantuml/core` version/commit/build metadata at build time (falling back cleanly if offline).

### Grammar & Token Parity Tooling (`.tools/`)
To refresh the bundled TextMate grammars from `qjebbs/vscode-plantuml` and `mermaid-chart/vscode-mermaid-chart`, or run the Shiki vs. CodeMirror token parity bench:

```bash
cd .tools
npm install

# Fetch and compile upstream TextMate grammars into ../public/syntaxes/
node fetch-grammars.mjs

# Run Shiki vs. CodeMirror StreamLanguage token comparison test
npm run test:tokens
```

---

## 🧰 Tech Stack

| Layer | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **UI Framework** | [Lit](https://lit.dev/) | `^3.1.2` | Custom Web Components & Reactive Controllers |
| **UI Components** | [Shoelace](https://shoelace.style/) | `^2.19.0` | Accessible confirmation/alert `<sl-dialog>` & `<sl-button>` |
| **PlantUML Engine** | [`@plantuml/core`](https://www.npmjs.com/package/@plantuml/core) | `^1.2026.9` | TeaVM-compiled JS PlantUML engine + bundled `viz-global.js` Graphviz WebAssembly |
| **Mermaid Engine** | [Mermaid](https://mermaid.js.org/) | `^12.2.0` | Client-side SVG diagram rendering across Mermaid diagram types |
| **Syntax Highlighting** | [Shiki](https://shiki.style/) | `^4.3.0` | Oniguruma WASM TextMate tokenizer with CSS-variable theming |
| **URL Compression** | [`lz-string`](https://pieroxy.net/blog/pages/lz-string/index.html) | `^1.5.0` | Zero-backend `#chart/...` compressed URL sharing |
| **PDF Export** | [jsPDF](https://parall.ax/products/jspdf) | `^4.2.1` | High-resolution (`3x`) client-side PDF document export |
| **Build & Bundler** | [Vite](https://vite.dev/) & Terser | `^5.4.14` | Fast HMR dev server, manual chunking & production minification |

---

## 🚀 Automated CI/CD & Deployment

This repository includes a GitHub Actions workflow ([`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml)) that automatically:
1. Checks out the repository and sets up **Node.js 22** with npm caching on pushes to `main` (or manual `workflow_dispatch`).
2. Installs dependencies via `npm ci` and runs `npm run build` (targeting the `/Chartre/` base path).
3. Uploads `./dist` and deploys directly to **GitHub Pages**.

---

## 📄 License

MIT License © 2026 [T.C. Lee (a-chhiong)](https://github.com/a-chhiong)
