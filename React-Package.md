The `@next_term/react` package ([`packages/react/`](https://github.com/rahulpandita/react-term/tree/main/packages/react)) provides React components for embedding terminals and building multi-pane split layouts.

## Terminal

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is the primary React component. It wraps `WebTerminal` and exposes a `forwardRef` handle for imperative control.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | 80 | Terminal columns |
| `rows` | `number` | 24 | Terminal rows |
| `fontSize` | `number` | 14 | Font size in CSS pixels |
| `fontFamily` | `string` | `'Menlo', ...` | Font stack |
| `fontWeight` | `number` | 400 | Normal text CSS font-weight |
| `fontWeightBold` | `number` | 700 | Bold text CSS font-weight |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme override |
| `scrollback` | `number` | 1000 | Scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | Called when user produces output (keystrokes, paste) |
| `onResize` | `(size: {cols, rows}) => void` | — | Called when terminal resizes |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC 0/2 title change |
| `autoFit` | `boolean` | `false` | Resize terminal to fill container using `ResizeObserver` |
| `className` | `string` | — | CSS class for the container `(div)` |
| `style` | `CSSProperties` | — | Inline styles for the container `(div)` |
| `renderMode` | `'auto' \| 'offscreen' \| 'main'` | `'auto'` | Rendering strategy |
| `renderer` | `'auto' \| 'webgl' \| 'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | `true` when SAB available | Run VT parser in a Web Worker |
| `sharedContext` | `SharedWebGLContext` | — | Shared GL context for multi-pane |
| `paneId` | `string` | — | Unique pane ID within shared context |

### TerminalHandle

Access the handle via `ref`:

```tsx
const ref = useRef(TerminalHandle)(null);

// Write data into the terminal
ref.current?.write(new TextEncoder().encode('Hello, world!\r\n'));

// Trigger a resize
ref.current?.resize(120, 40);

// Focus / blur
ref.current?.focus();
ref.current?.blur();

// Fit to container (when autoFit is false)
ref.current?.fit();
```

### React StrictMode

`Terminal` is StrictMode-safe. The `WebTerminal` instance is created and torn down correctly across the double-invocation of `useEffect` in development mode.

## TerminalPane

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders multiple terminal instances in a split-pane layout, all sharing one `SharedWebGLContext`.

### Props

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Tree describing the pane arrangement |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Per-pane output callback |
| `theme` | `Partial(Theme)` | Color theme (applied to all panes) |
| `fontSize` | `number` | Font size in CSS pixels |
| `fontFamily` | `string` | Font stack |
| `fontWeight` | `number` | Normal text CSS font-weight |
| `fontWeightBold` | `number` | Bold text CSS font-weight |
| `className` | `string` | CSS class for the root container |
| `style` | `CSSProperties` | Inline styles for the root container |

### TerminalPaneHandle

```tsx
const ref = useRef(TerminalPaneHandle)(null);

// Get a specific terminal by pane ID
const terminal = ref.current?.getTerminal('left');
terminal?.write(new TextEncoder().encode('hello\r\n'));

// Get all pane IDs
const ids = ref.current?.getPaneIds(); // ['left', 'top-right', 'bottom-right']
```

### PaneLayout

`PaneLayout` is a recursive union type from [`pane-layout.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/pane-layout.ts):

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical';   children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional widths/heights (must sum to 1.0). If omitted, panes are distributed equally.

### 2-Pane Example

```tsx
import { TerminalPane, type TerminalPaneHandle } from '`@next_term/react`';

const ref = useRef(TerminalPaneHandle)(null);

(TerminalPane
  ref={ref}
  layout={{
    type: 'horizontal',
    children: [
      { type: 'single', id: 'left' },
      { type: 'single', id: 'right' },
    ],
    sizes: [0.5, 0.5],
  }}
  onData={(paneId, data) =) ptyMap[paneId].write(data)}
/>
```

Each `PaneLeaf` uses a `ResizeObserver` to call `terminal.setViewport(rect)` on the shared context whenever the pane's DOM bounds change. The shared context renders all panes in one GL draw call.
