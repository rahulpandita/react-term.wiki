react-term uses an off-main-thread architecture that isolates VT parsing and rendering from the browser's main thread, ensuring UI interactions remain smooth even under heavy terminal output.

```
PTY / WebSocket
      |
[Parser Worker] --SharedArrayBuffer--> [Render Worker]
  VT state machine                       OffscreenCanvas
  Writes to SAB                          WebGL2 glyph atlas
  Dirty row bits                         2 draw calls/frame
      |                                        |
[Main Thread]                            (canvas) element
  DOM events only
  React coordination
```

## Rendering Strategies

react-term auto-detects the best strategy at runtime based on available browser APIs:

| Strategy | Requirements | Parser location | Renderer location |
|----------|-------------|-----------------|-------------------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker | OffscreenCanvas Worker |
| **Parser Worker** | SAB only | Web Worker | Main thread WebGL2 |
| **Main Thread** | None (universal) | Main thread | Main thread Canvas 2D |

The strategy can be overridden via `renderMode` and `useWorker` options. See [[Web-Package]] and [[React-Package]] for API details.

The following diagram shows the data flow across all three strategies:

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> MT["Main Thread\nWebTerminal"]
  MT -->|"useWorker=true"| PW["Parser Worker\nVTParser"]
  MT -->|"useWorker=false"| MP["Main Thread\nVTParser"]
  PW -->|"SharedArrayBuffer"| SAB["CellGrid SAB\ncell data + dirty bits"]
  MP -->|"ArrayBuffer"| SAB
  SAB -->|"renderMode=offscreen"| RW["Render Worker\nWebGL2"]
  SAB -->|"renderMode=main"| MR["Main Thread\nWebGL2 / Canvas 2D"]
  RW --> Canvas["(canvas)"]
  MR --> Canvas
```

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the core shared data structure. It allocates a `SharedArrayBuffer` (falling back to `ArrayBuffer` when SAB is unavailable) with the following layout:

| Region | Type | Description |
|--------|------|-------------|
| Cell data | `Uint32Array` | 2 × `Uint32` per cell — codepoint, colors, SGR attributes |
| Dirty rows | `Int32Array` | One entry per row; non-zero means row needs repaint |
| RGB color table | `Uint32Array` | 512 entries — 256 foreground + 256 background true-color values |
| Cursor data | `Int32Array` | 4 entries: row, col, visible, style |
| Row offset | `Int32Array` | Single value for circular row buffer — enables O(1) full-screen scroll |

**Cell packing (Word 0):** bits 0–20 = Unicode codepoint; bit 21 = fg-is-RGB; bit 22 = bg-is-RGB; bits 23–30 = fg palette index; bit 31 = dirty flag.

**Cell packing (Word 1):** bits 0–7 = bg palette index; bit 8 = bold; bit 9 = italic; bit 10 = underline; bit 11 = strikethrough; bits 12–13 = underline style; bit 14 = inverse; bit 15 = wide character.

## Worker Lifecycle

```mermaid
sequenceDiagram
  participant MT as Main Thread
  participant PW as Parser Worker
  participant RW as Render Worker
  MT->>PW: new Worker() + postMessage(SAB, options)
  MT->>RW: transferControlToOffscreen(canvas)
  RW->>RW: WebGL2 init + glyph atlas build
  loop PTY data
    MT->>PW: write(Uint8Array)
    PW->>PW: VT parse → write SAB cells
    PW-->>MT: flush {dirtyRows, cursor, isAlternate}
    MT->>RW: render(cursor, selection)
    RW->>RW: scan dirty rows → 2 draw calls
  end
```

## Flow Control

`WorkerBridge` implements a watermark scheme to prevent memory growth when PTY output arrives faster than the parser can consume it:

- **High watermark** — 500 KB pending bytes: stops sending new writes to the parser worker
- **Low watermark** — 100 KB pending bytes: resumes sending buffered writes

Buffered writes are queued in memory and drained as the worker processes them.

## Sub-package Documentation

- [[Core Package|Core-Package]] — `@next_term/core`: `CellGrid`, `VTParser`, `Buffer`, `BufferSet`
- [[Web Package|Web-Package]] — `@next_term/web`: `WebTerminal`, renderers, `WorkerBridge`, addons
- [[React Package|React-Package]] — `@next_term/react`: `Terminal` and `TerminalPane` components
- [[Native Package|Native-Package]] — `@next_term/native`: `NativeTerminal`, Skia renderer, gestures
