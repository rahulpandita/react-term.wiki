The [`@react-term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) package provides React components for embedding terminals in web applications. It wraps `@react-term/web`'s `WebTerminal` in idiomatic React and adds a multi-pane split layout component.

## Terminal

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is the primary React component. It creates and manages a `WebTerminal` instance and exposes an imperative `ref` handle.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Initial column count |
| `rows` | `number` | `24` | Initial row count |
| `fontSize` | `number` | `16` | Font size in pixels |
| `fontFamily` | `string` | `'Courier New', monospace` | CSS font family |
| `theme` | `Partial(Theme)` | Default VS Code-like theme | Color theme |
| `scrollback` | `number` | `1000` | Scrollback line limit |
| `onData` | `(data: Uint8Array) => void` | — | Called when the user types; forward to PTY |
| `onResize` | `(size: {cols, rows}) => void` | — | Called on terminal resize |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC 0/1/2 title change |
| `autoFit` | `boolean` | `false` | Automatically fit to container on mount and resize |
| `className` | `string` | — | CSS class for the container `(div)` |
| `style` | `React.CSSProperties` | — | Inline styles for the container `(div)` |
| `renderMode` | `'auto' \| 'offscreen' \| 'main'` | `'auto'` | Render worker strategy |
| `renderer` | `'auto' \| 'webgl' \| 'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | `true` (when SAB available) | Enable parser Web Worker |

### TerminalHandle

The `ref` exposes a `TerminalHandle` with imperative methods:

```ts
export interface TerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
  fit(): void;
}
```

### Basic Example

```tsx
import { useRef, useEffect } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function App() {
  const ref = useRef(TerminalHandle)(null);

  useEffect(() => {
    ref.current?.write('\x1b[1;32mWelcome!\x1b[0m\r\n');
  }, []);

  return (
    (Terminal
      ref={ref}
      autoFit
      onData={(data) =) ws.send(data)}
      onResize={({ cols, rows }) => ws.send({ resize: { cols, rows } })}
    />
  );
}
```

> **Note:** `onData`, `onResize`, and `onTitleChange` are stored in refs internally so that changing them does not cause the terminal to be torn down and recreated.

## TerminalPane

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple `Terminal` instances in a flexible split-pane layout. All panes share the same WebGL context to stay within Chrome's 16-context limit.

### PaneLayout

The layout is described as a recursive tree of `PaneLayout` nodes:

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional widths (horizontal) or heights (vertical) that must sum to 1.0. Defaults to equal splits.

### TerminalPaneHandle

```ts
export interface TerminalPaneHandle {
  getTerminal(paneId: string): TerminalHandle | null;
  getPaneIds(): string[];
}
```

### Two-Pane Example

```tsx
import { useRef } from 'react';
import { TerminalPane } from '`@react-term/react`';
import type { TerminalPaneHandle, PaneLayout } from '`@react-term/react`';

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

function MultiPane() {
  const paneRef = useRef(TerminalPaneHandle)(null);

  return (
    (TerminalPane
      ref={paneRef}
      layout={layout}
      onData={(paneId, data) =) connections[paneId].send(data)}
    />
  );
}
```

### collectPaneIds

`collectPaneIds` is a public utility exported from `@react-term/react` that performs a depth-first traversal of a `PaneLayout` tree and returns all leaf pane IDs in order.

```ts
import { collectPaneIds } from '`@react-term/react`';
import type { PaneLayout } from '`@react-term/react`';

const ids = collectPaneIds(layout);
// => ['left', 'top-right', 'bottom-right']
```

Use it to initialize connections, manage state, or register resize handlers before mounting `TerminalPane`.
