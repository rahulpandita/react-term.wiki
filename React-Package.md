The `@react-term/react` package provides React components that wrap `WebTerminal` from `@react-term/web`.

**Source:** [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is a `forwardRef` component that mounts a `WebTerminal` instance into the DOM.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | PTY input from user |
| `onResize` | `(size: {cols, rows}) => void` | — | Terminal resize event |
| `onTitleChange` | `(title: string) => void` | — | OSC title change |
| `autoFit` | `boolean` | `false` | Resize to container via `ResizeObserver` |
| `className` | `string` | — | CSS class for container div |
| `style` | `React.CSSProperties` | — | Inline styles for container div |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Rendering location |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | `true` when SAB available | VT parser in Web Worker |

### TerminalHandle (imperative ref)

```ts
const ref = useRef(TerminalHandle)(null);

// Write data to the terminal
ref.current?.write('Hello, world!\r\n');
ref.current?.write(new Uint8Array([72, 101, 108, 108, 111]));

// Resize to specific dimensions
ref.current?.resize(120, 40);

// Focus/blur the terminal input
ref.current?.focus();
ref.current?.blur();

// Fit to container (same as autoFit but on demand)
ref.current?.fit();
```

### Example

```tsx
import { useRef } from 'react';
import { Terminal, type TerminalHandle } from '`@react-term/react`';

function MyTerminal() {
  const ref = useRef(TerminalHandle)(null);

  const handleData = (data: Uint8Array) => {
    // Send keystrokes to the PTY/WebSocket
    websocket.send(data);
  };

  // Write PTY output to the terminal
  websocket.onmessage = (e) => {
    ref.current?.write(new Uint8Array(e.data));
  };

  return (
    (Terminal
      ref={ref}
      autoFit
      fontSize={14}
      fontFamily="'Fira Code', monospace"
      onData={handleData}
      onTitleChange={(title) =) { document.title = title; }}
    />
  );
}
```

## TerminalPane

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple `Terminal` instances in a recursive split layout, sharing rendering resources across all panes.

### PaneLayout type

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical';   children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional values (summing to 1) that determine the relative size of each child. When omitted, children share space equally.

### TerminalPaneProps

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Input from any pane |
| `theme` | `Partial(Theme)` | Applied to all panes |
| `fontSize` | `number` | Font size for all panes |
| `fontFamily` | `string` | Font family for all panes |
| `className` | `string` | CSS class for root container |
| `style` | `React.CSSProperties` | Inline styles for root container |

### TerminalPaneHandle (imperative ref)

```ts
const ref = useRef(TerminalPaneHandle)(null);

// Access a specific pane's terminal
const term = ref.current?.getTerminal('left');
term?.write('hello from left pane\r\n');

// Get all pane IDs
const ids = ref.current?.getPaneIds(); // ['left', 'top-right', 'bottom-right']
```

### 2-pane split example

```tsx
import { TerminalPane, type TerminalPaneHandle } from '`@react-term/react`';

const layout = {
  type: 'horizontal' as const,
  children: [
    { type: 'single' as const, id: 'left' },
    {
      type: 'vertical' as const,
      children: [
        { type: 'single' as const, id: 'top-right' },
        { type: 'single' as const, id: 'bottom-right' },
      ],
    },
  ],
  sizes: [0.4, 0.6],
};

function MultiPane() {
  const ref = useRef(TerminalPaneHandle)(null);

  const handleData = (paneId: string, data: Uint8Array) => {
    connections[paneId].send(data);
  };

  return (TerminalPane ref={ref} layout={layout} onData={handleData} /);
}
```

## collectPaneIds

`collectPaneIds` is exported from `@react-term/react` as a standalone helper. It performs a depth-first traversal of a `PaneLayout` tree and returns all leaf pane IDs in order.

```ts
import { collectPaneIds } from '`@react-term/react`';

const ids = collectPaneIds(layout);
// => ['left', 'top-right', 'bottom-right']
```

Useful for initializing connections or managing state outside the component before it mounts.
