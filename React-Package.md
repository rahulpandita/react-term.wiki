`@react-term/react` provides React components that wrap `WebTerminal` from `@react-term/web`.

Source: [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is the primary component for embedding a terminal in a React application.

```tsx
import { Terminal, type TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    // Write data when ready
    termRef.current?.write(new TextEncoder().encode('Hello!\r\n'));
  }, []);

  return (
    (Terminal
      ref={termRef}
      cols={80}
      rows={24}
      fontSize={14}
      fontFamily="monospace"
      autoFit
      onData={(data) =) websocket.send(data)}
      onResize={({ cols, rows }) => websocket.resize(cols, rows)}
    />
  );
}
```

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size in pixels |
| `fontFamily` | `string` | `'monospace'` | Font family |
| `theme` | `Partial(Theme)` | VS Code dark+ | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `autoFit` | `boolean` | `false` | Auto-resize cols/rows to container |
| `renderMode` | `'auto' \| 'offscreen' \| 'main'` | `'auto'` | Render thread strategy |
| `renderer` | `'webgl2' \| 'canvas2d'` | `'webgl2'` | Renderer hint |
| `useWorker` | `boolean` | `true` | Enable parser Web Worker |
| `className` | `string` | — | CSS class for the container |
| `style` | `React.CSSProperties` | — | Inline styles for the container |
| `onData` | `(data: Uint8Array) => void` | — | PTY input callback |
| `onResize` | `({ cols, rows }) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC 0/1/2 title callback |

### TerminalHandle

The imperative ref exposes:

| Method | Description |
|--------|-------------|
| `write(data)` | Write bytes to the terminal |
| `resize(cols, rows)` | Programmatically resize |
| `focus()` | Focus the terminal input |
| `blur()` | Blur the terminal input |
| `fit()` | Trigger a fit (resize to container) |

> **Note:** `Terminal` never re-renders on incoming terminal data. It re-renders only when configuration props change, keeping React overhead minimal.

## TerminalPane

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) manages multiple terminal instances in a split-pane layout. All panes share a single WebGL context to stay within Chrome's 16-context limit.

```tsx
import { TerminalPane, type PaneLayout } from '`@react-term/react`';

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

(TerminalPane
  layout={layout}
  onData={(paneId, data) =) connections[paneId].send(data)}
/>
```

### TerminalPane Props

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive split-pane layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | PTY input callback per pane |
| `theme` | `Partial(Theme)` | Color theme applied to all panes |
| `fontSize` | `number` | Font size in pixels |
| `fontFamily` | `string` | Font family |
| `className` | `string` | CSS class for the root container |
| `style` | `React.CSSProperties` | Inline styles for the root container |

### TerminalPaneHandle

| Method | Description |
|--------|-------------|
| `getTerminal(paneId)` | Returns the `TerminalHandle` for a specific pane |
| `getPaneIds()` | Returns all leaf pane IDs |

### PaneLayout

`PaneLayout` is a recursive tree type:

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional weights (must sum to 1.0); defaults to equal distribution.

### collectPaneIds

`collectPaneIds` is a public helper exported from `@react-term/react`. It performs a depth-first traversal of a `PaneLayout` tree and returns all leaf pane IDs in order.

```ts
import { collectPaneIds } from '`@react-term/react`';

const ids = collectPaneIds(layout);
// => ['left', 'top-right', 'bottom-right']
```
