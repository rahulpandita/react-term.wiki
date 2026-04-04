react-term is a modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2.

## Features

| Feature | Description |
|---------|-------------|
| Off-main-thread parsing | VT parser runs in a Web Worker; rendering on OffscreenCanvas |
| WebGL2 renderer | Instanced rendering with an alpha-only glyph atlas; 2 draw calls per frame |
| SharedArrayBuffer | Zero-copy cell grid shared between workers via Atomics |
| Canvas 2D fallback | Automatic degradation when WebGL2 or SAB is unavailable |
| React Native | Touch-first input, Skia renderer, TurboModule-ready architecture |
| Multi-pane | Single shared WebGL context that bypasses Chrome's 16-context limit |
| Accessibility | Parallel DOM with ARIA attributes for screen reader support |
| Addons | Search (regex), web links, fit |
| Full VT100/ANSI | SGR (16/256/RGB), cursor control, scroll regions, alternate buffer |
| OSC sequences | Clipboard (52), palette (4/104), hyperlinks (8), CWD (7), dynamic colors (10/11/12), shell integration (133) |
| DCS | Device control strings, tmux passthrough |
| Kitty keyboard protocol | Disambiguate, event types, alternate keys, push/pop stack |
| Bracketed paste | Injection-safe marker stripping |
| Synchronized output | DEC mode 2026 render gating |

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

| Package | Description | Source (LoC) | Tests (LoC) |
|---------|-------------|-------------:|------------:|
| [`@next_term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.7K | 6.7K |
| [`@next_term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.8K | 2.9K |
| [`@next_term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React component, multi-pane layout | 451 | 106 |
| [`@next_term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 1.0K | 944 |

For installation and setup, see [[Getting Started|Getting-Started]].

For architecture details, see [[Architecture]].
