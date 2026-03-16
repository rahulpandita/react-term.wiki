The `@react-term/web` package delivers the full terminal experience in a browser: worker management, rendering, input handling, accessibility, and addons.

Source: [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main orchestrator. It creates the canvas, instantiates the renderer, spawns workers when available, and wires up all subsystems.

### Constructor

```ts
new WebTerminal(container: HTMLElement, options?: WebTerminalOptions)
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `fontSize` | `number` | `14` | Font size in px |
| `fontFamily` | `string` | Menlo/DejaVu/Consolas | Font stack |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Scrollback line limit |
| `devicePixelRatio` | `number` | auto | Override DPR |
| `useWorker` | `boolean` | auto | Force parser worker on/off |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | OffscreenCanvas mode |
| `onData` | `(data: Uint8Array) => void` | — | PTY write callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC title callback |

### Public API

| Method | Description |
|--------|-------------|
| `write(data: string \| Uint8Array)` | Feed terminal data |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` / `blur()` | Focus management |
| `setTheme(theme)` | Update color theme |
| `setFont(fontSize, fontFamily)` | Update font |
| `getCellSize()` | Returns `{ width, height }` in CSS px |
| `loadAddon(addon)` | Activate a terminal addon |
| `setHighlights(highlights)` | Update search highlight ranges |
| `dispose()` | Tear down all resources |
| `activeGrid` (getter) | Current `CellGrid` |
| `element` (getter) | Container `HTMLElement` |

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the lifecycle of the VT parser Web Worker.

### Write Data Flow

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant CellGrid

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: write(bytes)
  alt flow control: paused
    WorkerBridge->>WorkerBridge: queue write
  else
    WorkerBridge->>ParserWorker: postMessage({type:'write', data}) [Transferable]
    ParserWorker->>CellGrid: setCell() via SAB
    ParserWorker->>WorkerBridge: postMessage({type:'flush', ...})
    WorkerBridge->>WebTerminal: onFlush(isAlternate)
  end
```

### Flow Control

| Threshold | Value | Behaviour |
|-----------|-------|----------|
| `HIGH_WATERMARK` | 500 KB | Pause sending; queue writes |
| `LOW_WATERMARK` | 100 KB | Resume and drain queue |

In non-SAB mode, the `flush` message includes a transferred `ArrayBuffer` containing cell data and dirty rows that are applied to the main-thread `CellGrid`.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers `OffscreenCanvas` ownership to the render worker and relays state updates.

- `start(sharedBuffer, cols, rows)` — transfers the canvas, sends the SAB
- `updateCursor(cursor)` — sends cursor position and style
- `updateSelection(selection)` — sends selection range
- `resize(cols, rows, sharedBuffer)` — notifies the worker of a resize
- `setTheme(theme)` / `setFont(fontSize, fontFamily)` — live configuration updates
- `dispose()` — terminates the render worker

Feature detection: `canUseOffscreenCanvas()` checks that `OffscreenCanvas` and `transferControlToOffscreen` are available.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer, running on the main thread.

- Renders dirty rows only; skips clean rows each frame
- Tracks the previous cursor position and marks old rows dirty to erase the cursor ghost
- Builds a full 256-color palette at construction time: 0–15 from theme, 16–231 from the 6×6×6 color cube, 232–255 from grayscale ramp
- Supports selection highlighting and search highlight ranges
- Uses a `requestAnimationFrame` render loop

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) delivers maximum performance via WebGL2.

- **Two draw calls per frame**: one for backgrounds (instanced rects), one for glyphs (instanced textured quads)
- **Alpha-only glyph atlas** — glyphs are rendered to an `OffscreenCanvas` at initialization, stored as alpha-only texture. Color is multiplied in the fragment shader at render time, avoiding duplicate glyphs per color (Warp/Zed pattern)
- **Instanced rendering** via `drawElementsInstanced` — one draw call covers all cells of the same type
- Falls back to `Canvas2DRenderer` if WebGL2 context creation fails
- The `GlyphAtlas` manages texture space with a shelf-packing algorithm

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel ARIA DOM that mirrors the terminal grid for screen readers.

See [[Accessibility]] for full documentation.

## Addons

Addons implement the `ITerminalAddon` interface:

```ts
interface ITerminalAddon {
  activate(terminal: WebTerminal): void;
  dispose(): void;
}
```

Load addons via `terminal.loadAddon(addon)`.

### SearchAddon

```ts
import { SearchAddon } from '`@react-term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Search forward
const match = search.findNext('error', { caseSensitive: false, regex: true });
// match: { row, startCol, endCol } | null

// Search backward
search.findPrevious('error');

// Clear all highlights
search.clearSearch();

// Get all matches
const allMatches = search.getMatches();
```

`SearchOptions`:

| Option | Type | Default |
|--------|------|--------|
| `caseSensitive` | `boolean` | `false` |
| `wholeWord` | `boolean` | `false` |
| `regex` | `boolean` | `false` |

The addon calls `terminal.setHighlights()` to render match highlights in the current renderer. The current match is highlighted differently from other matches.

### WebLinksAddon

```ts
import { WebLinksAddon } from '`@react-term/web`';

// Default handler opens URLs in a new tab
const links = new WebLinksAddon();

// Custom handler
const links = new WebLinksAddon((url) => myRouter.navigate(url));

terminal.loadAddon(links);
```

Detects `(redacted) and `https://` URLs using a regex. On `mousemove`, scans visible rows and updates the cursor to `pointer` when hovering a link. On `click`, invokes the handler with the matched URL. Trailing punctuation (`.`, `,`, `;`, `:`, `!`, `)`, `?`, `'`) is trimmed from detected URLs.

### FitAddon

```ts
import { FitAddon } from '`@react-term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Resize terminal to fill its container
fit.fit();

// Preview what dimensions would result
const dims = fit.proposeDimensions(); // { cols, rows } | null
```

Computes `cols` and `rows` from the container's client dimensions divided by the renderer's cell size. Only resizes if the computed dimensions differ from the current ones.
