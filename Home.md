react-term is a modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2.

## Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally runs on OffscreenCanvas, keeping the main thread free for DOM events
- **WebGL2 renderer** — instanced rendering with an alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and renderer workers
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SharedArrayBuffer is unavailable
- **React Native support** — touch-first input, Skia renderer, TurboModule-ready architecture
- **Multi-pane** — single shared WebGL context across all pane instances (bypasses Chrome's 16-context limit)
- **Accessibility** — parallel DOM with ARIA attributes, live region announcements, screen reader support
- **Addons** — SearchAddon (regex), WebLinksAddon, FitAddon
- **Full VT100/ANSI** — SGR (16/256/RGB colors, bold, italic, underline, inverse), cursor control, scroll regions, alternate buffer
- **OSC support** — OSC 52 clipboard, OSC 4 color palette, OSC 7 current working directory

## Quick Start

```tsx
import { useRef } from 'react';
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

## Architecture Overview

The [[Architecture]] page describes the three rendering strategies in detail. At a glance:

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

See [[Getting-Started]] to begin using react-term in your project.
