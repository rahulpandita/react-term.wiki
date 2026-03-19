**Package:** `@react-term/web`  
**Source:** [`packages/web/src/`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/)

Orchestrates rendering, Web Workers, input handling, and accessibility. Builds on [[Core Package|Core-Package]].

## WebTerminal

**Source:** [`packages/web/src/web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts)

`WebTerminal` is the main orchestrator. It selects the rendering strategy, wires up workers, and exposes a stable public API.

### Constructor Options

```ts
interface WebTerminalOptions {
  cols: number;
  rows: number;
  fontSize: number;
  fontFamily: string;
  theme?: Theme;
  scrollback?: number;
  devicePixelRatio?: number;
  useWorker?: boolean;
  renderer?: 'auto' | 'webgl' | 'canvas2d';
  renderMode?: 'auto' | 'offscreen' | 'main';
  onData?: (data: string) => void;
  onResize?: (cols: number, rows: number) => void;
  onTitleChange?: (title: string) => void;
}
```

### Rendering Strategy Selection

```mermaid
flowchart TD
    A[new WebTerminal] --> B{SAB available?}
    B -- No --> C[Canvas2D on Main Thread]
    B -- Yes --> D{OffscreenCanvas available\nAND renderMode ≠ 'main'?}
    D -- Yes --> E[Full Worker\nRenderBridge + WorkerBridge]
    D -- No --> F[Parser Worker\nWorkerBridge + WebGL2 on main]
```

### Public Methods

```ts
write(data: string | Uint8Array): void
resize(cols: number, rows: number): void
focus(): void
blur(): void
setTheme(theme: Partial(Theme)): void
setFont(fontSize: number, fontFamily: string): void
loadAddon(addon: ITerminalAddon): void
dispose(): void
```

## WorkerBridge

**Source:** [`packages/web/src/worker-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts)

Manages the lifecycle of the parser Web Worker and implements flow control.

### Flow Control

```ts
const HIGH_WATERMARK = 500_000; // bytes — suspend upstream source
const LOW_WATERMARK  = 100_000; // bytes — resume upstream source
```

When buffered bytes exceed `HIGH_WATERMARK`, `WorkerBridge` applies backpressure to prevent the parser queue from growing unbounded during large data bursts.

### SAB vs Transferable Fallback

- **SAB mode** — cell grid is shared directly with the worker via `sharedBuffer`; no data transfer on flush
- **Non-SAB mode** — on flush, dirty cell data is copied into a `Transferable` `ArrayBuffer` and transferred to the renderer via structured clone with transfer

### Message Protocol

**Outbound (main → worker):**

| Message | Payload |
|---|---|
| `init` | SAB reference, cols, rows |
| `write` | `Uint8Array` chunk |
| `resize` | cols, rows |
| `dispose` | — |

**Inbound (worker → main):**

| Message | Effect |
|---|---|
| `flush` | Apply dirty rows, update cursor, drain write queue |
| `error` | Surface parser error to host |

## RenderBridge

**Source:** [`packages/web/src/render-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts)

Manages the dedicated render Web Worker when `OffscreenCanvas` is available.

### Feature Detection

```ts
RenderBridge.canUseOffscreenCanvas(): boolean
```

### Message Protocol

**Outbound (main → render worker):**

| Message | Payload |
|---|---|
| `init` | OffscreenCanvas (transferred), SAB, cols, rows, theme, font |
| `update` | cursor position/visibility, selection range |
| `resize` | cols, rows, devicePixelRatio |
| `theme` | `Partial(Theme)` |
| `font` | fontSize, fontFamily |
| `dispose` | — |

**Inbound (render worker → main):**

| Message | Meaning |
|---|---|
| `fps` | Current frames-per-second measurement |
| `error` | Renderer error |

## Write Flow

```mermaid
sequenceDiagram
    participant App
    participant MT as WebTerminal (Main Thread)
    participant PW as Parser Worker
    participant SAB as SharedArrayBuffer
    participant RW as Render Worker

    App->>MT: write(data)
    MT->>PW: postMessage({type:'write', data})
    PW->>PW: VTParser.parse(data)
    PW->>SAB: atomic cell writes + dirty flags
    PW-->>MT: postMessage({type:'flush', dirtyRows})
    MT->>RW: postMessage({type:'update', cursor, selection})
    RW->>SAB: read dirty rows
    RW->>RW: WebGL draw calls (2 per frame)
    RW->>RW: clearDirty(rows)
```

## Canvas2DRenderer

**Source:** [`packages/web/src/renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)

Universal fallback renderer. Implements `IRenderer`.

```ts
interface IRenderer {
  attach(canvas: HTMLCanvasElement): void;
  render(grid: CellGrid, cursor: CursorState, selection?: SelectionRange): void;
  resize(cols: number, rows: number, dpr: number): void;
  setTheme(theme: Theme): void;
  setSelection(range: SelectionRange | null): void;
  setHighlights(ranges: HighlightRange[]): void;
  getCellSize(): { width: number; height: number };
  dispose(): void;
}
```

`build256Palette(theme)` constructs the full 256-color palette:

- **0–15** — ANSI colors from the active theme
- **16–231** — 6×6×6 RGB color cube
- **232–255** — 24-step grayscale ramp

```ts
interface HighlightRange {
  row: number;
  startCol: number;
  endCol: number;
  isCurrent: boolean; // distinct style for the active search match
}
```

## WebGLRenderer

**Source:** [`packages/web/src/webgl-renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts)

High-performance WebGL2 renderer. Implements `IRenderer`.

### Design

- **Glyph atlas** — glyphs are pre-rasterized to an alpha-only texture; each entry stores only the alpha channel, reducing texture memory
- **Instanced rendering** — `gl.drawArraysInstanced()` submits all background quads in one call and all glyph quads in a second call — exactly **2 draw calls per frame** regardless of terminal size
- The glyph atlas is populated lazily on first use of each character, then reused

### SharedWebGLContext

For multi-pane layouts, all `WebGLRenderer` instances share a single `WebGLRenderingContext`. This works around Chrome's hard limit of 16 simultaneous WebGL contexts. The [[React Package|React-Package]] `TerminalPane` component coordinates this automatically.

## InputHandler

Handles DOM keyboard and mouse events on the terminal `(canvas)`. Translates:

- Printable characters and special keys to VT escape sequences
- Mouse click/drag to selection updates
- Wheel events to scroll
- Clipboard paste to `write()` calls

## AccessibilityManager

**Source:** [`packages/web/src/accessibility.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts)

Maintains a hidden parallel DOM that mirrors the visible terminal content for screen readers. See [[Accessibility|Accessibility]] for details.

---

## Addons

Addons are loaded via `WebTerminal.loadAddon(addon)` and extend the terminal with optional functionality.

```ts
interface ITerminalAddon {
  activate(terminal: WebTerminal): void;
  dispose(): void;
}
```

### SearchAddon

Provides regex-capable text search across the visible buffer and scrollback.

```ts
import { SearchAddon } from '`@react-term/web`/addons';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match (wraps around)
const found = search.findNext('error', {
  regex: true,
  caseSensitive: false,
  wholeWord: false,
});

// Find previous match
search.findPrevious('error', { regex: true });
```

Matches are highlighted via `IRenderer.setHighlights()`. The current (focused) match uses a distinct style controlled by `HighlightRange.isCurrent`.

### WebLinksAddon

Auto-detects URLs in terminal output and makes them clickable.

```ts
import { WebLinksAddon } from '`@react-term/web`/addons';

const links = new WebLinksAddon((event, uri) => {
  window.open(uri, '_blank');
});
terminal.loadAddon(links);
```

URL detection runs after each render update. Click coordinates are mapped to cell positions and checked against the link registry.

### FitAddon

Resizes the terminal's `cols` and `rows` to fill its container element.

```ts
import { FitAddon } from '`@react-term/web`/addons';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Call after mounting or when the container size changes
fit.fit();

// Typically used with ResizeObserver:
const ro = new ResizeObserver(() => fit.fit());
ro.observe(containerElement);
```

`fit()` computes `Math.floor(containerWidth / cellWidth)` columns and `Math.floor(containerHeight / cellHeight)` rows, then calls `terminal.resize(cols, rows)`.
