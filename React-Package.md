The [`@react-term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) package wraps `WebTerminal` in React components with a minimal, stable API. React never re-renders on terminal data — it only re-initializes the terminal when configuration props change.

## Terminal Component

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is the primary component for embedding a single terminal view.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | 80 | Columns |
| `rows` | `number` | 24 | Rows |
| `fontSize` | `number` | 16 | Font size in pixels |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | 1000 | Scrollback line limit |
| `onData` | `(data: Uint8Array) => void` | — | Called with raw bytes for PTY input |
| `onResize` | `(size: {cols, rows}) => void` | — | Called when terminal resizes |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC title change |
| `autoFit` | `boolean` | `false` | Auto-resize to container via ResizeObserver |
| `className` | `string` | — | CSS class for the container div |
| `style` | `React.CSSProperties` | — | Inline styles for the container div |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render thread strategy |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | `true` when SAB available | Use Web Worker for parsing |

### TerminalHandle

Access the imperative API via a `ref`:

```ts
interface TerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
  fit(): void;
}
```

### Usage Example

```tsx
import { useRef, useEffect } from 'react';
import { Terminal } from '`@react-term/react`';
import type { TerminalHandle } from '`@react-term/react`';

function MyTerminal() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    // Write ANSI output
    termRef.current?.write('\x1b[1;32mConnected\x1b[0m\r\n');
  }, []);

  return (
    (Terminal
      ref={termRef}
      cols={120}
      rows={40}
      fontSize={14}
      autoFit
      onData={(data) =) {
        // Send to PTY or WebSocket
        websocket.send(data);
      }}
      onResize={({ cols, rows }) => {
        websocket.send(JSON.stringify({ type: 'resize', cols, rows }));
      }}
      style={{ width: '100%', height: '100%' }}
    />
  );
}
```

### autoFit Behavior

When `autoFit` is `true`, a `ResizeObserver` tracks the container element and resizes the terminal using `requestAnimationFrame` debouncing. On iOS and Android, `visualViewport` resize and scroll events are also handled to account for virtual keyboard show/hide.

## TerminalPane Component

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple terminals in a recursive split-pane layout. All panes share rendering resources to stay under Chrome's 16-context WebGL limit.

### PaneLayout Type

Layouts are described as a recursive tree:

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

The `sizes` array specifies fractional widths (horizontal) or heights (vertical) that sum to 1. When omitted, panes are distributed equally.

### Props

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout descriptor |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Data callback with pane identifier |
| `theme` | `Partial(Theme)` | Shared theme across all panes |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `className` | `string` | Container CSS class |
| `style` | `React.CSSProperties` | Container inline styles |

### TerminalPaneHandle

```ts
interface TerminalPaneHandle {
  getTerminal(paneId: string): TerminalHandle | null;
  getPaneIds(): string[];
}
```

### 2-Pane Split Example

```tsx
import { useRef } from 'react';
import { TerminalPane } from '`@react-term/react`';
import type { TerminalPaneHandle } from '`@react-term/react`';

function SplitLayout() {
  const paneRef = useRef(TerminalPaneHandle)(null);

  return (
    (TerminalPane
      ref={paneRef}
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
      onData={(paneId, data) =) {
        connections[paneId].send(data);
      }}
      style={{ width: '100vw', height: '100vh' }}
    />
  );
}
```

This renders a left pane occupying 50% width, and the right half split vertically into two panes.
