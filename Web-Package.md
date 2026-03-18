`@react-term/web` provides the browser-side terminal implementation: the `WebTerminal` orchestrator, Web Worker bridges, WebGL2 and Canvas 2D renderers, and a set of addons.

## WebTerminal

**Source:** [`packages/web/src/web-terminal.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts)

`WebTerminal` is the main entry point for web usage. It orchestrates the core data structures, renderer selection, worker lifecycle, and user input handling.

### Constructor

```ts
new WebTerminal(container: HTMLElement, options: WebTerminalOptions)
```

### WebTerminalOptions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `devicePixelRatio` | `number` | `window.devicePixelRatio` | Canvas DPR |
| `useWorker` | `boolean` | auto | Use Web Worker for VT parsing |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Rendering thread mode |
| `onData` | `(data: Uint8Array) => void` | — | User input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC title callback |

### Key Methods

| Method | Description |
|--------|-------------|
| `write(data: Uint8Array \| string)` | Feed terminal data |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` / `blur()` | Focus management |
| `dispose()` | Tear down workers and release resources |
| `setTheme(theme)` | Update color theme |
| `setFont(fontSize, fontFamily)` | Update font |
| `loadAddon(addon)` | Attach an addon |
| `getCellSize()` | Returns `{ width, height }` in px |

Rendering strategy auto-detection checks SAB and OffscreenCanvas availability at construction time. See [[Rendering]] for the full decision tree.

## WorkerBridge

**Source:** [`packages/web/src/worker-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts)

`WorkerBridge` manages the lifecycle of the parser Web Worker.

- **SAB mode** — the parser writes cell data directly into the shared buffer; no data transfer back to the main thread
- **Non-SAB mode** — parsed cell data is transferred back via `Transferable` `ArrayBuffer`s
- **Flow control** — `HIGH_WATERMARK = 500 KB`, `LOW_WATERMARK = 100 KB`; writes are paused when the worker queue exceeds the high watermark and resumed when it drains below the low watermark

### Message Types

| Type | Direction | Description |
|------|-----------|-------------|
| `init` | → worker | Initialize with optional `sharedBuffer` |
| `write` | → worker | Transferable data chunk |
| `resize` | → worker | New cols/rows |
| `flush` | ← worker | Parser batch complete, trigger render |
| `error` | ← worker | Parser error |

## RenderBridge

**Source:** [`packages/web/src/render-bridge.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts)

`RenderBridge` manages the render Web Worker used in OffscreenCanvas mode.

- Transfers canvas control via `canvas.transferControlToOffscreen()`
- The render worker owns the GL context for the lifetime of the terminal

### Key Methods

| Method | Description |
|--------|-------------|
| `start(sharedBuffer, cols, rows)` | Initialize the render worker |
| `updateCursor(state)` | Send cursor state change |
| `updateSelection(range)` | Send selection change |
| `resize(cols, rows)` | Notify of resize |
| `setTheme(theme)` | Forward theme update |
| `setFont(fontSize, fontFamily)` | Forward font update |
| `dispose()` | Terminate the worker |

## Data Flow

```mermaid
sequenceDiagram
    participant App
    participant WT as WebTerminal
    participant WB as WorkerBridge
    participant PW as parser-worker
    participant SAB as SharedArrayBuffer
    participant Renderer

    App->>WT: write(data)
    WT->>WB: write(data)
    WB->>PW: postMessage(write, [data.buffer])
    PW->>SAB: setCell() / markDirty()
    PW->>WB: postMessage(flush)
    WB->>WT: onFlush()
    WT->>Renderer: render(SAB)
    Renderer->>Renderer: read dirty rows, draw frame
```

## Renderers

### Canvas2DRenderer

**Source:** [`packages/web/src/renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts)

Universal fallback renderer using the standard HTML5 Canvas 2D API. Implements the `IRenderer` interface. Works in all browsers and environments, including those without WebGL2 or SAB support.

### WebGLRenderer

**Source:** [`packages/web/src/webgl-renderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts)

High-performance renderer using WebGL2 instanced drawing:

- **2 draw calls per frame** — one for cell backgrounds (instanced rects), one for foreground glyphs (instanced textured quads)
- **Alpha-only glyph atlas** — the `GlyphAtlas` class rasterizes glyphs into the alpha channel of an `OffscreenCanvas` texture; color is applied at render time via shader multiplication, so each glyph is stored once regardless of color
- **GlyphAtlas** — caches glyphs by `codepoint+bold+italic` key; atlas grows dynamically and is re-uploaded to the GPU when updated

### IRenderer Interface

```ts
interface IRenderer {
  attach(canvas: HTMLCanvasElement): void;
  render(grid: CellGrid, cursor: CursorState, selection?: SelectionRange): void;
  resize(cols: number, rows: number, pixelWidth: number, pixelHeight: number): void;
  setTheme(theme: Theme): void;
  setSelection(range: SelectionRange | null): void;
  setHighlights(ranges: SelectionRange[]): void;
  getCellSize(): { width: number; height: number };
  dispose(): void;
}
```

## Addons

Addons extend `WebTerminal` with optional functionality. Load an addon with `terminal.loadAddon(addon)`.

### SearchAddon

Regex-capable text search with highlighted match display.

```ts
import { SearchAddon } from '`@react-term/web`';

const searchAddon = new SearchAddon();
terminal.loadAddon(searchAddon);

searchAddon.findNext('error', { caseSensitive: false, regex: true });
searchAddon.findPrevious('error', { caseSensitive: false, regex: true });
```

### WebLinksAddon

Automatically detects URLs in terminal output and makes them clickable.

```ts
import { WebLinksAddon } from '`@react-term/web`';
terminal.loadAddon(new WebLinksAddon());
```

### FitAddon

Auto-sizes terminal columns and rows to fit the container element. Uses `ResizeObserver` internally.

```ts
import { FitAddon } from '`@react-term/web`';

const fitAddon = new FitAddon();
terminal.loadAddon(fitAddon);
fitAddon.fit();
```

### Full Example

```ts
import { SearchAddon, WebLinksAddon, FitAddon } from '`@react-term/web`';

const searchAddon = new SearchAddon();
terminal.loadAddon(searchAddon);
searchAddon.findNext('error', { caseSensitive: false, regex: true });

const fitAddon = new FitAddon();
terminal.loadAddon(fitAddon);
fitAddon.fit();
```
