`@next_term/react` wraps `@next_term/web` in idiomatic React components for single-terminal and multi-pane layouts.

Source: [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal Component

`Terminal` is a `forwardRef` component that creates and manages a `WebTerminal` instance.

```tsx
import { Terminal, type TerminalHandle } from '`@next_term/react`';
import { useRef } from 'react';

function MyApp() {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      cols={80}
      rows={24}
      fontSize={14}
      fontFamily="'Fira Code', monospace"
      fontWeight={400}
      fontWeightBold={700}
      autoFit
      onData={(data) =) socket.send(data)}
      onResize={({ cols, rows }) => socket.send(resizeMessage(cols, rows))}
    />
  );
}
```

### TerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | 80 | Terminal columns |
| `rows` | `number` | 24 | Terminal rows |
| `fontSize` | `number` | 16 | Font size in pixels |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `fontWeight` | `number` | 400 | CSS font-weight for normal text |
| `fontWeightBold` | `number` | 700 | CSS font-weight for bold text |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | 1000 | Scrollback lines |
| `autoFit` | `boolean` | `false` | Auto-fit to container via ResizeObserver |
| `className` | `string` | — | CSS class on the container div |
| `style` | `React.CSSProperties` | — | Inline styles on the container div |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Thread rendering mode |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | auto (SAB) | Use Web Worker for VT parsing |
| `sharedContext` | `SharedWebGLContext` | — | Shared WebGL context for multi-pane |
| `paneId` | `string` | — | Pane ID within the shared context |
| `onData` | `(data: Uint8Array) => void` | — | Outbound data callback |
| `onResize` | `(size: {cols, rows}) => void` | — | Resize callback |
| `onTitleChange` | `(title: string) => void` | — | OSC title change callback |

### TerminalHandle (Imperative Ref)

```ts
interface TerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
  fit(): void;  // manually fit to container size
}
```

### autoFit behavior

When `autoFit` is enabled:
- A `ResizeObserver` watches the container element
- On mobile, `visualViewport` resize and scroll events are also monitored to handle virtual keyboard show/hide on iOS and Android
- Container height is constrained to `visualViewport.height` when the virtual keyboard is open
- Resize calls are debounced with `requestAnimationFrame`

### React StrictMode compatibility

The component uses an `initialized` ref to guard against double-invocation of `useEffect` in React 18 StrictMode. The `WebTerminal` is created exactly once per mount and disposed on unmount.

### Font change behavior

Changes to `fontSize`, `fontFamily`, `fontWeight`, or `fontWeightBold` props trigger `terminal.setFont(...)` on the existing `WebTerminal` instance without recreating it.

## TerminalPane Component

`TerminalPane` manages multiple terminal instances in a split-pane layout. All panes share a single `SharedWebGLContext` to avoid Chrome's 16-context limit. If WebGL2 initialization fails, panes fall back to independent Canvas 2D rendering.

### PaneLayout

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical';   children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an optional array of fractional values (0–1) that must sum to 1.0. When omitted, children are distributed equally.

### TerminalPaneProps

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Data callback, includes pane ID |
| `theme` | `Partial(Theme)` | Shared theme for all panes |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `fontWeight` | `number` | CSS font-weight for normal text |
| `fontWeightBold` | `number` | CSS font-weight for bold text |
| `className` | `string` | CSS class on the container |
| `style` | `React.CSSProperties` | Inline styles on the container |

### TerminalPaneHandle

```ts
interface TerminalPaneHandle {
  getTerminal(paneId: string): TerminalHandle | null;
  getPaneIds(): string[];
}
```

### Multi-pane example

```tsx
import { TerminalPane, type TerminalPaneHandle } from '`@next_term/react`';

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

function MultiPaneApp() {
  const paneRef = useRef(TerminalPaneHandle)(null);

  return (
    (TerminalPane
      ref={paneRef}
      layout={layout}
      fontSize={14}
      fontWeight={400}
      fontWeightBold={700}
      onData={(paneId, data) =) connections[paneId].send(data)}
      style={{ width: '100%', height: '100vh' }}
    />
  );
}
```

### Shared context management

`TerminalPane` creates the `SharedWebGLContext` internally and passes it to each `Terminal` child via `sharedContext` and `paneId` props. Each `PaneLeaf` uses a `ResizeObserver` to call `sharedContext.setViewport()` whenever the pane's position or size changes, keeping the overlay canvas correctly aligned.
