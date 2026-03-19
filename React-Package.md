**Package:** `@react-term/react`  
**Source:** [`packages/react/src/`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/)

Thin React wrapper around [[Web Package|Web-Package]]. Provides `Terminal` for single-terminal use and `TerminalPane` for multi-pane split layouts.

## Terminal Component

**Source:** [`packages/react/src/Terminal.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx)

```tsx
import { Terminal, type TerminalHandle } from '`@react-term/react`';
import { useRef } from 'react';

const ref = useRef(TerminalHandle)(null);

(Terminal
  ref={ref}
  cols={80}
  rows={24}
  fontSize={16}
  fontFamily="Courier New"
  scrollback={1000}
  onData={(data) =) socket.send(data)}
  onResize={(cols, rows) => pty.resize(cols, rows)}
  onTitleChange={(title) => (document.title = title)}
  autoFit={false}
  renderer="auto"
  renderMode="auto"
  useWorker={true}
/>
```

### Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `cols` | `number` | `80` | Terminal width in columns |
| `rows` | `number` | `24` | Terminal height in rows |
| `fontSize` | `number` | `16` | Font size in px |
| `fontFamily` | `string` | `'Courier New'` | Font family |
| `theme` | `Partial(Theme)` | `DEFAULT_THEME` | Color theme |
| `scrollback` | `number` | `1000` | Max scrollback lines |
| `onData` | `(data: string) => void` | — | User input callback |
| `onResize` | `(cols, rows) => void` | — | Terminal resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC 0/1/2 title callback |
| `autoFit` | `boolean` | `false` | Auto-resize to container |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer override |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Thread strategy override |
| `useWorker` | `boolean` | `true` | Enable parser Web Worker |
| `className` | `string` | — | Container CSS class |
| `style` | `CSSProperties` | — | Container inline style |

### TerminalHandle (ref)

```ts
interface TerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
  fit(): void; // recalculates cols/rows to fill container
}
```

```tsx
// Write data received from PTY/WebSocket
socket.onmessage = (e) => ref.current?.write(e.data);

// Manual fit
window.addEventListener('resize', () => ref.current?.fit());
```

### autoFit

When `autoFit={true}`, a `ResizeObserver` monitors the container element. On mobile, a `visualViewport` listener also tracks the iOS virtual keyboard appearing/disappearing, ensuring the terminal rows adjust when the keyboard pushes up the viewport.

When `autoFit` is disabled, use the `FitAddon` from [[Web Package|Web-Package]] for manual control, or call `ref.current.resize(cols, rows)` directly.

## TerminalPane Component

**Source:** [`packages/react/src/TerminalPane.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx)

`TerminalPane` renders a tree of `Terminal` instances arranged in a recursive flex layout. All panes in a `TerminalPane` share a single WebGL context.

```tsx
import { TerminalPane, type TerminalPaneHandle, type PaneLayout } from '`@react-term/react`';
import { useRef } from 'react';

const layout: PaneLayout = {
  type: 'horizontal',
  children: [
    { type: 'single', id: 'editor' },
    {
      type: 'vertical',
      sizes: [0.6, 0.4],
      children: [
        { type: 'single', id: 'output' },
        { type: 'single', id: 'repl' },
      ],
    },
  ],
  sizes: [0.5, 0.5],
};

const ref = useRef(TerminalPaneHandle)(null);

(TerminalPane
  ref={ref}
  layout={layout}
  onData={(paneId, data) =) {
    // route input to the correct PTY
    ptys[paneId].write(data);
  }}
  theme={myTheme}
  fontSize={14}
  fontFamily="Fira Code"
/>
```

### PaneLayout Types

**Source:** [`packages/react/src/pane-layout.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/pane-layout.ts)

```ts
type PaneLayout = SinglePane | SplitPane;

interface SinglePane {
  type: 'single';
  id: string;
}

interface SplitPane {
  type: 'horizontal' | 'vertical';
  children: PaneLayout[];
  sizes?: number[]; // fractional sizes, must sum to 1.0
}
```

- **`horizontal`** — children laid out side-by-side (`flex-direction: row`)
- **`vertical`** — children stacked (`flex-direction: column`)
- **`sizes`** — optional fractional sizes; if omitted, children split equally

```ts
import { collectPaneIds } from '`@react-term/react`';

// Flatten all leaf pane IDs from any layout tree
const ids = collectPaneIds(layout); // ['editor', 'output', 'repl']
```

### TerminalPaneHandle (ref)

```ts
interface TerminalPaneHandle {
  getTerminal(paneId: string): TerminalHandle | null;
  getPaneIds(): string[];
}
```

```tsx
// Write to a specific pane
ref.current?.getTerminal('editor')?.write(data);

// Iterate all panes
for (const id of ref.current?.getPaneIds() ?? []) {
  ref.current?.getTerminal(id)?.write('\x1b[2J'); // clear each pane
}
```

### TerminalPane Props

| Prop | Type | Description |
|---|---|---|
| `layout` | `PaneLayout` | Recursive pane layout tree |
| `onData` | `(paneId: string, data: string) => void` | Per-pane input callback |
| `theme` | `Partial(Theme)` | Shared color theme |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `className` | `string` | Container CSS class |
| `style` | `CSSProperties` | Container inline style |
