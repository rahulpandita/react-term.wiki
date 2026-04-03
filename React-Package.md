The `@next_term/react` package provides React components that wrap `WebTerminal` for use in React applications. Source: [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src).

## Terminal Component

The [`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) component renders a single terminal emulator inside a `(div)` container. It creates and manages a `WebTerminal` instance internally.

```tsx
import { Terminal, type TerminalHandle } from '`@next_term/react`';
import { useRef } from 'react';

function MyTerminal() {
  const ref = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={ref}
      cols={80}
      rows={24}
      fontSize={14}
      fontFamily="'JetBrains Mono', monospace"
      autoFit
      onData={(data) =) pty.write(data)}
      onResize={({ cols, rows }) => pty.resize(cols, rows)}
      onTitleChange={(title) => setTitle(title)}
    />
  );
}

// Write data from PTY to terminal
pty.onData((data) => ref.current?.write(data));
```

### TerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `16` | Font size in pixels |
| `fontFamily` | `string` | `'Courier New', monospace` | CSS font family |
| `theme` | `Partial(Theme)` | `DEFAULT_THEME` | Color scheme |
| `scrollback` | `number` | `1000` | Scrollback buffer lines |
| `onData` | `(data: Uint8Array) => void` | — | Called when terminal produces input (keypress, paste) |
| `onResize` | `(size: {cols, rows}) => void` | — | Called when terminal resizes |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC 0/2 title change |
| `autoFit` | `boolean` | `false` | Fit terminal to container on mount and window resize |
| `className` | `string` | — | CSS class applied to the container `(div)` |
| `style` | `React.CSSProperties` | — | Inline styles for the container `(div)` |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render worker strategy |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | `true` when SAB available | Run VT parser in Web Worker |

### TerminalHandle

The imperative ref exposed via `forwardRef`:

| Method | Signature | Description |
|--------|-----------|-------------|
| `write` | `(data: string \| Uint8Array) => void` | Write PTY data to the terminal |
| `resize` | `(cols: number, rows: number) => void` | Resize the terminal |
| `focus` | `() => void` | Focus the terminal input |
| `blur` | `() => void` | Blur the terminal input |
| `fit` | `() => void` | Fit the terminal to its container |

## TerminalPane Component

The [`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) component renders multiple terminals in a split-pane layout, sharing a single WebGL context across all panes.

```tsx
import { TerminalPane, type TerminalPaneHandle } from '`@next_term/react`';
import { useRef } from 'react';

function SplitTerminal() {
  const ref = useRef(TerminalPaneHandle)(null);

  return (
    (TerminalPane
      ref={ref}
      layout={{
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
      }}
      onData={(paneId, data) =) connections[paneId].send(data)}
    />
  );
}
```

### PaneLayout

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

- `'single'` — a leaf pane with a unique `id`
- `'horizontal'` — splits children left-to-right
- `'vertical'` — splits children top-to-bottom
- `sizes` — fractional widths/heights for each child (must sum to 1.0; defaults to equal distribution)

### TerminalPaneHandle

| Method | Signature | Description |
|--------|-----------|-------------|
| `getTerminal` | `(paneId: string) => WebTerminal \| null` | Access the underlying `WebTerminal` for a specific pane |
| `getPaneIds` | `() => string[]` | Return all leaf pane IDs in depth-first order |

### collectPaneIds

`collectPaneIds` is a standalone helper exported from `@next_term/react` that performs a depth-first traversal of a `PaneLayout` tree and returns all leaf pane IDs:

```ts
import { collectPaneIds } from '`@next_term/react`';

const ids = collectPaneIds(layout);
// => ['left', 'top-right', 'bottom-right']
```

Useful for initializing PTY connections before mounting the component.
