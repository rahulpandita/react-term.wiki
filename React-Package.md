The `@react-term/react` package provides React component wrappers around `@react-term/web`'s `WebTerminal`, with an imperative ref API for programmatic control.

Source: [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal Component

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is a `forwardRef` component that creates and manages a `WebTerminal` instance. It uses a `useRef` guard to handle React StrictMode's double-mount without creating two terminal instances.

Callbacks (`onData`, `onResize`, `onTitleChange`) are stored in refs and updated on each render, so the `WebTerminal` is never re-created when callbacks change.

When `autoFit` is `true`, a `ResizeObserver` watches the container and calls `terminal.resize()` on the next animation frame. On iOS/Android, `visualViewport` resize/scroll events also trigger a fit to handle virtual keyboard show/hide.

### TerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `fontSize` | `number` | `16` | Font size in pixels |
| `fontFamily` | `string` | Courier New | CSS font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Max scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | User keystroke callback |
| `onResize` | `(size: {cols, rows}) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC title change callback |
| `autoFit` | `boolean` | `false` | Auto-resize to container |
| `className` | `string` | — | CSS class on container div |
| `style` | `React.CSSProperties` | — | Inline style on container div |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render loop location |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | SAB-dependent | Run VT parser in a Worker |

### TerminalHandle

Access via `useRef(TerminalHandle)(null)` passed as `ref`:

| Method | Signature | Description |
|--------|-----------|-------------|
| `write` | `(data: string \| Uint8Array) => void` | Send data to the terminal |
| `resize` | `(cols: number, rows: number) => void` | Resize the terminal |
| `focus` | `() => void` | Focus the terminal input |
| `blur` | `() => void` | Blur the terminal input |
| `fit` | `() => void` | Resize to fit the container |

```tsx
import { useRef } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function MyTerminal() {
  const termRef = useRef(TerminalHandle)(null);

  function sendCommand() {
    termRef.current?.write('ls -la\r');
  }

  return (
    (Terminal
      ref={termRef}
      autoFit
      onData={(data) =) socket.send(data)}
    />
  );
}
```

## TerminalPane Component

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple terminals in a recursive split-pane layout. All panes are created with `autoFit` so each one fills its flex region.

### PaneLayout

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

- **`type: 'single'`** — a leaf pane with a unique string `id`.
- **`type: 'horizontal'`** — children are laid out side by side (flex row).
- **`type: 'vertical'`** — children are stacked top-to-bottom (flex column).
- **`sizes`** — optional array of flex-basis fractions (must sum to 1); defaults to equal distribution.

### TerminalPaneProps

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Per-pane keystroke callback |
| `theme` | `Partial(Theme)` | Shared color theme |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `className` | `string` | CSS class on wrapper div |
| `style` | `React.CSSProperties` | Inline style on wrapper div |

### TerminalPaneHandle

| Method | Signature | Description |
|--------|-----------|-------------|
| `getTerminal` | `(paneId: string) => TerminalHandle \| null` | Access a specific pane's terminal |
| `getPaneIds` | `() => string[]` | List all leaf pane ids |

### Two-Pane Example

```tsx
import { useRef } from 'react';
import { TerminalPane } from '`@react-term/react`';
import type { TerminalPaneHandle } from '`@react-term/react`';

function SplitTerminal() {
  const paneRef = useRef(TerminalPaneHandle)(null);

  return (
    (TerminalPane
      ref={paneRef}
      style={{ width: '100vw', height: '100vh' }}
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
