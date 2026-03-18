react-term is designed around an off-main-thread architecture that keeps the DOM event loop free from both VT parsing and rendering work. The two core primitives that make this possible are a SharedArrayBuffer-backed cell grid and Web Workers for the parser and (optionally) the renderer.

## Overview

```mermaid
flowchart TD
    PTY["PTY / WebSocket"] -->|raw bytes| PW["Parser Worker\n(VT state machine)"]
    PW -->|writes cells| SAB["SharedArrayBuffer\n(CellGrid + dirty rows)"]
    PW -->|flush message| MT["Main Thread\n(DOM events, React coordination)"]
    SAB -->|reads cells| RW["Render Worker\n(OffscreenCanvas, WebGL2, glyph atlas)"]
    RW -->|composited frame| CV["(canvas) element"]
    MT <-->|cursor / selection / config| RW
    MT -->|input events| PTY
```

The main thread owns the DOM and React lifecycle but never processes terminal data — it only forwards bytes to the parser worker and relays configuration changes to the render worker.

## Rendering Strategies

react-term auto-detects the best available strategy at startup and can be overridden via the `renderMode` and `renderer` options.

| Strategy | Requirements | Description |
|----------|-------------|-------------|
| **Full Worker** | SAB + OffscreenCanvas | Parser and renderer both run in Web Workers; zero main-thread work per frame |
| **Parser Worker** | SAB | Parser runs in a worker, WebGL2 renderer runs on the main thread |
| **Main Thread** | None | Canvas 2D fallback; works in all browsers and environments |

## Design Decisions

### SharedArrayBuffer from Day One
The cell grid is allocated as a SharedArrayBuffer on browsers that support it, enabling zero-copy sharing between the parser worker, the render worker, and the main thread. Dirty row signaling uses `Atomics` for lock-free coordination.

### Alpha-Only Glyph Atlas
Glyphs are rasterized into the alpha channel of an OffscreenCanvas texture. The foreground color is applied at render time by the shader via multiplication. This means each glyph is stored once regardless of color, keeping the atlas compact.

### Table-Driven VT Parser
The VT parser implements the Paul Williams state machine with a pre-computed 14×256 lookup table (14 states × 256 byte values → Action). Parsing a byte is a single array lookup with no branching.

### React as Coordinator
React components create the terminal, pass configuration, and expose imperative handles. They never re-render in response to terminal data — all data flow is imperative and bypasses the React reconciler.

### Int32Array for Dirty Bits
`Atomics` requires typed arrays of at least 32-bit elements. Dirty row tracking therefore uses `Int32Array` rather than `Uint8Array`.

### Single WebGL Context for Multi-Pane
All panes in a `TerminalPane` layout share one WebGL context. Per-pane rendering uses `gl.scissor()` + `gl.viewport()` to isolate each pane's draw area. This avoids Chrome's 16-context limit.

### Watermark Flow Control
The `WorkerBridge` applies back-pressure to the input stream using a HIGH watermark of 500 KB and a LOW watermark of 100 KB. When the parser worker's queue exceeds the HIGH watermark, incoming writes are paused until it drains below the LOW watermark.
