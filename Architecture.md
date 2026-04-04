react-term is designed around an off-main-thread architecture that keeps the main thread free for DOM event handling and React coordination. Terminal data flows from a PTY or WebSocket through a parser worker, a shared memory cell grid, and into a render worker that drives the canvas — all without touching the main thread.

## Rendering Strategies

react-term auto-detects the best strategy at startup:

| Strategy | Requirement | Parser | Renderer |
|----------|-------------|--------|----------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker | Render Worker (OffscreenCanvas) |
| **Parser Worker** | SAB only | Web Worker | Main thread (WebGL2) |
| **Main Thread** | None | Main thread | Main thread (Canvas 2D) |

## Data Flow

The following diagram shows how data moves from input to pixels:

```mermaid
flowchart LR
  PTY[PTY / WebSocket]
  MW[Parser Worker\nVTParser + BufferSet]
  SAB[SharedArrayBuffer\nCellGrid + dirty bits]
  RW[Render Worker\nWebGL2 glyph atlas]
  CANVAS[canvas element]
  MT[Main Thread\nDOM events · React]

  PTY -->|raw bytes| MW
  MW -->|cell writes| SAB
  SAB -->|dirty row bits| RW
  RW -->|draw calls| CANVAS
  MT -->|resize · theme| MW
  MT -->|resize · theme| RW
```

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is a single `SharedArrayBuffer` divided into sections:

- **Cell data** — `cols × rows × 2 × Uint32` (two 32-bit words per cell)
- **Dirty rows** — `Int32Array[rows]`, written with `Atomics.store`, read by the render worker
- **RGB colors** — `Uint32Array[512]` for truecolor lookups
- **Cursor data** — `Int32Array[4]` for row, col, visible, style
- **Row offset** — `Int32Array[1]` for O(1) circular-buffer scroll

Each cell packs its codepoint, foreground/background indexes (or RGB flags), and attributes into two 32-bit words, avoiding heap allocation during rendering.

## Worker Lifecycle

The [`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser worker:

1. On init, the shared buffer is transferred to the worker via `postMessage`.
2. A watermark scheme pauses writes when pending bytes exceed **500 KB** (high watermark) and resumes below **100 KB** (low watermark).
3. When SAB is unavailable, cell data is transferred back as a `Transferable ArrayBuffer` on each flush.

The [`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render worker:

1. The `HTMLCanvasElement` is transferred to the worker via `transferControlToOffscreen()`.
2. Cursor and selection updates are relayed with lightweight `postMessage` calls.
3. Theme, font, and resize changes are forwarded as typed messages.

## Sub-packages

- [[Core Package|Core-Package]] — cell grid, buffer, VT parser
- [[Web Package|Web-Package]] — renderers, workers, addons
- [[React Package|React-Package]] — React components
- [[Native Package|Native-Package]] — React Native components
