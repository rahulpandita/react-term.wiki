The `@next_term/react` package provides React components that wrap `WebTerminal` from `@next_term/web`.

**Source:** [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal Component

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is a `forwardRef` component that mounts a `WebTerminal` into a `(div)` container and exposes an imperative handle.

### Props (`TerminalProps`)

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal width in columns |
| `rows` | `number` | `24` | Terminal height in rows |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family stack |
| `theme` | `Partial(Theme)` | — | Color theme overrides |
| `scrollback` | `number` | `1000` | Scrollback line count |
| `onData` | `(data: Uint8Array) => void` | — | Called when user generates input |
| `onResize` | `(size: {cols, rows}) => void` | — | Called after resize |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC title change |
| `autoFit` | `boolean` | `false` | Fit terminal to container on mount and window resize |
| `className` | `string` | — | CSS class for the wrapper div |
| `style` | `React.CSSProperties` | — | Inline styles for the wrapper div |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Render loop location |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | auto | Parse in Web Worker |

### Imperative Handle (`TerminalHandle`)

Accessed via `ref`:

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
import { Terminal, type TerminalHandle } from '`@next_term/react`';

function App() {
  const termRef = useRef(TerminalHandle)(null);

  useEffect(() => {
    const ws = new WebSocket('ws://localhost:3000');
    ws.binaryType = 'arraybuffer';
    ws.onmessage = (e) => termRef.current?.write(new Uint8Array(e.data));
    return () => ws.close();
  }, []);

  return (
    (Terminal
      ref={termRef}
      cols={220}
      rows={50}
      fontSize={14}
      autoFit
      onData={(data) =) ws.send(data)}
      onTitleChange={(title) => document.title = title}
    />
  );
}
```

## TerminalPane Component

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple terminal panes in a recursive split layout. All panes share a single WebGL context via `SharedWebGLContext`, bypassing Chrome's 16-context limit.

### PaneLayout Type

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of flex-grow proportions (e.g., `[1, 2]` gives a 1:2 split). Defaults to equal sizing.

### Props (`TerminalPaneProps`)

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Input callback, receives the originating pane id |
| `theme` | `Partial(Theme)` | Shared theme for all panes |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `className` | `string` | CSS class for the root container |
| `style` | `React.CSSProperties` | Inline styles for the root container |

### Imperative Handle (`TerminalPaneHandle`)

```ts
interface TerminalPaneHandle {
  getTerminal(paneId: string): TerminalHandle | null;
  getPaneIds(): string[];
}
```

### 2-Pane Split Example

```tsx
import { useRef } from 'react';
import { TerminalPane, type TerminalPaneHandle } from '`@next_term/react`';

const layout = {
  type: 'horizontal' as const,
  children: [
    { type: 'single' as const, id: 'left' },
    { type: 'single' as const, id: 'right' },
  ],
  sizes: [1, 1],
};

function SplitView() {
  const paneRef = useRef(TerminalPaneHandle)(null);

  function handleData(paneId: string, data: Uint8Array) {
    // Route input to the appropriate PTY session
    ptySessions[paneId]?.write(data);
  }

  function writeToPane(paneId: string, data: string) {
    paneRef.current?.getTerminal(paneId)?.write(data);
  }

  return (
    (TerminalPane
      ref={paneRef}
      layout={layout}
      onData={handleData}
      fontSize={14}
    /)
  );
}
```
