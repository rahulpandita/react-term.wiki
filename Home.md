react-term is a modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2.

## Features

- **Off-main-thread parsing** — VT parser runs in a Web Worker; rendering optionally runs in an OffscreenCanvas worker, leaving the main thread for DOM events
- **WebGL2 renderer** — instanced rendering with an alpha-only glyph atlas; 2 draw calls per frame (backgrounds + glyphs)
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and render workers
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SharedArrayBuffer is unavailable
- **React Native** — touch input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context across all panes; batched O(1) rendering bypasses Chrome's 16-context limit
- **Accessibility** — parallel ARIA DOM with live region, screen reader support
- **Addons** — SearchAddon (regex), WebLinksAddon (clickable URLs), FitAddon (auto-resize)
- **Full VT100/ANSI** — SGR 16/256/RGB, cursor control, scroll regions, alternate buffer
- **OSC sequences** — clipboard (52), palette (4/104), hyperlinks (8), CWD (7), dynamic colors (10/11/12), shell integration (133)
- **Kitty keyboard protocol** — disambiguate, event types, alternate keys, associated text
- **DCS** — device control strings, tmux passthrough
- **Synchronized output** — DEC mode 2026 render gating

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

## Packages

| Package | Description | Source |
|---------|-------------|--------|
| [`@next_term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid (SAB), VT parser, buffer management | [`packages/core/`](https://github.com/rahulpandita/react-term/tree/main/packages/core) |
| [`@next_term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, Web Workers, addons | [`packages/web/`](https://github.com/rahulpandita/react-term/tree/main/packages/web) |
| [`@next_term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React components: `Terminal`, `TerminalPane` | [`packages/react/`](https://github.com/rahulpandita/react-term/tree/main/packages/react) |
| [`@next_term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native: touch input, Skia renderer, TurboModule | [`packages/native/`](https://github.com/rahulpandita/react-term/tree/main/packages/native) |

## Learn More

- [[Architecture]] — off-main-thread design, SharedArrayBuffer cell grid, worker lifecycle
- [[Getting-Started]] — installation, cross-origin isolation headers, connecting to PTY/WebSocket
- [[Rendering]] — WebGL2, Canvas 2D, OffscreenCanvas, strategy auto-detection
- [[Accessibility]] — ARIA parallel DOM, screen reader support
- [[Contributing]] — monorepo setup, running tests, code style
