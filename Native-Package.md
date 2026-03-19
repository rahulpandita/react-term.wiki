**Package:** `@react-term/native`  
**Source:** [`packages/native/src/`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/)

React Native terminal emulator. Runs `VTParser` + `BufferSet` from [[Core Package|Core-Package]] on the JS thread and renders via a declarative `SkiaRenderer`.

## Component Layers

```mermaid
flowchart TB
    A[NativeTerminal] --> B[GestureHandler]
    A --> C[KeyboardHandler]
    A --> D[BufferSet + VTParser]
    A --> E[SkiaRenderer]
    E --> F[RenderCommand\[\]]
    F --> G[React Native Skia Canvas]
```

## NativeTerminal

**Source:** [`packages/native/src/NativeTerminal.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx)

### Props

```ts
interface NativeTerminalProps {
  cols: number;
  rows: number;
  fontSize: number;
  fontFamily: string;
  theme?: Partial(Theme);
  scrollback?: number;
  onData?: (data: string) => void;
  onResize?: (cols: number, rows: number) => void;
  onRenderCommands?: (commands: RenderCommand[]) => void;
}
```

`onRenderCommands` fires after each render frame with the full list of draw commands, enabling custom renderers or testing without a real Skia surface.

### Handle (ref)

```ts
interface NativeTerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
}
```

### Render Loop

The component drives a `requestAnimationFrame` loop that:

1. Checks `BufferSet.active.grid` for dirty rows
2. Calls `SkiaRenderer.renderFrame(grid, cursor, selection)` to produce `RenderCommand[]`
3. Updates the Skia canvas via `React.createElement('RCTView', ...)` with the computed surface dimensions

## SkiaRenderer

**Source:** [`packages/native/src/renderer/SkiaRenderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts)

Produces a declarative list of `RenderCommand` objects for each frame. The caller passes these to a React Native Skia `(Canvas)` for actual drawing.

### RenderCommand

`RenderCommand` is a typed discriminated union:

```ts
type RenderCommand =
  | { type: 'background'; row: number; col: number; width: number; color: string }
  | { type: 'glyph';      row: number; col: number; char: string; color: string; bold: boolean; italic: boolean }
  | { type: 'cursor';     row: number; col: number; style: 'block' | 'underline' | 'bar'; color: string }
  | { type: 'selection';  row: number; startCol: number; endCol: number; color: string };
```

### Methods

```ts
renderFrame(
  grid: CellGrid,
  cursor: CursorState,
  selection?: SelectionRange
): RenderCommand[]

getCellSize(): { width: number; height: number }
setTheme(theme: Theme): void
setFont(fontSize: number, fontFamily: string): void
```

## GestureHandler

**Source:** [`packages/native/src/input/`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/)

Handles touch input and maps gestures to terminal actions.

```ts
interface GestureConfig {
  onScroll?:          (deltaY: number) => void;
  onTap?:             (row: number, col: number) => void;
  onDoubleTap?:       (row: number, col: number) => void;
  onLongPress?:       (row: number, col: number) => void;
  onPinch?:           (scale: number) => void;
  onSelectionChange?: (selection: SelectionRange | null) => void;
}
```

| Gesture | Terminal Action |
|---|---|
| Scroll | Scroll the viewport |
| Tap | Move cursor / dismiss selection |
| Double-tap | Select word at position |
| Long-press | Start text selection |
| Pinch | Adjust font size |
| Pan after long-press | Extend selection |

## KeyboardHandler

**Source:** [`packages/native/src/input/KeyboardHandler.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts)

Translates hardware keyboard events to VT escape sequences.

```ts
interface KeyModifiers {
  ctrl:  boolean;
  alt:   boolean;
  shift: boolean;
  meta:  boolean;
}
```

### Key Mapping Examples

| Key | Sequence |
|---|---|
| Arrow Up | `\x1b[A` |
| Arrow Down | `\x1b[B` |
| Arrow Right | `\x1b[C` |
| Arrow Left | `\x1b[D` |
| F1–F12 | `\x1bOP` … `\x1b[24~` |
| Ctrl+C | `\x03` |
| Ctrl+D | `\x04` |
| Ctrl+Z | `\x1a` |
| Tab | `\x09` |
| Backspace | `\x7f` |
| Enter | `\r` |

Modifier keys (Ctrl, Alt, Shift, Meta) adjust the emitted sequence following standard VT modifier encoding (`1;2` suffix for shifted, `1;3` for alt, etc.).

## Usage Example

```tsx
import { NativeTerminal, type NativeTerminalHandle } from '`@react-term/native`';
import { useRef } from 'react';

const ref = useRef(NativeTerminalHandle)(null);

(NativeTerminal
  ref={ref}
  cols={80}
  rows={24}
  fontSize={14}
  fontFamily="Menlo"
  onData={(data) =) pty.write(data)}
  onResize={(cols, rows) => pty.resize(cols, rows)}
/>

// Feed PTY output into the terminal
pty.onData((chunk) => ref.current?.write(chunk));
```
