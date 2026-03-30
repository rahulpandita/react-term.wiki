The `@react-term/react` package wraps `WebTerminal` in idiomatic React components. It provides `Terminal` for single-instance use and `TerminalPane` for split-pane multi-terminal layouts. Source: [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src).

## Terminal Component

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is a `forwardRef` component that mounts a `WebTerminal` instance into a `(div)` container.

```tsx
import { Terminal, type TerminalHandle } from '`@react-term/react`';
import { useRef } from 'react';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      cols={80}
      rows={24}
      fontSize={14}
      fontFamily="'Menlo', monospace"
      theme={{ background: '#1e1e1e', foreground: '#d4d4d4' }}
      scrollback={1000}
      renderer="auto"
      renderMode="auto"
      useWorker={true}
      autoFit={true}
      onData={(data) =) socket.send(data)}
      onResize={({ cols, rows }) => pty.resize(cols, rows)}
      onTitleChange={(title) => (document.title = title)}
      className="my-terminal"
      style={{ height: '100vh' }}
    />
  );
}
```

### TerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `fontSize` | `number` | `16` | Font size in pixels |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Scrollback line limit |
| `onData` | `(data: Uint8Array) => void` | — | Called when terminal produces output |
| `onResize` | `(size) => void` | — | Called when terminal is resized |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC 0/2 title change |
| `autoFit` | `boolean` | `false` | Auto-fit to container via ResizeObserver |
| `className` | `string` | — | CSS class for the container `(div)` |
| `style` | `React.CSSProperties` | — | Inline styles for the container |
| `renderer` | `'auto' \| 'webgl' \| 'canvas2d'` | `'auto'` | Renderer backend |
| `renderMode` | `'auto' \| 'offscreen' \| 'main'` | `'auto'` | Threading mode |
| `useWorker` | `boolean` | `true` when SAB available | Parser threading |

### TerminalHandle

The imperative ref exposes:

| Method | Description |
|--------|-------------|
| `write(data)` | Write `string` or `Uint8Array` to the terminal |
| `resize(cols, rows)` | Resize the terminal grid |
| `focus()` | Focus the terminal for keyboard input |
| `blur()` | Remove focus |
| `fit()` | Fit the terminal to its container |

**Implementation note**: `Terminal` uses `useRef` + `initialized` guard to handle React Strict Mode's double-mount. Callbacks (`onData`, `onResize`, `onTitleChange`) are stored in refs so they can update without recreating the `WebTerminal` instance.

## TerminalPane Component

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple `Terminal` instances in a recursive split-pane layout. All panes share the same WebGL context when using the WebGL backend, avoiding Chrome's 16-context limit.

```tsx
import { TerminalPane, type TerminalPaneHandle, type PaneLayout, collectPaneIds } from '`@react-term/react`';
import { useRef } from 'react';

const layout: PaneLayout = {
  type: 'horizontal',
  children: [
    { type: 'single', id: 'left' },
    {
      type: 'vertical',
      children: [
        { type: 'single', id: 'top-right' },
        { type: 'single', id: 'bottom-right' },
      ],
    },
  ],
  sizes: [0.5, 0.5],
};

function App() {
  const paneRef = useRef(TerminalPaneHandle)(null);

  return (
    (TerminalPane
      ref={paneRef}
      layout={layout}
      fontSize={14}
      theme={{ background: '#1e1e1e' }}
      onData={(paneId, data) =) connections[paneId].send(data)}
      style={{ width: '100vw', height: '100vh' }}
    />
  );
}

// Access a specific pane's terminal handle
const leftTerm = paneRef.current?.getTerminal('left');
leftTerm?.write('hello\r\n');

// Get all pane ids
const ids = paneRef.current?.getPaneIds();
// or from the layout directly:
const ids2 = collectPaneIds(layout); // => ['left', 'top-right', 'bottom-right']
```

### TerminalPaneProps

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive split-pane tree |
| `onData` | `(paneId, data) => void` | Keyed by pane id |
| `theme` | `Partial(Theme)` | Applied to all panes |
| `fontSize` | `number` | Font size for all panes |
| `fontFamily` | `string` | Font family for all panes |
| `className` | `string` | Container CSS class |
| `style` | `React.CSSProperties` | Container inline styles |

### TerminalPaneHandle

| Method | Description |
|--------|-------------|
| `getTerminal(paneId)` | Returns the `TerminalHandle` for a specific pane |
| `getPaneIds()` | Returns all leaf pane IDs (depth-first order) |

## PaneLayout Type

[`PaneLayout`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/pane-layout.ts) is a recursive discriminated union:

```ts
export type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical';   children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional widths/heights (0–1) summing to 1. Defaults to equal distribution.

`collectPaneIds(layout)` performs a depth-first traversal and returns all leaf `id` strings in order.
