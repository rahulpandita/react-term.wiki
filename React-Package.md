The `@react-term/react` package provides React components that wrap `WebTerminal` from `@react-term/web` with a declarative API.

Source: [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) renders a single terminal instance into a container `(div)`.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Column count |
| `rows` | `number` | `24` | Row count |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | `'Courier New', monospace` | Font stack |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Scrollback limit |
| `onData` | `(data: Uint8Array) => void` | — | Fired when the user types |
| `onResize` | `(size: {cols, rows}) => void` | — | Fired on resize |
| `onTitleChange` | `(title: string) => void` | — | Fired on OSC title |
| `autoFit` | `boolean` | `false` | Auto-resize to container |
| `className` | `string` | — | CSS class for the container |
| `style` | `React.CSSProperties` | — | Inline styles |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | OffscreenCanvas mode |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | auto | VT parser worker |

### TerminalHandle

Expose an imperative handle with `ref`:

```tsx
const termRef = useRef(TerminalHandle)(null);

(Terminal ref={termRef} ... /)

// Imperative API
termRef.current.write('Hello, world!\r\n');
termRef.current.resize(120, 40);
termRef.current.focus();
termRef.current.blur();
termRef.current.fit(); // Resize to container
```

| Method | Description |
|--------|-------------|
| `write(data: string \| Uint8Array)` | Write data to the terminal |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` | Focus the terminal canvas |
| `blur()` | Blur the terminal canvas |
| `fit()` | Resize to fill the container |

### Auto-Fit

When `autoFit` is `true`, a `ResizeObserver` watches the container and fires `fit()` on each size change, debounced via `requestAnimationFrame`. On iOS/Android, `visualViewport` resize and scroll events are also observed so the terminal shrinks correctly when the software keyboard appears.

### Usage Example

```tsx
import { useRef } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function MyTerminal() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      onData={(data) =) websocket.send(data)}
      onTitleChange={(title) => setTitle(title)}
    />
  );
}
```

## TerminalPane

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple terminal instances in a recursive split-pane layout. All panes share a single WebGL context to stay within Chrome's 16-context cap.

### Props

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Per-pane data callback |
| `theme` | `Partial(Theme)` | Shared theme |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `className` | `string` | CSS class |
| `style` | `React.CSSProperties` | Inline styles |

### TerminalPaneHandle

```tsx
const paneRef = useRef(TerminalPaneHandle)(null);

(TerminalPane ref={paneRef} layout={layout} onData={...} /)

// Access individual terminals
const leftTerm = paneRef.current.getTerminal('left');
leftTerm?.write('hello');

// List all pane ids
const ids = paneRef.current.getPaneIds();
// => ['left', 'top-right', 'bottom-right']
```

| Method | Description |
|--------|-------------|
| `getTerminal(paneId)` | Returns `TerminalHandle \| null` for a pane |
| `getPaneIds()` | Returns all leaf pane IDs in depth-first order |

### Split Layout Example

```tsx
import { TerminalPane } from '`@react-term/react`';
import type { PaneLayout } from '`@react-term/react`';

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
  style={{ width: '100%', height: '100vh' }}
/>
```

## PaneLayout

[`PaneLayout`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/pane-layout.ts) is a discriminated union type describing the layout tree:

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

- `type: 'single'` — a leaf node rendering one terminal, identified by `id`
- `type: 'horizontal'` — children laid out in a row
- `type: 'vertical'` — children laid out in a column
- `sizes` — optional array of flex basis fractions (must sum to 1); defaults to equal splits

## collectPaneIds

`collectPaneIds` is exported as a public utility from `@react-term/react`. It performs a depth-first traversal of a `PaneLayout` tree and returns all leaf pane IDs in order.

```ts
import { collectPaneIds } from '`@react-term/react`';
import type { PaneLayout } from '`@react-term/react`';

const layout: PaneLayout = {
  type: 'horizontal',
  children: [
    { type: 'single', id: 'left' },
    { type: 'vertical', children: [
      { type: 'single', id: 'top-right' },
      { type: 'single', id: 'bottom-right' },
    ]},
  ],
};

const ids = collectPaneIds(layout);
// => ['left', 'top-right', 'bottom-right']
```

Useful when you need the full set of pane IDs to initialize WebSocket connections or manage per-pane state outside the component tree.
