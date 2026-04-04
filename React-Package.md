The [`@next_term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) package provides React components that wrap `WebTerminal` from `@next_term/web`.

## Terminal

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is the primary React component. It creates a `WebTerminal` instance on mount, cleans it up on unmount, and handles StrictMode double-mount gracefully.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | Courier New | Font family string |
| `theme` | `Partial(Theme)` | — | Partial color theme override |
| `scrollback` | `number` | `1000` | Scrollback buffer lines |
| `onData` | `(data: Uint8Array) => void` | — | Called when the user types |
| `onResize` | `(size: {cols, rows}) => void` | — | Called on terminal resize |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC title change |
| `autoFit` | `boolean` | `false` | Fit terminal to container via ResizeObserver |
| `className` | `string` | — | CSS class for the container div |
| `style` | `React.CSSProperties` | — | Inline styles for the container div |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render thread strategy |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | auto | Enable parser Web Worker |

### TerminalHandle (imperative ref)

`Terminal` accepts a `ref` of type `TerminalHandle`:

| Method | Signature | Description |
|--------|-----------|-------------|
| `write` | `(data: string \| Uint8Array) => void` | Write data to the terminal |
| `resize` | `(cols: number, rows: number) => void` | Resize the terminal |
| `focus` | `() => void` | Focus the terminal input |
| `blur` | `() => void` | Blur the terminal input |
| `fit` | `() => void` | Fit terminal to its container |

```tsx
import { useRef } from 'react';
import { Terminal, type TerminalHandle } from '`@next_term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  const handleConnect = (ws: WebSocket) => {
    ws.onmessage = (e) => termRef.current?.write(e.data);
    termRef.current?.focus();
  };

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      onData={(data) =) ws.send(data)}
    />
  );
}
```

## TerminalPane

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple terminal instances in a recursive split-pane layout. All panes share rendering resources via a shared WebGL context.

### PaneLayout Type

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical';   children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional widths/heights that must sum to `1`. If omitted, panes are divided equally.

### TerminalPaneProps

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Per-pane input callback |
| `theme` | `Partial(Theme)` | Theme applied to all panes |
| `fontSize` | `number` | Font size in px (all panes) |
| `fontFamily` | `string` | Font family (all panes) |
| `className` / `style` | — | Container styling |

### TerminalPaneHandle (imperative ref)

| Method | Signature | Description |
|--------|-----------|-------------|
| `getTerminal` | `(paneId: string) => TerminalHandle \| null` | Get handle for a specific pane |
| `getPaneIds` | `() => string[]` | List all pane IDs |

### Example: 3-pane split

```tsx
import { TerminalPane, type PaneLayout } from '`@next_term/react`';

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
  return (
    (TerminalPane
      layout={layout}
      onData={(paneId, data) =) connections[paneId].send(data)}
    />
  );
}
```
