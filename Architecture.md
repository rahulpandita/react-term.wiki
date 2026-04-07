react-term uses an off-main-thread architecture where the VT parser and WebGL2 renderer each run in dedicated Web Workers, leaving the main thread responsible only for DOM event handling and React coordination.

## Rendering Strategies

The strategy is selected at construction time based on feature availability:

```mermaid
flowchart LR
  A["Start"] --> B{SAB available?}
  B -- No --> C[Main Thread\nCanvas 2D]
  B -- Yes --> D{OffscreenCanvas\navailable?}
  D -- No --> E[Parser Worker\n+ Main Thread WebGL2]
  D -- Yes --> F[Full Worker\nParser + Render Worker]
```

| Strategy | Condition | Parser | Renderer |
|----------|-----------|--------|----------|
| Full Worker | SAB + OffscreenCanvas | `parser-worker.ts` via WorkerBridge | `render-worker.ts` via RenderBridge |
| Parser Worker | SAB only | `parser-worker.ts` via WorkerBridge | WebGL2 on main thread |
| Main Thread | fallback | inline VTParser | Canvas 2D on main thread |

## Data Flow

The following diagram shows the path from incoming PTY/WebSocket data to pixels on screen in **Full Worker** mode.

```mermaid
sequenceDiagram
  participant App as Application
  participant MT as Main Thread\n(WebTerminal)
  participant PW as Parser Worker\n(parser-worker.ts)
  participant SAB as SharedArrayBuffer\n(CellGrid)
  participant RW as Render Worker\n(render-worker.ts)
  participant Canvas as OffscreenCanvas

  App->>MT: write(data)
  MT->>PW: postMessage(data)
  PW->>SAB: write cells, mark dirty rows
  PW->>MT: flush message (cursor, title)
  MT->>RW: postMessage(update cursor)
  RW->>SAB: read dirty rows
  RW->>Canvas: WebGL2 draw calls
```

## SharedArrayBuffer Cell Grid

The `CellGrid` in [`packages/core/src/cell-grid.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central shared data structure:

- Backed by a `SharedArrayBuffer` when cross-origin isolation is active
- Each cell occupies **2 × Uint32** (8 bytes): one word for the Unicode codepoint and attributes, one for foreground/background RGB
- A `Uint8Array` dirty-rows bitmap tracks which rows changed since the last render frame
- Cursor position and visibility are stored in a separate SAB region read by both the parser and render workers

## Worker Lifecycle

### Parser Worker (`WorkerBridge`)

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the `parser-worker.ts` Web Worker:

- Sends `init` with the SAB reference (or falls back to Transferable `ArrayBuffer` when SAB is unavailable)
- Implements **flow control** with configurable high/low watermarks (2 MB / 512 KB by default) to prevent memory exhaustion when PTY output exceeds parse throughput
- Receives `flush` messages carrying updated cursor state, title changes, and alternate-screen switches
- Falls back to inline main-thread parsing on worker startup failure

### Render Worker (`RenderBridge`)

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the `render-worker.ts` Web Worker:

- Transfers the `HTMLCanvasElement` to the worker as an `OffscreenCanvas` via `transferControlToOffscreen()`
- Sends lightweight messages for cursor position, selection, theme changes, font changes, and resize events
- The render worker runs its own `requestAnimationFrame` loop at display refresh rate
- Receives `frame` messages reporting FPS; errors are reported back via `error` messages and trigger a fallback to main-thread rendering

### Main Thread Responsibilities

With Full Worker mode active, the main thread only:

- Handles keyboard, mouse, and touch events via `InputHandler`
- Manages the React component lifecycle
- Relays cursor state changes from the parser worker to the render worker
- Maintains the accessibility parallel DOM via `AccessibilityManager`
- Manages the scrollback viewport and scrollbar overlay
