`@react-term/web` is the browser-side orchestration layer of react-term. It wires together the parser, renderers, input handling, accessibility, and addons into the `WebTerminal` class.

**Source:** [`packages/web/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/web/src)

## WebTerminal

[`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) is the main orchestrator. It owns the canvas element, selects a rendering strategy at construction time, creates the `WorkerBridge` and/or `RenderBridge`, instantiates the `InputHandler`, and exposes the public `write`, `resize`, `loadAddon`, and `dispose` APIs.

The write data flow through the worker path:

```mermaid
sequenceDiagram
  participant App
  participant WebTerminal
  participant WorkerBridge
  participant ParserWorker
  participant CellGrid
  participant Renderer

  App->>WebTerminal: write(data)
  WebTerminal->>WorkerBridge: enqueue(data)
  WorkerBridge-->>WorkerBridge: flow control check
  WorkerBridge->>ParserWorker: postMessage(ArrayBuffer)
  ParserWorker->>CellGrid: write cells (SAB direct)
  ParserWorker-->>WorkerBridge: ack (rows dirty)
  WorkerBridge-->>WebTerminal: resume if paused
  CellGrid-->>Renderer: dirty rows trigger redraw
```

## WorkerBridge

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser worker lifecycle:

- **SAB mode** — when `SharedArrayBuffer` is available and the grid is shared, the worker receives the buffer pointer at init and writes cells directly into shared memory.
- **Transferable fallback** — when SAB is unavailable, parsed cell data is transferred back to the main thread via `Transferable` `ArrayBuffer` objects after each batch.
- **Flow control** — a high/low watermark scheme prevents unbounded queuing: data stops being sent to the worker when pending bytes exceed the high watermark and resumes when they drop below the low watermark. Watermarks are reset on resize.

## RenderBridge

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render worker:

- Detects `OffscreenCanvas` support via `canUseOffscreenCanvas()`.
- Transfers the canvas to the render worker so all WebGL2 calls happen off-thread.
- When `OffscreenCanvas` is unavailable, falls back to main-thread rendering.

## Canvas2DRenderer

[`Canvas2DRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/renderer.ts) is the universal fallback renderer. It draws cells using the 2D canvas API with per-cell `fillText` and `fillRect` calls. It supports the full `IRenderer` interface including highlight ranges for search results.

## WebGLRenderer

[`WebGLRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/webgl-renderer.ts) uses WebGL2 for high-performance rendering:

- **GlyphAtlas** — rasterizes glyphs on demand onto an alpha-only texture. Glyphs are keyed by codepoint, bold, and italic flags.
- **Instanced rendering** — each frame issues exactly two draw calls: one for background rectangles and one for foreground glyphs, both using `drawArraysInstanced`.
- **Per-instance data** — background instances carry position, size, and color; glyph instances carry atlas coordinates, position, and color multiplier.
- **SharedWebGLContext** — a single `WebGLContext` can be shared across multiple terminal panes (see below).

## InputHandler

[`InputHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/input-handler.ts) captures all user input:

- **Keyboard** — a hidden `(textarea)` captures keydown/keyup events. On mobile, this triggers the virtual keyboard. IME composition (CJK input) is handled correctly.
- **Mouse** — supports X10, VT200, drag, and any-event protocols with default and SGR encoding.
- **Touch** — tap to focus, pan to scroll, long-press to select, pinch to zoom via the shared `GestureHandler` from `@react-term/core`.
- **Clipboard** — bracketed paste (DEC mode 2004), copy tooltip for iOS.
- **Focus events** — sends focus/blur sequences when `sendFocusEvents` is enabled.

### Kitty Keyboard Protocol

`InputHandler` tracks Kitty flags set by the VTParser via `setKittyFlags(flags)`:

| Flag | Value | Effect |
|------|-------|--------|
| Disambiguate | 1 | Ambiguous keys use CSI u encoding (`keyToSequence`) |
| Report event types | 2 | Key sequences include `:eventType` suffix |

When **flag 2** (report event types) is active, the `:eventType` sub-parameter is appended to the modifier field of all enhanced sequences:

| Event | Trigger | Type | Example (Ctrl+a) |
|-------|---------|------|------------------|
| Press | keydown, `repeat=false` | 1 | `\x1b[97;5:1u` |
| Repeat | keydown, `repeat=true` | 2 | `\x1b[97;5:2u` |
| Release | keyup | 3 | `\x1b[97;5:3u` |

`keyToSequence(e)` now passes `e.repeat ? 2 : 1` as the event type to `_keyToSequenceKitty`. The new public method `keyUpToSequence(e)` produces release sequences (event type 3) and returns `null` when flag 2 is not set or when the key falls back to legacy encoding. A `keyup` listener on the textarea is registered when the handler is attached and cleaned up in `dispose()`.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) maintains a parallel DOM for screen readers:

- An off-screen container with `role="grid"` and `aria-label="Terminal output"` mirrors the visible terminal content.
- Each row is an element with `role="row"`, `aria-posinset`, and `aria-setsize`.
- A live region (`role="log"`, `aria-live="polite"`) announces new output at a throttled rate to avoid overwhelming screen readers.
- Updates are coalesced via a `setTimeout`-based throttle (`THROTTLE_MS`).

## SharedWebGLContext

[`SharedWebGLContext`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/shared-context.ts) allows multiple terminal panes to share one WebGL2 context, bypassing Chrome's per-page limit of 16 WebGL contexts:

- Each registered terminal provides its `CellGrid`, `CursorState`, and a viewport rectangle.
- Per-frame rendering uses `gl.viewport` and `gl.scissor` to partition the shared canvas into pane regions.
- Typically used by `TerminalPane` in `@react-term/react` for multi-pane split layouts.

## Addons

Addons implement the `ITerminalAddon` interface and are loaded via `terminal.loadAddon(addon)`.

### SearchAddon

[`SearchAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/search.ts) provides regex text search with highlighted matches:

```ts
import { SearchAddon } from '`@react-term/web`';

const search = new SearchAddon();
terminal.loadAddon(search);

// Find next match (returns SearchMatch | null)
const match = search.findNext('error', { caseSensitive: false, regex: true });

// Find previous match
search.findPrevious('error');

// Clear all highlights
search.clearHighlights();
```

`SearchOptions` fields:

| Field | Type | Description |
|-------|------|-------------|
| `caseSensitive` | `boolean` | Case-sensitive match |
| `regex` | `boolean` | Treat query as a regular expression |
| `wholeWord` | `boolean` | Match whole words only |

### WebLinksAddon

[`WebLinksAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/web-links.ts) auto-detects URLs in terminal output and makes them clickable:

```ts
import { WebLinksAddon } from '`@react-term/web`';

// Default handler opens URL in new tab
const links = new WebLinksAddon();
terminal.loadAddon(links);

// Custom click handler
const links = new WebLinksAddon((url) => myRouter.navigate(url));
terminal.loadAddon(links);
```

### FitAddon

[`FitAddon`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/addons/fit.ts) resizes the terminal to fill its container element:

```ts
import { FitAddon } from '`@react-term/web`';

const fit = new FitAddon();
terminal.loadAddon(fit);

// Fit to container (call after layout changes or window resize)
fit.fit();

// Query dimensions without applying
const dims = fit.proposeDimensions(); // { cols, rows } | null
```
