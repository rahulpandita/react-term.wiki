The [`@react-term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) package is the browser runtime for react-term. It orchestrates the core engine, workers, renderers, input handling, accessibility, and addons.

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main entry point. It accepts an `HTMLElement` container and a `WebTerminalOptions` object, and manages the full terminal lifecycle.

### Constructor Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | 80 | Initial column count |
| `rows` | `number` | 24 | Initial row count |
| `fontSize` | `number` | 14 | Font size in pixels |
| `fontFamily` | `string` | Menlo/DejaVu/Consolas stack | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | 1000 | Scrollback line limit |
| `useWorker` | `boolean` | `true` when SAB available | Run parser in Web Worker |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render thread strategy |
| `onData` | `(data: Uint8Array) => void` | — | PTY input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC title change callback |

### Write Data Flow

The following sequence shows how PTY output moves from `WebTerminal.write()` through the worker pipeline to a rendered frame:

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant SAB as SharedArrayBuffer
  participant RenderWorker
  participant Canvas

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: write(data)
  WorkerBridge->>ParserWorker: postMessage({type:'write', data})
  ParserWorker->>SAB: setCell() + markDirty()
  ParserWorker->>WorkerBridge: postMessage({type:'flush', cursor})
  WorkerBridge->>WebTerminal: onFlush(isAlternate)
  WebTerminal->>RenderWorker: updateCursor(cursor)
  SAB->>RenderWorker: Atomics.load(dirtyRows)
  RenderWorker->>Canvas: drawElementsInstanced()
```

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser Web Worker:

- **SAB mode** — sends the `SharedArrayBuffer` to the worker at init; the worker writes directly, no data transfer per flush
- **Transferable fallback** — when SAB is unavailable, the worker transfers `ArrayBuffer` cell snapshots back via flush messages
- **Flow control** — tracks `pendingBytes`; pauses at `HIGH_WATERMARK` (500 KB), resumes at `LOW_WATERMARK` (100 KB). Queues writes while paused.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render Web Worker:

- Transfers an `OffscreenCanvas` to the worker at startup (one-time transfer)
- Relays cursor and selection updates via `postMessage`
- Handles configuration messages: theme, font, resize
- Reports FPS from the worker via `onFps` callback

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) listens to keyboard and pointer events on the canvas element. It translates key presses to VT sequences (matching the same key table as `@react-term/native`'s `KeyboardHandler`) and emits them via the `onData` callback.

## SharedWebGLContext

For multi-pane layouts, `SharedWebGLContext` allows multiple `WebTerminal` instances to share a single `WebGLRenderingContext`. This bypasses Chrome's 16-context cap by using `gl.scissor()` and `gl.viewport()` to isolate each pane's draw area.

## Addons

Addons extend `WebTerminal` without modifying its core. Each addon implements the `ITerminalAddon` interface:

```ts
interface ITerminalAddon {
  activate(terminal: WebTerminal): void;
  dispose(): void;
}
```

Load addons via the imperative handle:

```ts
const searchAddon = new SearchAddon();
terminal.loadAddon(searchAddon);
```

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex-capable text search across the visible grid.

```ts
import { SearchAddon } from '`@react-term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match (wraps around)
const match = search.findNext('error', { caseSensitive: false, regex: true });
// match: { row, startCol, endCol } | null

// Find previous match
search.findPrevious('error');

// Get all current matches
const all = search.getMatches();

// Clear highlights
search.clearSearch();
```

| Option | Default | Description |
|--------|---------|-------------|
| `caseSensitive` | `false` | Case-sensitive matching |
| `wholeWord` | `false` | Whole-word boundary matching |
| `regex` | `false` | Treat query as a regular expression |

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) detects `(redacted) and `https://` URLs in the terminal and makes them clickable.

```ts
import { WebLinksAddon } from '`@react-term/web`';

// Default handler: window.open(url, '_blank')
const links = new WebLinksAddon();
terminal.loadAddon(links);

// Custom handler
const links = new WebLinksAddon((url) => {
  myRouter.navigate(url);
});
```

Trailing punctuation (`.`, `,`, `;`, etc.) is trimmed from detected URLs. The addon updates the cursor style to `pointer` when hovering over a link.

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) resizes the terminal to fill its container element.

```ts
import { FitAddon } from '`@react-term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Resize terminal to container
fit.fit();

// Or just get the proposed dimensions
const dims = fit.proposeDimensions();
// dims: { cols, rows } | null
```
