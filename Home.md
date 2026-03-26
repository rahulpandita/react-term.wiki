react-term is a modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2 for maximum performance and responsiveness.

## Overview

Off-main-thread architecture keeps the main thread free for React coordination: the VT parser runs in a dedicated Web Worker, rendering optionally moves to an OffscreenCanvas render worker, and the cell grid is shared via SharedArrayBuffer with zero-copy access.

## Features

| Feature | Details |
|---------|--------|
| Off-main-thread | VT parser in Web Worker; rendering optionally on OffscreenCanvas |
| WebGL2 renderer | Instanced rendering with alpha-only glyph atlas, 2 draw calls per frame |
| SharedArrayBuffer | Zero-copy cell grid shared between parser and renderer workers |
| Canvas 2D fallback | Automatic degradation when WebGL2 or SAB unavailable |
| React Native | Touch-first input, Skia renderer, TurboModule-ready |
| Multi-pane | Single shared WebGL context (bypasses Chrome's 16-context limit) |
| Accessibility | Parallel DOM with ARIA attributes, screen reader support |
| Addons | Search (regex), web links, fit |
| VT100/ANSI | SGR colors, cursor control, line/char editing, scroll regions, alternate buffer |
| OSC 52 | Clipboard read/write via `setOsc52Callback` |
| OSC 4 / 104 | Color palette set/query/reset via `setOsc4Callback` / `setOsc104Callback` |
| OSC 7 | Shell working-directory notification via `setOsc7Callback` |
| OSC 8 | Clickable hyperlinks via `setOsc8Callback` |
| OSC 10/11/12 | Dynamic foreground/background/cursor color query/set |
| OSC 133 | Shell integration (FinalTerm semantic prompts) via `setOsc133Callback` |
| Bracketed paste | DEC mode 2004 with injection-safe marker stripping — nested `ESC[200~`/`ESC[201~` sequences are stripped automatically in `sendPastedText()` to prevent terminal injection attacks |
| DEC mode 2026 | Synchronized output render gating — `setSyncOutputCallback` pauses/resumes the main-thread render loop for flicker-free batch updates |

## Quick Start

```tsx
import { Terminal } from '`@react-term/react`';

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
|---------|------------|-------:|------:|------:|
| `@react-term/core` | Cell grid, VT parser, buffer management | 2.7K | 6.7K | 9.4K |
| `@react-term/web` | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K | 9.7K |
| `@react-term/react` | React component, multi-pane layout | 451 | 106 | 557 |
| `@react-term/native` | React Native, gesture/keyboard, Skia | 1.0K | 944 | 2.0K |
| **Total** | | **11.0K** | **10.7K** | **21.7K** |

## Learn More

- [[Architecture]] — off-main-thread design, SharedArrayBuffer cell grid, worker lifecycle
- [[Getting-Started]] — installation, cross-origin isolation, connecting to PTY/WebSocket
- [[Rendering]] — WebGL2, Canvas 2D, OffscreenCanvas, strategy auto-detection
- [[Accessibility]] — ARIA parallel DOM, screen reader support
- [[Contributing]] — monorepo setup, running tests, code style
