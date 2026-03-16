react-term is a modern terminal emulator for React and React Native, built from the ground up with Web Workers, SharedArrayBuffer, and WebGL2.

## Features

- **Off-main-thread architecture** — VT parser runs in a Web Worker; rendering optionally on OffscreenCanvas, leaving the main thread for DOM events only
- **WebGL2 renderer** — instanced rendering with alpha-only glyph atlas, 2 draw calls per frame
- **SharedArrayBuffer** — zero-copy cell grid shared between parser and renderer workers
- **Canvas 2D fallback** — automatic degradation when WebGL2 or SharedArrayBuffer is unavailable
- **React Native support** — touch-first input, Skia renderer, TurboModule-ready
- **Multi-pane** — single shared WebGL context bypasses Chrome's 16-context limit
- **Accessibility** — parallel DOM with ARIA attributes and screen reader support
- **Addons** — search (regex), web links, fit
- **Full VT100/ANSI** — SGR (16/256/RGB colors, bold, italic, underline, inverse), cursor control, scroll regions, alternate buffer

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
| `@react-term/core` | Cell grid, VT parser, buffer management | 2.1K | 4.9K | 7.1K |
| `@react-term/web` | Canvas 2D, WebGL2, workers, addons | 6.7K | 2.4K | 9.1K |
| `@react-term/react` | React component, multi-pane layout | 445 | 8 | 453 |
| `@react-term/native` | React Native, gesture/keyboard, Skia | 979 | 872 | 1.9K |
| **Total** | | **10.2K** | **8.2K+** | **18.5K+** |

## Architecture

The three-layer off-main-thread design keeps the main thread free for React coordination and DOM events:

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

See [[Architecture]] for a detailed breakdown of each layer.

## Rendering Strategies

react-term auto-detects the best available strategy at startup:

| Strategy | Requires | Description |
|----------|----------|-------------|
| **Full Worker** | SAB + OffscreenCanvas | Parser and render loop both off main thread |
| **Parser Worker** | SAB only | Parser off main thread; WebGL2 on main thread |
| **Main Thread** | Nothing | Canvas 2D fallback; works everywhere |

See [[Rendering]] for the full decision tree.

## Multi-Pane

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

All panes share a single WebGL context to stay within Chrome's 16-context cap. The `collectPaneIds` utility performs a depth-first traversal of any `PaneLayout` tree:

```ts
import { collectPaneIds } from '`@react-term/react`';

const ids = collectPaneIds(layout);
// => ['left', 'top-right', 'bottom-right']
```

## Addons

```tsx
import { SearchAddon, WebLinksAddon, FitAddon } from '`@react-term/web`';

const searchAddon = new SearchAddon();
terminal.loadAddon(searchAddon);

searchAddon.findNext('error', { caseSensitive: false, regex: true });
```

See [[Web-Package#Addons]] for full addon documentation.

## Design Decisions

- **SharedArrayBuffer from day one** — zero-copy sharing between workers with Atomics for lock-free dirty signaling
- **Alpha-only glyph atlas** — color applied at render time via shader multiplication (Warp/Zed pattern), avoids duplicating glyphs per color
- **Table-driven VT parser** — Paul Williams state machine with pre-computed 14×256 lookup table
- **React as coordinator** — never re-renders on terminal data, only on config changes
- **Int32Array for dirty bits** — Atomics requires ≥32-bit typed arrays
- **Single WebGL context for multi-pane** — `gl.scissor()` + `gl.viewport()` per pane
- **Watermark flow control** — HIGH=500 KB/LOW=100 KB prevents unbounded memory growth
