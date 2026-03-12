react-term uses a layered off-main-thread architecture. The main thread handles only DOM events and React coordination; all VT parsing and (optionally) all rendering happen in Web Workers, communicating via a SharedArrayBuffer cell grid.

The following diagram shows the default full-worker data flow:

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> WT["Main Thread\nWebTerminal"]
  WT -->|write bytes| WB["Parser Worker\nWorkerBridge"]
  WB -->|SAB write| SAB["SharedArrayBuffer\nCellGrid"]
  SAB -->|dirty rows| RW["Render Worker\nRenderBridge"]
  RW -->|draw| CV["OffscreenCanvas\nWebGL2"]
  WT -->|DOM events| IH["InputHandler"]
  IH -->|key data| PTY
```

## Rendering Strategies

react-term auto-detects the best rendering strategy at initialization:

| Strategy | Requirements | Parser location | Renderer location |
|----------|-------------|-----------------|-------------------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker (WorkerBridge) | Web Worker (RenderBridge) |
| **Parser Worker** | SAB only | Web Worker (WorkerBridge) | Main thread (WebGL2 or Canvas 2D) |
| **Main Thread** | none (universal fallback) | Main thread (VTParser) | Main thread (Canvas 2D) |

The strategy is selected automatically unless overridden via `renderMode` and `useWorker` options on `WebTerminal`.

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central data structure. When SharedArrayBuffer is available it allocates a single contiguous `SharedArrayBuffer` holding:

- **Cell data** — `cols × rows × 2` Uint32 words encoding codepoint, fg/bg color indices, and attributes per cell
- **Dirty row bits** — one `Int32` per row, written atomically by the parser and read by the renderer
- **RGB color palette** — 512-entry Uint32 array for truecolor values
- **Cursor data** — 4 Int32 words (`row`, `col`, `visible`, `style`) written atomically by the parser

Using `Atomics` for dirty signaling and cursor updates means the parser and renderer workers can operate on the same buffer with no copying or locking.

## Package Relationships

```mermaid
flowchart LR
  core["`@react-term/core`\nCellGrid, Buffer, VTParser"] --> web
  core --> native
  web["`@react-term/web`\nWebTerminal, renderers, workers"] --> react
  core --> react
  react["`@react-term/react`\nTerminal, TerminalPane"]
  native["`@react-term/native`\nNativeTerminal, SkiaRenderer"]
```

## Key Design Decisions

- **SharedArrayBuffer from day one** — enables zero-copy sharing between workers with `Atomics` for lock-free dirty signaling.
- **Alpha-only glyph atlas** — color is applied at render time via shader multiplication (Warp/Zed pattern), avoiding duplicate glyphs per color.
- **Table-driven VT parser** — Paul Williams state machine with a pre-computed 14×256 lookup table.
- **React as coordinator** — never re-renders on terminal data; only re-renders on config changes.
- **Int32Array for dirty bits** — `Atomics` requires ≥32-bit typed arrays.
- **Single WebGL context for multi-pane** — `gl.scissor()` + `gl.viewport()` per pane (Chrome caps at 16 contexts).
- **Watermark flow control** — HIGH=500 KB / LOW=100 KB prevents unbounded memory growth under fast PTY output.
