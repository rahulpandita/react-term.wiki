The `@next_term/react` package provides React components that wrap `WebTerminal` from `@next_term/web`.

Source: [`packages/react/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/react/src)

## Terminal

[`packages/react/src/Terminal.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx)

`Terminal` is a `forwardRef` component that mounts a `WebTerminal` instance into a `(div)` container.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `16` | Font size in CSS pixels |
| `fontFamily` | `string` | `'Courier New', monospace` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback history lines |
| `onData` | `(data: Uint8Array) => void` | — | Called when terminal produces output (user input, responses) |
| `onResize` | `(size: {cols, rows}) => void` | — | Called on terminal resize |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC title change |
| `autoFit` | `boolean` | `false` | Auto-resize terminal to fill container via `ResizeObserver` |
| `className` | `string` | — | CSS class on the container `(div)` |
| `style` | `CSSProperties` | — | Inline styles on the container `(div)` |
| `renderMode` | `'auto'\|'offscreen'\|'main'` | `'auto'` | Rendering mode selection |
| `renderer` | `'auto'\|'webgl'\|'canvas2d'` | `'auto'` | Renderer backend |
| `useWorker` | `boolean` | auto | Run VT parser in a Web Worker |
| `sharedContext` | `SharedWebGLContext` | — | Share a WebGL context with other panes (see `TerminalPane`) |
| `paneId` | `string` | — | Unique pane ID within the shared context |

### TerminalHandle (ref)

```tsx
const termRef = useRef(TerminalHandle)(null);

(Terminal ref={termRef} ... /)

// Imperative API:
termRef.current.write('Hello, world!\r\n');
termRef.current.resize(120, 40);
termRef.current.focus();
termRef.current.blur();
termRef.current.fit(); // resize to container
```

| Method | Description |
|--------|-------------|
| `write(data: string \| Uint8Array)` | Feed data to the VT parser |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` | Focus the terminal for keyboard input |
| `blur()` | Blur the terminal |
| `fit()` | Resize to fill the container element |

### autoFit behavior

When `autoFit` is `true`, a `ResizeObserver` watches the container element and a `requestAnimationFrame`-debounced handler calls `fit()` on each size change. On iOS and Android, `visualViewport` resize/scroll events are also listened to so the terminal correctly adjusts when the virtual keyboard appears or disappears.

### Minimal example

```tsx
import { useRef } from 'react';
import { Terminal } from '`@next_term/react`';
import type { TerminalHandle } from '`@next_term/react`';

function MyTerminal({ socket }: { socket: WebSocket }) {
  const termRef = useRef(TerminalHandle)(null);

  return (
    (Terminal
      ref={termRef}
      autoFit
      fontSize={14}
      fontFamily="'Cascadia Code', monospace"
      onData={(data) =) socket.send(data)}
      style={{ width: '100%', height: '100%' }}
    />
  );
}
```

## TerminalPane

[`packages/react/src/TerminalPane.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx)

`TerminalPane` manages multiple terminal instances in a split-pane layout. All panes share a single `SharedWebGLContext`, which means one WebGL2 context, one glyph atlas, and one `requestAnimationFrame` loop for any number of panes.

If WebGL2 initialization fails (hardware unavailable, software renderer detected), `TerminalPane` automatically falls back to independent per-pane rendering.

### Props

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Recursive layout tree describing the split structure |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Called when any pane produces output |
| `theme` | `Partial(Theme)` | Color theme applied to all panes |
| `fontSize` | `number` | Font size applied to all panes |
| `fontFamily` | `string` | Font family applied to all panes |
| `className` | `string` | CSS class on the root container |
| `style` | `CSSProperties` | Inline styles on the root container |

### TerminalPaneHandle (ref)

| Method | Description |
|--------|-------------|
| `getTerminal(paneId: string)` | Get the `TerminalHandle` for a specific pane |
| `getPaneIds()` | Get all pane IDs from the current layout |

### PaneLayout

```ts
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional widths/heights that must sum to 1. Defaults to equal splits.

### 2-pane split example

```tsx
import { useRef } from 'react';
import { TerminalPane } from '`@next_term/react`';
import type { TerminalPaneHandle } from '`@next_term/react`';

const layout = {
  type: 'horizontal' as const,
  children: [
    { type: 'single' as const, id: 'left' },
    { type: 'single' as const, id: 'right' },
  ],
  sizes: [0.5, 0.5],
};

function SplitTerminal() {
  const paneRef = useRef(TerminalPaneHandle)(null);

  return (
    (TerminalPane
      ref={paneRef}
      layout={layout}
      fontSize={14}
      onData={(paneId, data) =) connections[paneId].send(data)}
      style={{ width: '100%', height: '100%' }}
    />
  );
}
```

### Viewport synchronization

Each pane leaf uses a `ResizeObserver` to track its position relative to the shared canvas container and calls `sharedContext.setViewport(id, x, y, width, height)` to update the viewport rectangle used for rendering and scissor clipping.

### 3-pane nested split example

```tsx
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
```
