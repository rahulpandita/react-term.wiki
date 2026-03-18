react-term's core design principle is that the VT parser and renderer never block the browser's main thread. This page describes how that is achieved.

## Off-Main-Thread Design

The following diagram shows the full data flow from a PTY or WebSocket through to pixels on screen.

```mermaid
flowchart LR
  PTY["PTY / WebSocket"]
  PW["Parser Worker\nVTParser\nstate machine"]
  SAB["SharedArrayBuffer\nCellGrid\ndirty row bits"]
  RW["Render Worker\nWebGL2 glyph atlas\n2 draw calls/frame"]
  MT["Main Thread\nDOM events\nReact coordination"]
  C["(canvas)"]

  PTY -->|"raw bytes"| MT
  MT -->|"Transferable ArrayBuffer"| PW
  PW -->|"writes cells"| SAB
  SAB -->|"reads dirty rows"| RW
  RW --> C
  MT -->|"resize / theme / cursor"| RW
```

## Rendering Strategies

react-term auto-detects the best strategy at startup:

| Strategy | Requirement | Parser | Renderer |
|----------|------------|--------|----------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker | Render Worker (OffscreenCanvas) |
| **Parser Worker** | SAB only | Web Worker | Main thread WebGL2 |
| **Main Thread** | None (universal fallback) | Main thread | Main thread Canvas 2D |

> **Note:** SharedArrayBuffer requires [cross-origin isolation headers](Getting-Started#Configuration) (`COOP`/`COEP`). Without them, react-term falls back to the Parser Worker or Main Thread strategy automatically.

## SharedArrayBuffer Cell Grid

The [`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) is the central shared data structure. It is backed by a `SharedArrayBuffer` (when available) so both the parser worker and the render worker can read and write cells without copying.

Each cell occupies 2 × `Uint32` (8 bytes):

| Word | Bits | Content |
|------|------|---------|
| Word 0 | 0–20 | Unicode codepoint |
| Word 0 | 21 | fg-is-RGB flag |
| Word 0 | 22 | bg-is-RGB flag |
| Word 0 | 23–30 | fg palette index |
| Word 0 | 31 | (reserved) |
| Word 1 | 0–7 | bg palette index |
| Word 1 | 8–15 | attribute flags (bold, italic, underline, strikethrough, inverse, hidden) |
| Word 1 | 16–31 | (reserved) |

Dirty-row tracking uses an `Int32Array` aligned alongside the cell data. `Atomics.store` and `Atomics.load` provide lock-free signaling between workers.

## Worker Lifecycle

```mermaid
sequenceDiagram
  participant MT as Main Thread
  participant PW as Parser Worker
  participant RW as Render Worker

  MT->>PW: init {cols, rows, sharedBuffer?}
  MT->>RW: init {canvas (OffscreenCanvas), sharedBuffer, cols, rows}
  loop PTY data
    MT->>PW: write {data: ArrayBuffer}
    PW->>PW: parse VT sequences, update SAB
    PW-->>MT: flush {cursor, bytesProcessed, isAlternate}
    MT->>RW: update {cursor, selection}
    RW->>RW: read dirty rows from SAB, draw frame
  end
  MT->>PW: dispose
  MT->>RW: dispose
```

## Flow Control

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) implements a watermark scheme to prevent unbounded memory growth when PTY output arrives faster than the worker can parse it:

- **HIGH_WATERMARK** — 500 KB pending: pause sending new writes, buffer locally
- **LOW_WATERMARK** — 100 KB pending: resume sending from the local buffer

This keeps memory bounded while allowing the parser worker to catch up.

## Main Thread Responsibilities

In Full Worker mode the main thread handles only:
- DOM keyboard / mouse events (via `InputHandler`)
- React prop changes (theme, font, resize)
- Routing PTY data to the parser worker
- Applying flush acknowledgements (cursor updates)
- Accessibility tree updates
