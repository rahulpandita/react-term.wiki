`@react-term/native` provides a React Native terminal component with a declarative Skia-based renderer, touch gesture handling, and hardware keyboard support. The package uses `@react-term/core` for all VT parsing and buffer management.

```mermaid
graph TD
    NT["NativeTerminal (React component)"]
    VTP["VTParser (`@react-term/core`)"]
    SKR["SkiaRenderer"]
    GH["GestureHandler"]
    KH["KeyboardHandler"]
    RCV["RCTView / Skia Canvas"]

    NT --> VTP
    NT --> SKR
    NT --> GH
    NT --> KH
    SKR --> RCV
    GH --> RCV
    KH --> NT
```

## NativeTerminal Component

**Source:** [`packages/native/src/NativeTerminal.tsx`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx)

### Props

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Terminal columns |
| `rows` | `number` | Terminal rows |
| `fontSize` | `number` | Font size in dp |
| `fontFamily` | `string` | Font family |
| `theme` | `Partial(Theme)` | Color theme |
| `scrollback` | `number` | Scrollback line count |
| `onData` | `(data: Uint8Array) => void` | User input callback |
| `onResize` | `(size) => void` | Resize callback |
| `onRenderCommands` | `(cmds: RenderCommand[]) => void` | Called each frame with render commands |
| `style` | `ViewStyle` | Style for the container view |

### NativeTerminalHandle (Imperative Ref)

| Method | Description |
|--------|-------------|
| `write(data: Uint8Array \| string)` | Feed data to the terminal |
| `resize(cols, rows)` | Resize the terminal |
| `focus()` | Request keyboard focus |
| `blur()` | Release keyboard focus |

`NativeTerminal` uses `@react-term/core`'s `BufferSet` and `VTParser` for terminal emulation. Each frame, it calls `SkiaRenderer.renderFrame()` and passes the resulting `RenderCommand[]` to the `onRenderCommands` prop, which the host application renders using `@shopify/react-native-skia`.

## SkiaRenderer

**Source:** [`packages/native/src/renderer/SkiaRenderer.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts)

`SkiaRenderer` generates declarative `RenderCommand[]` arrays describing what to draw. It makes no direct Skia calls, making it fully testable without native dependencies.

### RenderCommand

```ts
interface RenderCommand {
  type: 'rect' | 'text' | 'line';
  x: number;
  y: number;
  width?: number;
  height?: number;
  color: string;
  text?: string;
  fontSize?: number;
  fontFamily?: string;
  bold?: boolean;
  italic?: boolean;
  opacity?: number;
}
```

### Methods

| Method | Description |
|--------|-------------|
| `renderFrame(grid, cursor, selection)` | Returns `RenderCommand[]` for the current frame |
| `getCellSize()` | Returns `{ width, height }` in dp |
| `setTheme(theme)` | Update color theme |
| `setFont(fontSize, fontFamily)` | Update font |

## GestureHandler

**Source:** [`packages/native/src/input/GestureHandler.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/GestureHandler.ts)

Translates React Native touch events into cell-aware terminal actions. Pixel coordinates are converted to row/col using the cell dimensions from `SkiaRenderer.getCellSize()`.

### GestureConfig Callbacks

| Callback | Description |
|----------|-------------|
| `onScroll(deltaRows)` | Vertical scroll |
| `onTap(row, col)` | Single tap — move cursor or focus |
| `onDoubleTap(row, col)` | Double tap — word selection |
| `onLongPress(row, col)` | Long press — context menu or selection start |
| `onPinch(scale)` | Pinch — font size adjustment |
| `onSelectionChange(selection)` | Selection range changed |

## KeyboardHandler

**Source:** [`packages/native/src/input/KeyboardHandler.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts)

Translates hardware key events to VT byte sequences. Input is fed from a hidden React Native `TextInput` component that captures keyboard events without displaying text.

### handleKeyPress

```ts
handler.handleKeyPress(key: string, modifiers: KeyModifiers): Uint8Array
```

- `key` — DOM `KeyboardEvent.key` naming (e.g. `"Enter"`, `"ArrowUp"`, `"a"`, `"F1"`)
- `modifiers` — `{ ctrl: boolean, alt: boolean, shift: boolean, meta: boolean }`

Supports `applicationCursorKeys` mode toggle: when enabled, arrow keys send `\x1bOA`–`\x1bOD` instead of `\x1b[A`–`\x1b[D`.
