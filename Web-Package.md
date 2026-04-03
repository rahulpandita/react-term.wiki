The `@react-term/web` package ([`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)) provides the browser-side terminal engine: the main orchestrator, parser and render workers, two renderer backends, input handling, accessibility, and the addon system.

The following diagram shows the data flow when `WebTerminal.write()` is called:

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant SharedArrayBuffer
  participant RenderBridge
  participant RenderWorker

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: enqueue(data)
  WorkerBridge->>ParserWorker: postMessage(chunk)
  ParserWorker->>SharedArrayBuffer: write cells + set dirty bits
  ParserWorker-->>WorkerBridge: ack (flow control)
  WorkerBridge->>WebTerminal: onParserFlush()
  WebTerminal->>RenderBridge: requestRender(dirtyRows)
  RenderBridge->>RenderWorker: postMessage(renderRequest)
  RenderWorker->>SharedArrayBuffer: read cells
  RenderWorker-->>App: frame painted on OffscreenCanvas
```

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the central orchestrator. It owns the `CellGrid`, `WorkerBridge`, `RenderBridge`, `InputHandler`, and `AccessibilityManager` instances.

Key constructor options (`WebTerminalOptions`):

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `theme` | `Theme` | system default | Color theme |
| `useWorker` | `boolean` | `true` | Run parser on a Web Worker |
| `renderer` | `'webgl2'\|'canvas2d'\|'auto'` | `'auto'` | Renderer backend |
| `renderMode` | `'offscreen'\|'auto'` | `'auto'` | OffscreenCanvas vs main-thread render |
| `onData` | `(data: Uint8Array) => void` | — | Callback for PTY output |
| `onResize` | `(cols, rows) => void` | — | Callback on terminal resize |

Key methods:

```typescript
terminal.write(data: Uint8Array | string): void
terminal.resize(cols: number, rows: number): void
terminal.loadAddon(addon: ITerminalAddon): void
terminal.focus(): void
terminal.dispose(): void
```

`WebTerminal` keeps parser mode flags (`applicationCursorKeys`, `bracketedPaste`, `mouseProtocol`, `mouseEncoding`, `sendFocus`, `kittyFlags`) synchronized between the main thread `InputHandler` and the parser worker via `syncParserModes()`.

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the lifecycle of the parser Web Worker and implements **back-pressure flow control**.

- When `SharedArrayBuffer` is available the worker writes cell data directly into the shared grid buffer, eliminating a copy per frame.
- When SAB is unavailable, cell data is transferred back via `Transferable` `ArrayBuffer`.
- Write chunks are queued on the main thread and released to the worker only after the previous chunk is acknowledged, preventing runaway memory growth on high-throughput streams.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) transfers an `OffscreenCanvas` to a dedicated render worker and relays cursor/selection state and dirty-row notifications to that worker.

Feature detection via `canUseOffscreenCanvas()` checks for `OffscreenCanvas` support and `transferControlToOffscreen` availability. When unavailable, `WebTerminal` falls back to rendering on the main thread.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) uses the Canvas 2D API and is the universal fallback. It draws text cell-by-cell using `fillText`, handles wide characters, and supports the full color model. It runs on the main thread or inside a render worker depending on feature availability.

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses WebGL2 instanced rendering for high-throughput repaints:

- **GlyphAtlas** — an off-screen canvas caches rasterized glyphs keyed by codepoint + bold + italic. Atlas entries are uploaded as textures and reused across frames.
- **Instanced draw calls** — background rectangles and foreground glyphs are each drawn in a single `drawArraysInstanced` call regardless of terminal size.
- **Alpha-only texture** — glyph bitmaps are stored as single-channel alpha textures; foreground color is applied in the fragment shader, keeping VRAM usage low.

The renderer is created via `createRenderer()`, which returns a `WebGLRenderer` when WebGL2 is available and a `Canvas2DRenderer` otherwise.

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) captures keyboard, mouse, touch, and clipboard events and encodes them as terminal escape sequences.

**Keyboard input** uses a hidden `(textarea)` element (required for virtual keyboard support on iOS Safari and Android Chrome). The textarea is positioned behind the canvas so it is invisible but focusable.

**Mouse input** supports all standard protocols (`normal`, `button`, `any`, `sgr-ext`) via `setMouseProtocol()` and `setMouseEncoding()`.

**Touch input** is handled by the shared `GestureHandler` from `@react-term/core`, providing consistent tap-to-focus, pan-to-scroll, long-press-to-select, and pinch-to-zoom behavior on both web and native.

**Kitty keyboard protocol** is implemented via `setKittyFlags(flags: number)`. The four flags build on each other:

| Flag | Bit | Behaviour |
|------|-----|-----------|
| Disambiguate | `1` | Modifier + key combinations → `CSI codepoint ; modifier u` instead of legacy sequences |
| Report event types | `2` | Appends `:eventType` to the modifier field; enables `keyUpToSequence()` for key-release events |
| Report alternate keys | `4` | Appends shifted/base codepoints as sub-parameters when they differ from the primary codepoint |
| Report all keys | `8` | **Requires flag 1.** Encodes **all** key presses — including unmodified printable characters (`a` → `\x1b[97;1u`) and functional keys Enter (`\x1b[13;1u`), Tab (`\x1b[9;1u`), Backspace (`\x1b[127;1u`) — as CSI u sequences instead of their literal or legacy counterparts |

Flags are combined with bitwise OR: `setKittyFlags(1 | 2 | 8)` activates disambiguate + event types + all-keys encoding.

> **Note:** Flag 8 has no effect unless flag 1 (disambiguate) is also active.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a **parallel DOM** that mirrors terminal content for screen readers without affecting the visual canvas rendering.

- A container element with `role="grid"` and `aria-label="Terminal output"` holds one `role="row"` element per visible row.
- A live region with `role="log"` and `aria-live="polite"` announces new output; this is switched to `aria-live="assertive"` for high-priority notifications.
- Row elements are updated incrementally using dirty-row tracking, keeping DOM mutations proportional to changed output rather than the full terminal size.

## SharedWebGLContext

When multiple `WebTerminal` instances share the same page, each would normally claim its own WebGL context. Chrome limits pages to 16 WebGL contexts before silently discarding old ones. `SharedWebGLContext` addresses this by allocating a **single WebGL2 context** and sharing it across all `WebGLRenderer` instances in the same `TerminalPane` tree. This is coordinated through `@react-term/react`'s `TerminalPane` component.

## Addons

Addons are loaded via `terminal.loadAddon(addon)`, which calls `addon.activate(terminal)` and registers the addon for disposal with the terminal.

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides **regex text search** across visible terminal rows with highlighted match navigation.

```typescript
import { SearchAddon } from '`@react-term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match (supports caseSensitive, wholeWord, regex options)
const match = search.findNext('error', { caseSensitive: false });
// match: { row, startCol, endCol } | null

search.findPrevious('error');
search.clearSearch();
```

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) auto-detects `(redacted) and `https://` URLs in terminal output and makes them clickable.

```typescript
import { WebLinksAddon } from '`@react-term/web`';

const links = new WebLinksAddon((url) => {
  window.open(url, '_blank');
});
terminal.loadAddon(links);
```

URL detection trims trailing punctuation (`.`, `,`, `;`, `)`, etc.) that is unlikely to be part of the URL. Hover state is tracked to provide visual feedback.

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) resizes the terminal to fill its container element by computing the largest integer `cols`×`rows` that fits within the container's pixel dimensions.

```typescript
import { FitAddon } from '`@react-term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Resize to fill the container
fit.fit();

// Or inspect proposed dimensions without resizing
const dims = fit.proposeDimensions();
// dims: { cols: number, rows: number } | null

// Re-fit on window resize
window.addEventListener('resize', () => fit.fit());
```
