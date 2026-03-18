`@react-term/react` provides React components that wrap `WebTerminal` from [[Web Package|Web-Package]], exposing a declarative props API and imperative ref handles.

## Terminal Component

**Source:** [`packages/react/src/Terminal.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx)

A React component that creates and manages a `WebTerminal` instance inside a `div` container. Callbacks (`onData`, `onResize`, `onTitleChange`) are stabilized via a ref pattern — updating them in a parent render does not re-create the terminal.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | Called on user input |
| `onResize` | `(size) => void` | — | Called on resize |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC title change |
| `autoFit` | `boolean` | `false` | Auto-fit to container via `ResizeObserver` |
| `className` | `string` | — | CSS class on the container `div` |
| `style` | `React.CSSProperties` | — | Inline styles on the container `div` |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Rendering thread mode |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | auto | Use Web Worker for VT parsing |

### TerminalHandle (Imperative Ref)

```ts
const termRef = useRef(TerminalHandle)(null);
```

| Method | Description |
|--------|-------------|
| `write(data: Uint8Array \| string)` | Feed data to the terminal |
| `resize(cols, rows)` | Resize programmatically |
| `focus()` | Focus the terminal |
| `blur()` | Blur the terminal |
| `fit()` | Fit to container (if `autoFit` or FitAddon is active) |

### Example

```tsx
import { useRef } from 'react';
import { Terminal, TerminalHandle } from '`@react-term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket('ws://localhost:3000');
    ws.onmessage = (e) => termRef.current?.write(e.data);
    return () => ws.close();
  }, []);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="monospace"
      onData={(data) =) ws.send(data)}
    />
  );
}
```

## TerminalPane Component

**Source:** [`packages/react/src/TerminalPane.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx)

`TerminalPane` renders a multi-pane split terminal layout. All panes share a single WebGL context, avoiding Chrome's 16-context limit.

### Props

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Tree describing the pane structure |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Input callback per pane |
| `theme` | `Partial(Theme)` | Shared color theme |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `className` | `string` | CSS class on the root element |
| `style` | `React.CSSProperties` | Inline styles on the root element |

### PaneLayout

**Source:** [`packages/react/src/pane-layout.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/pane-layout.ts)

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal' | 'vertical'; children: PaneLayout[]; sizes?: number[] }
```

- `sizes` — array of proportional weights (e.g. `[0.5, 0.5]`); defaults to equal split
- `collectPaneIds(layout)` — depth-first traversal returning all leaf `id` values in order

### TerminalPaneHandle (Imperative Ref)

| Method | Description |
|--------|-------------|
| `getTerminal(paneId)` | Returns `TerminalHandle \| null` for a pane |
| `getPaneIds()` | Returns all leaf pane IDs |

### 2-Pane Split Example

```tsx
import { TerminalPane, collectPaneIds } from '`@react-term/react`';

const layout = {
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
