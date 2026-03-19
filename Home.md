A modern terminal emulator for React and React Native, built with Web Workers, SharedArrayBuffer, and WebGL2.

## Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally on OffscreenCanvas
- **WebGL2 renderer** — instanced rendering with alpha-only glyph atlas, only 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and renderer workers
- **Canvas 2D fallback** — automatic degradation when WebGL2/SAB unavailable
- **React Native support** — touch-first input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context bypasses Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA attributes, screen reader support
- **Addons** — search (regex), web links, fit
- **Full VT100/ANSI** — SGR (16/256/RGB colors, bold, italic, underline, inverse), cursor control, line/char editing, buffer scroll, alternate buffer
- **OSC 52** — clipboard read/write via `setOsc52Callback`
- **OSC 4** — terminal color palette set/query via `setOsc4Callback`
- **OSC 7** — shell current working directory notification via `setOsc7Callback`

## Quick Start

```bash
npm install `@react-term/react` `@react-term/web` `@react-term/core`
```

```tsx
import { Terminal, type TerminalHandle } from '`@react-term/react`';
import { useRef } from 'react';

export default function App() {
  const ref = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={ref}
      cols={80}
      rows={24}
      onData={(data) =) {
        // send data to your PTY/WebSocket
      }}
    />
  );
}
```

See [[Getting Started|Getting-Started]] for cross-origin isolation requirements and PTY/WebSocket integration.

## Packages

| Package | Description | Source / Tests |
|---|---|---|
| [`@react-term/core`](https://github.com/rahulpandita/react-term/tree/main/packages/core) | Cell grid, VT parser, buffer management | 2.7 K source / 6.7 K tests |
| [`@react-term/web`](https://github.com/rahulpandita/react-term/tree/main/packages/web) | Canvas 2D, WebGL2, workers, addons | 6.8 K / 2.9 K |
| [`@react-term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) | React component, multi-pane layout | 451 / 106 |
| [`@react-term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) | React Native, gesture/keyboard, Skia | 1.0 K / 944 |

## Architecture Overview

```
PTY / WebSocket
      │
      ▼
[Parser Worker]  ──SharedArrayBuffer──►  [Render Worker]
                                               │
                                        OffscreenCanvas

[Main Thread]  DOM events only
```

See [[Architecture|Architecture]] for details on the three rendering strategies and the SAB cell grid design.
