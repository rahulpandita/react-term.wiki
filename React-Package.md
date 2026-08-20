The [`@next_term/react`](https://github.com/rahulpandita/react-term/tree/main/packages/react) package provides React components that wrap `WebTerminal` from `@next_term/web`.

## Terminal Component

[`Terminal`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/Terminal.tsx) is the primary component for embedding a terminal in a React application.

```tsx
import { useRef } from 'react';
import { Terminal, type TerminalHandle } from '@next_term/react';

function MyTerminal() {
  const ref = useRef<TerminalHandle>(null);

  return (
    <Terminal
      cols={80}
      rows={24}
      fontSize={14}
      fontFamily="'JetBrains Mono', monospace"
      onData={(data) => pty.write(data)}
      onResize={({ cols, rows }) => pty.resize(cols, rows)}
      onTitleChange={(title) => setTitle(title)}
      autoFit={true}
      ref={ref}
    />
  );
}
```

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal width in columns |
| `rows` | `number` | `24` | Terminal height in rows |
| `fontSize` | `number` | `16` | Font size in pixels |
| `fontFamily` | `string` | `"'Courier New', monospace"` | CSS font family |
| `fontWeight` | `number` | `400` | Normal font weight |
| `fontWeightBold` | `number` | `700` | Bold font weight |
| `theme` | `Theme` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback buffer size in lines |
| `onData` | `(data: Uint8Array) => void` | — | Called when the user types or pastes |
| `onResize` | `(size: { cols: number; rows: number }) => void` | — | Called on terminal resize |
| `onTitleChange` | `(title: string) => void` | — | Called on OSC 0/2 title changes |
| `autoFit` | `boolean` | `false` | Automatically resize to fill the container |
| `className` | `string` | — | CSS class on the wrapper element |
| `style` | `CSSProperties` | — | Inline styles on the wrapper element |
| `renderMode` | `'auto' \| 'offscreen' \| 'main'` | `'auto'` | Main-thread or OffscreenCanvas rendering |
| `renderer` | `'auto' \| 'webgl' \| 'canvas2d'` | `'auto'` | Renderer backend selection |
| `useWorker` | `boolean` | auto-detect | Enable off-main-thread parser |
| `scrollInputMode` | `'terminal' \| 'page'` | `'terminal'` | Choose whether wheel and touch-pan gestures scroll terminal history or the ancestor page |
| `sharedContext` | `SharedContext` | — | Shared WebGL2 or Canvas2D context for multi-pane |
| `paneId` | `string` | — | Pane identifier when using shared context |

### TerminalHandle (Imperative Ref)

```typescript
const ref = useRef<TerminalHandle>(null);

ref.current?.write('\x1b[32mgreen text\x1b[0m\r\n');
ref.current?.resize(120, 40);
ref.current?.focus();
ref.current?.blur();
ref.current?.fit(); // Requires autoFit or FitAddon
```

## TerminalPane Component

[`TerminalPane`](https://github.com/rahulpandita/react-term/blob/main/packages/react/src/TerminalPane.tsx) renders a tree of terminal panes in horizontal or vertical split layouts. All panes share a rendering context, using WebGL2 when available and Canvas2D as the fallback.

```tsx
import { useRef } from 'react';
import { TerminalPane, type PaneLayout, type TerminalPaneHandle } from '@next_term/react';

const layout: PaneLayout = {
  type: 'horizontal',
  children: [
    { type: 'single', id: 'left' },
    { type: 'single', id: 'right' },
  ],
  sizes: [0.5, 0.5],
};

function SplitTerminal() {
  const paneRef = useRef<TerminalPaneHandle>(null);

  return (
    <TerminalPane
      layout={layout}
      onData={(paneId, data) => ptys[paneId].write(data)}
      ref={paneRef}
    />
  );
}

// Write to a specific pane:
paneRef.current?.getTerminal('left')?.write('data');

// Get all pane IDs:
paneRef.current?.getPaneIds(); // ['left', 'right']
```

### PaneLayout Type

```typescript
type PaneLayout =
  | { type: 'single'; id: string }
  | { type: 'horizontal'; children: PaneLayout[]; sizes?: number[] }
  | { type: 'vertical'; children: PaneLayout[]; sizes?: number[] };
```

`sizes` is an array of fractional weights such as `[0.5, 0.5]`. If omitted, children are distributed evenly.

### TerminalPaneProps

| Prop | Type | Description |
|------|------|-------------|
| `layout` | `PaneLayout` | Tree describing the pane structure |
| `onData` | `(paneId: string, data: Uint8Array) => void` | Input callback per pane |
| `theme` | `Theme` | Shared color theme |
| `fontSize` | `number` | Shared font size |
| `fontFamily` | `string` | Shared font family |
| `fontWeight` | `number` | Normal font weight |
| `fontWeightBold` | `number` | Bold font weight |
| `className` | `string` | CSS class on the root element |
| `style` | `CSSProperties` | Inline styles on the root element |
