react-term uses an off-main-thread architecture that keeps the VT parser and (optionally) the renderer out of the browser's main thread, ensuring terminal I/O never blocks user interaction.

## System Overview

The following diagram shows the three-layer data flow from PTY input to pixels on screen.

```mermaid
flowchart LR
  PTY["PTY / WebSocket"] --> MW["Parser Worker\n(VTParser + BufferSet)"]
  MW -- SharedArrayBuffer --> RW["Render Worker\n(WebGL2 / OffscreenCanvas)"]
  MW -- "flush msg" --> MT["Main Thread\n(React + DOM events)"]
  RW --> C["(canvas)"]
  MT --> C
```

**Parser Worker** — runs [`VTParser`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/parser/index.ts) and `BufferSet`. It writes decoded cell data directly into the SharedArrayBuffer and sets dirty-row bits using `Atomics.store`.

**Render Worker** — runs on an `OffscreenCanvas`. It reads the shared cell grid and dirty bits each frame, then issues two WebGL2 draw calls: one for backgrounds, one for foreground glyphs.

**Main Thread** — handles DOM events (keyboard, mouse, resize) and React component lifecycle. It never touches terminal data directly.

## Rendering Strategies

react-term auto-detects the best strategy at startup:

| Strategy | Requirements | Parser location | Renderer location |
|----------|-------------|-----------------|-------------------|
| **Full Worker** | SAB + OffscreenCanvas | Web Worker | Render Worker (OffscreenCanvas) |
| **Parser Worker** | SAB only | Web Worker | Main Thread (WebGL2) |
| **Main Thread** | None | Main Thread | Main Thread (Canvas 2D) |

See [[Rendering]] for the full decision tree and implementation details.

## SharedArrayBuffer Cell Grid

[`CellGrid`](https://github.com/rahulpandita/react-term/blob/main/packages/core/src/cell-grid.ts) backs the terminal display in a contiguous `SharedArrayBuffer` (or `ArrayBuffer` fallback). Each cell occupies 2 × `Uint32`:

```
Word 0: [0-20] codepoint  [21] fg-is-rgb  [22] bg-is-rgb  [23-30] fg-index  [31] dirty
Word 1: [0-7]  bg-index   [8] bold  [9] italic  [10] underline  [11] strikethrough
                          [12-13] underline-style  [14] inverse  [15] wide
```

A separate `Int32Array` (one element per row) holds dirty-row flags. The parser sets flags with `Atomics.store`; the renderer clears them with `Atomics.store` after each frame. This lock-free protocol avoids any mutex overhead.

The grid uses a **circular row buffer**: scrolling rotates a single integer offset instead of copying cell data, keeping full-screen scroll O(1).

## Worker Lifecycle

```mermaid
sequenceDiagram
  participant MT as Main Thread
  participant PW as Parser Worker
  participant RW as Render Worker
  MT->>PW: init(cols, rows, sharedBuffer?)
  MT->>RW: init(offscreenCanvas, sharedBuffer)
  loop Terminal data
    MT->>PW: write(chunk)
    PW->>PW: VTParser.parse()
    PW->>MT: flush(cursorData, isAlternate)
    MT->>RW: update(cursor, selection)
    RW->>RW: WebGL2 draw (2 calls)
  end
  MT->>PW: resize(cols, rows)
  MT->>RW: resize(cols, rows)
```

## Flow Control

[`WorkerBridge`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/worker-bridge.ts) applies a watermark scheme to prevent unbounded memory growth when the PTY produces data faster than the worker can parse it:

- **HIGH watermark** — 500 KB pending bytes: new writes are queued on the main thread
- **LOW watermark** — 100 KB pending bytes: queued writes are drained and forwarded

SAB-enabled paths transfer only cursor metadata back; non-SAB paths transfer the full cell buffer as a `Transferable ArrayBuffer`.
