The `@next_term/native` package ([`packages/native/`](https://github.com/rahulpandita/react-term/tree/main/packages/native)) provides a terminal emulator for React Native using [React Native Skia]((shopify.github.io/redacted) for rendering.

## Component Layers

```mermaid
flowchart TD
  NT["NativeTerminal\n(public API)"] --> TS["TerminalSurface\n(rendering surface)"]
  NT --> GH["GestureHandler\n(touch input)"]
  NT --> KH["KeyboardHandler\n(hardware keyboard)"]
  TS --> SR["SkiaRenderer\n(declarative RenderCommands)"]
  SR --> SK["React Native Skia\n(`@shopify/react-native-skia`)"]
  NT --> BS["BufferSet\n(`@next_term/core`)"]
  NT --> VP["VTParser\n(`@next_term/core`)"]
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level component. It owns a `BufferSet`, a `VTParser`, a `SkiaRenderer`, a `GestureHandler`, and a `KeyboardHandler`, and drives a `requestAnimationFrame` render loop.

### NativeTerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | 80 | Terminal columns |
| `rows` | `number` | 24 | Terminal rows |
| `fontSize` | `number` | 14 | Font size |
| `fontFamily` | `string` | — | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | 1000 | Scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | User output callback |
| `onResize` | `(size: {cols, rows}) => void` | — | Resize callback |
| `onRenderCommands` | `(cmds: RenderCommand[]) => void` | — | Raw render command stream |
| `style` | `ViewStyle` | — | React Native view style |

### NativeTerminalHandle

```ts
interface NativeTerminalHandle {
  write(data: Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
}
```

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) translates a `CellGrid` into a declarative array of `RenderCommand` objects consumed by React Native Skia.

### RenderCommand

```ts
type RenderCommand =
  | { type: 'rect';  x: number; y: number; width: number; height: number; color: string }
  | { type: 'text';  x: number; y: number; text: string; fontSize: number;
      fontFamily: string; color: string; bold?: boolean; italic?: boolean }
  | { type: 'line';  x: number; y: number; width: number; color: string };
```

Attribute bits (`ATTR_BOLD`, `ATTR_ITALIC`, `ATTR_UNDERLINE`, `ATTR_STRIKETHROUGH`, `ATTR_INVERSE`) are decoded from the cell's word 1 field. A 256-color palette is built via `build256Palette()`. `getCellSize()` returns `{ width, height }` for layout calculations.

## GestureHandler

`GestureHandler` recognizes touch gestures and maps them to VT mouse sequences:

| Gesture | Action |
|---------|--------|
| Tap | Mouse click |
| Long press | Selection start |
| Pan | Scroll or selection extend |
| Pinch | Font size adjustment (if enabled) |

Gesture state is tracked via the `GestureState` enum. `GestureConfig` controls sensitivity thresholds.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) maps hardware keyboard events to VT byte sequences. It is pure logic with no React Native dependencies, making it easy to unit test.

```ts
interface KeyModifiers {
  ctrl: boolean;
  alt: boolean;
  shift: boolean;
  meta: boolean;
}

handler.handleKeyPress(key: string, modifiers: KeyModifiers): void;
handler.handleTextInput(text: string): void;
handler.setApplicationCursorKeys(enable: boolean): void;
```

DOM key names (e.g. `'ArrowUp'`, `'Backspace'`, `'F1'`) are mapped to the appropriate VT sequences.

## TerminalSurface

`TerminalSurface` is the lower-level rendering surface for consumers who want direct control over the Skia canvas. `TerminalSurfaceProps` accepts the same visual options as `NativeTerminal` but exposes the raw `RenderCommand[]` stream instead of managing input.
