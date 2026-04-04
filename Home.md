A modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2.

## Overview

react-term provides a full-featured, off-main-thread terminal emulator for web and React Native applications. The VT parser runs in a Web Worker, writes into a SharedArrayBuffer cell grid, and an optional OffscreenCanvas render worker drives WebGL2 — leaving the main thread free for React coordination and DOM event handling.

## Key Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally runs in an OffscreenCanvas worker
- **WebGL2 renderer** — instanced rendering with an alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer cell grid** — zero-copy data sharing between parser and renderer workers
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SharedArrayBuffer is unavailable
- **React Native support** — touch-first input, Skia-based renderer, TurboModule-ready architecture
- **Multi-pane layouts** — single shared WebGL context shared across all panes, bypassing Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA grid attributes and screen reader support
- **Addons** — SearchAddon (regex), WebLinksAddon, FitAddon
- **Full VT100/ANSI** — SGR colors (16/256/RGB), bold/italic/underline, cursor control sequences, line editing, scroll regions, alternate buffer
- **OSC sequences** — OSC 4/7/8/10/11/12/52/104/133 callbacks for clipboard, hyperlinks, color query/set, shell integration
- **DCS handler framework** — `setDcsCallback` for custom DCS sequences; `setDcsTmuxCallback` for tmux passthrough
- **DEC mode 2026** — synchronized output render gating via `setSyncOutputCallback`
- **Bracketed paste** — DEC mode 2004 with injection-safe nested marker stripping
- **Kitty keyboard protocol** — complete support for all five enhancement flags (1: disambiguate, 2: event types, 4: alternate keys, 8: report all keys as escape codes, 16: report associated text) with push/pop stack and query support

## Quick Start

```tsx
import { useRef } from 'react';
import { Terminal } from '`@next_term/react`';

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

Write data to the terminal via the imperative handle:

```tsx
// Write VT data from the server
websocket.onmessage = (e) => termRef.current?.write(e.data);
```

## Packages

| Package | Description | Source | Tests | Total |
|---------|-------------|-------:|------:|------:|
| [`@next_term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| [`@next_term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| [`@next_term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React component, multi-pane layout | 451 | 106 | 557 |
| [`@next_term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |
| **Total** | | **11.0K** | **10.7K** | **21.7K** |

For setup instructions, see [[Getting Started|Getting-Started]]. For package-level documentation, see [[Architecture]].
