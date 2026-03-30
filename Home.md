react-term is a modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2. The VT parser runs off the main thread in a dedicated Web Worker; the renderer optionally moves to an OffscreenCanvas worker — leaving the main thread free for DOM events and React coordination.

## Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally on OffscreenCanvas
- **WebGL2 renderer** — instanced rendering with alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer cell grid** — zero-copy sharing between parser and renderer workers via `Atomics`
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SAB is unavailable
- **React Native support** — touch-first input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context bypasses Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA attributes, screen reader support
- **Addons** — regex search, auto-detecting web links, container fit
- **Full VT100/ANSI** — SGR (16/256/RGB colors, bold, italic, underline, inverse), cursor control, line/char editing, buffer scroll, character repeat, ESC sequences, scroll regions, alternate buffer
- **OSC 52** — clipboard read/write
- **OSC 4 / 104** — terminal color palette set/query/reset
- **OSC 7** — shell current working directory notification
- **OSC 8** — clickable hyperlinks
- **OSC 10/11/12** — dynamic foreground/background/cursor color query/set
- **OSC 133** — shell integration / semantic prompts (FinalTerm protocol)
- **Bracketed paste** — DEC mode 2004 with injection-safe marker stripping
- **DEC mode 2026** — synchronized output render gating
- **DCS handler framework** — `setDcsCallback` for fully-parsed DCS sequences
- **DCS tmux passthrough** — decodes and re-processes inner sequences
- **Kitty keyboard protocol** — flags bitfield, push/pop stack

## Quick Start

```tsx
import { Terminal } from '`@react-term/react`';
import { useRef } from 'react';

function App() {
  const termRef = useRef(null);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="monospace"
      onData={(data) =) websocket.send(data)}
    />
  );
}
```

## Packages

| Package | Description | Source | Tests | Total |
|---------|-------------|-------:|------:|------:|
| [`@react-term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| [`@react-term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| [`@react-term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React component, multi-pane layout | 451 | 106 | 557 |
| [`@react-term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |
| **Total** | | **11.0K** | **10.7K** | **21.7K** |

## Architecture Overview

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

See [[Architecture]] for a detailed breakdown.

## Multi-Pane Example

```tsx
import { TerminalPane } from '`@react-term/react`';

(TerminalPane
  layout={{
    type: 'horizontal',
    children: [
      { type: 'single', id: 'left' },
      { type: 'vertical', children: [
        { type: 'single', id: 'top-right' },
        { type: 'single', id: 'bottom-right' },
      ]},
    ],
    sizes: [0.5, 0.5],
  }}
  onData={(paneId, data) =) connections[paneId].send(data)}
/>
```

## Design Decisions

- **SharedArrayBuffer from day one** — enables zero-copy sharing between workers with `Atomics` for lock-free dirty signaling
- **Alpha-only glyph atlas** — color applied at render time via shader multiplication (Warp/Zed pattern), avoids duplicating glyphs per color
- **Table-driven VT parser** — Paul Williams state machine with pre-computed 14×256 lookup table; CSI read-ahead bypass for common sequences
- **React as coordinator** — never re-renders on terminal data, only on config changes
- **Int32Array for dirty bits** — `Atomics` requires ≥32-bit typed arrays
- **Single WebGL context for multi-pane** — `gl.scissor()` + `gl.viewport()` per pane (Chrome caps at 16 contexts)
- **Watermark flow control** — HIGH=500 KB / LOW=100 KB prevents unbounded memory growth
