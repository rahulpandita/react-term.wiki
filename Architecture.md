react-term uses an off-main-thread architecture where VT parsing and rendering run in dedicated Web Workers, with the main thread handling only DOM events and React coordination.

## System Overview

The following diagram shows the full data flow from PTY/WebSocket input through to rendered pixels:

```mermaid
flowchart LR
  subgraph Input
    PTY["PTY / WebSocket"]
  end
  subgraph Workers
    PW["Parser Worker\nVT state machine\nWrites to SAB"]
    RW["Render Worker\nWebGL2 glyph atlas\n2 draw calls/frame"]
  end
  subgraph MainThread["Main Thread"]
    MT["DOM events only\nReact coordination"]
  end
  SAB[("SharedArrayBuffer\nCellGrid + DirtyRows\nCursorData")]
  Canvas["(canvas) element"]

  PTY --> PW
  PW -->|writes cells| SAB
  PW -->|marks dirty rows| SAB
  SAB -->|reads cells| RW
  RW --> Canvas
  MT -->|resize / theme| PW
  MT -->|resize / theme| RW
```

## Three Rendering Strategies

react-term selects the optimal strategy based on browser capabilities detected at startup:

| Strategy | Requirements | Parser | Renderer |
|----------|-------------|--------|----------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker | Web Worker |
| **Parser Worker** | SAB only | Web Worker | Main thread WebGL2 |
| **Main Thread** | None (universal) | Main thread | Main thread Canvas 2D |

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central shared data structure. When SAB is available, it allocates a `SharedArrayBuffer` divided into four regions:

| Region | Type | Purpose |
|--------|------|---------|
| Cell data | `Uint32Array` | 2 × Uint32 per cell: codepoint, color indices, attributes |
| Dirty rows | `Int32Array` | One entry per row; set via `Atomics.store` |
| RGB colors | `Uint32Array` | 512-entry palette for RGB color mode |
| Cursor data | `Int32Array` | Row, col, visible, style (shared with render worker) |

The parser worker writes cell data and marks rows dirty using `Atomics.store`. The render worker reads dirty flags with `Atomics.load`, renders the affected rows, and clears them. This is lock-free: no mutex, no postMessage round-trip per frame.

## Worker Lifecycle

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) manages the parser worker's lifecycle on the main thread. It:

- Starts the worker with an `init` message carrying the SAB (or falls back to transferable `ArrayBuffer`)
- Applies watermark flow control (HIGH: 500 KB, LOW: 100 KB) to prevent unbounded memory growth when the PTY produces data faster than the worker can consume it
- Receives `flush` messages and applies cursor state; in non-SAB mode, also applies transferred cell data

[`RenderBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/render-bridge.ts) manages the render worker. It transfers an `OffscreenCanvas` to the worker at startup and relays cursor/selection updates and configuration changes (theme, font, resize).

## Package Responsibilities

| Package | Role |
|---------|------|
| `@react-term/core` | CellGrid, Buffer/BufferSet, VTParser — no DOM dependency |
| `@react-term/web` | WebTerminal orchestrator, renderers, workers, input, accessibility, addons |
| `@react-term/react` | Thin React wrapper around WebTerminal; multi-pane layout |
| `@react-term/native` | React Native variant with Skia renderer and touch/keyboard input |
