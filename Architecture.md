react-term uses an off-main-thread architecture to keep the main thread free for React coordination and DOM events. VT parsing and optional rendering are delegated to Web Workers, communicating with the main thread through a SharedArrayBuffer cell grid.

## System Overview

The following diagram shows the data flow from PTY/WebSocket input through to the rendered canvas:

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> MT["Main Thread\nDOM events, React"]
  MT -->|write()| WB["WorkerBridge"]
  WB -->|postMessage| PW["Parser Worker\nVTParser + BufferSet"]
  PW -->|writes cells| SAB["SharedArrayBuffer\nCellGrid"]
  PW -->|dirty rows| RW["Render Worker\nWebGL2 glyph atlas"]
  SAB -->|reads cells| RW
  RW --> CANVAS["(canvas)\nOffscreenCanvas"]
  MT -->|Canvas2D fallback| CANVAS
```

## Rendering Strategies

react-term auto-detects the best rendering strategy at startup based on browser capability:

| Strategy | Requirements | Parser location | Renderer location |
|----------|-------------|-----------------|-------------------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker | Render Worker |
| **Parser Worker** | SAB only | Web Worker | Main thread (WebGL2) |
| **Main Thread** | None (universal fallback) | Main thread | Main thread (Canvas 2D) |

The selection is performed in [`WebTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/web-terminal.ts) at construction time and is transparent to the React component layer.

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central data structure. It allocates a single `SharedArrayBuffer` (or `ArrayBuffer` fallback) containing:

- **Cell data** — 2 × `Uint32` per cell, packed with codepoint, color indices, and SGR attributes
- **Dirty row bits** — `Int32Array` where each element is set when the corresponding row changes
- **RGB color table** — 512 entries for 256-color foreground and background values
- **Cursor data** — 4 × `Int32` for row, column, visibility, and cursor style
- **Row offset** — 1 × `Int32` for O(1) circular-buffer scrolling

The parser worker writes directly into the shared buffer. The renderer worker reads it without copying, and uses the dirty row bits to render only changed rows.

## Worker Lifecycle

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser worker:

- Starts the worker and transfers the SharedArrayBuffer on initialization
- Implements **flow control** with a 500 KB high-watermark and 100 KB low-watermark to prevent unbounded memory growth when the PTY produces data faster than the parser can consume it
- Falls back to main-thread parsing if the worker fails to start
- Applies flush messages (cursor position, alternate buffer flag) back to the main thread after each parse batch

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render worker:

- Transfers an `OffscreenCanvas` to the render worker at startup
- Relays cursor, selection, theme, font, and resize updates via `postMessage`
- Handles feature detection for `OffscreenCanvas` support

## Package Structure

- **[[Core Package|Core-Package]]** (`packages/core/`) — `CellGrid`, `BufferSet`, `VTParser`, shared types
- **[[Web Package|Web-Package]]** (`packages/web/`) — `WebTerminal`, workers, renderers, addons, `InputHandler`
- **[[React Package|React-Package]]** (`packages/react/`) — `Terminal`, `TerminalPane` React components
- **[[Native Package|Native-Package]]** (`packages/native/`) — `NativeTerminal`, `SkiaRenderer`, gesture/keyboard input
