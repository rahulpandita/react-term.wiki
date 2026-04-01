`@react-term/react` provides ready-to-use React components that wrap `@react-term/web` with declarative props and an imperative ref handle.

**Source:** [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal Component

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is a `forwardRef` component that mounts a `WebTerminal` instance into a `(div)` container.

### Props (`TerminalProps`)

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Initial column count (default: 80) |
| `rows` | `number` | Initial row count (default: 24) |
| `fontSize` | `number` | Font size in pixels |
| `fontFamily` | `string` | CSS font family string |
| `theme` | `Theme` | Color theme (16 ANSI colors + special colors) |
| `scrollback` | `number` | Scrollback buffer line count |
| `onData` | `(data: Uint8Array) => void` | Called when user types; forward to PTY |
| `onResize` | `(cols: number, rows: number) => void` | Called when terminal dimensions change |
| `onTitleChange` | `(title: string) => void` | Called on OSC 0/1/2 title sequences |
| `autoFit` | `boolean` | Auto-resize to container using `FitAddon` |
| `className` | `string` | CSS class for the container div |
| `style` | `CSSProperties` | Inline style for the container div |
| `renderMode` | `'auto' \| 'worker' \| 'main'` | Override rendering strategy |
| `renderer` | `'auto' \| 'webgl' \| 'canvas2d'` | Override renderer type |
| `useWorker` | `boolean` | Force parser worker on/off |

### Imperative Handle (`TerminalHandle`)

Access via `ref.current` after mounting:

```tsx
const termRef = useRef(TerminalHandle)(null);

(Terminal ref={termRef} onData={handleData} /)

// Write PTY output to terminal
termRef.current?.write(data);

// Programmatic resize
termRef.current?.resize(120, 40);

// Focus / blur the terminal
termRef.current?.focus();
termRef.current?.blur();

// Fit to container (when autoFit is false)
termRef.current?.fit();
```

| Method | Signature | Description |
|--------|-----------|-------------|
| `write` | `(data: string \| Uint8Array) => void` | Send PTY output to the terminal |
| `resize` | `(cols: number, rows: number) => void` | Resize to given dimensions |
| `focus` | `() => void` | Focus the terminal input |
| `blur` | `() => void` | Remove focus |
| `fit` | `() => void` | Fit to container (requires `FitAddon`) |

## TerminalPane Component

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders a recursive split-pane layout of multiple terminals sharing a single WebGL context.

### PaneLayout

[`PaneLayout`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/pane-layout.ts) is a recursive discriminated union:

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an optional array of fractional weights (summing to 1) for each child. When omitted, panes are evenly sized.

### Props (`TerminalPaneProps`)

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive split-pane layout tree |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Per-pane data callback |
| `theme` | `Theme` | Shared color theme |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |

### Imperative Handle (`TerminalPaneHandle`)

```ts
const paneRef = useRef(TerminalPaneHandle)(null);

// Retrieve a specific pane's TerminalHandle by its ID
const term = paneRef.current?.getTerminal('left');
term?.write(data);
```

### Two-Pane Split Example

```tsx
import { TerminalPane } from '`@react-term/react`';
import type { PaneLayout } from '`@react-term/react`';

const layout: PaneLayout = {
  type: 'horizontal',
  children: [
    { type: 'single', id: 'left' },
    { type: 'single', id: 'right' },
  ],
};

function App() {
  const paneRef = useRef(null);
  return (
    (TerminalPane
      ref={paneRef}
      layout={layout}
      onData={(id, data) =) ptys[id].write(data)}
    />
  );
}
```
