The `@next_term/native` package provides a React Native terminal implementation using the Skia renderer, touch gesture handling, and hardware keyboard support. Source: [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src).

```mermaid
flowchart TD
  NT["NativeTerminal"] --> VTP["VTParser (`@next_term/core`)"]
  NT --> SR["SkiaRenderer"]
  NT --> GH["GestureHandler"]
  NT --> KH["KeyboardHandler"]
  SR --> RC["RenderCommand[]"] 
  RC --> SC["Skia Canvas"]
  GH --> GS["GestureState"]
  KH --> VT["VT sequences"]
  VT --> VTP
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level React Native component. It wires together `VTParser`, `SkiaRenderer`, `GestureHandler`, and `KeyboardHandler`.

Core VT parsing runs on the JS thread (identical to the web implementation; can be moved to a JSI thread in future). The `SkiaRenderer` produces a `RenderCommand[]` array each frame that the Skia Canvas consumes declaratively.

### NativeTerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size in points |
| `fontFamily` | `string` | `'Menlo'` | Font family |
| `theme` | `Partial(Theme)` | `DEFAULT_THEME` | Color scheme |
| `scrollback` | `number` | `1000` | Scrollback buffer lines |
| `onData` | `(data: Uint8Array) => void` | — | Called when user produces input |
| `onResize` | `(size: {cols, rows}) => void` | — | Called on resize |
| `onRenderCommands` | `(cmds: RenderCommand[]) => void` | — | Called each frame with Skia render commands |
| `style` | `Record(string, unknown)` | — | React Native style |

### NativeTerminalHandle

| Method | Signature | Description |
|--------|-----------|-------------|
| `write` | `(data: string \| Uint8Array) => void` | Write PTY data |
| `resize` | `(cols: number, rows: number) => void` | Resize terminal |
| `focus` | `() => void` | Focus keyboard input |
| `blur` | `() => void` | Blur keyboard input |

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) translates `CellGrid` state into a flat list of `RenderCommand` objects consumed by a React Native Skia Canvas:

```ts
type RenderCommand =
  | { type: 'rect'; x: number; y: number; w: number; h: number; color: string }
  | { type: 'text'; x: number; y: number; text: string; color: string; bold: boolean; italic: boolean }
  | { type: 'cursor'; x: number; y: number; w: number; h: number; style: 'block' | 'underline' | 'bar' };
```

The renderer iterates dirty rows and emits background rect commands followed by text commands, minimizing the number of Skia draw calls.

## GestureHandler

[`GestureHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/GestureHandler.ts) translates React Native touch events into terminal actions:

- **Tap** — moves focus and positions cursor
- **Long press** — triggers selection mode
- **Pan/drag** — extends selection
- **Pinch** — adjusts font size (configurable via `GestureConfig`)

`GestureState` enum tracks the current gesture phase (`Idle`, `Tapping`, `Selecting`, `Scrolling`, `Pinching`).

**GestureConfig** options control sensitivity thresholds for each gesture type.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates hardware keyboard events (from a physical keyboard or Bluetooth keyboard) into VT byte sequences:

- Maps `KeyboardEvent` key names to VT escape sequences
- Tracks modifier state via `KeyModifiers` bitmask: `Shift`, `Alt`/`Meta`, `Ctrl`
- Emits sequences compatible with the VT100/ANSI standard

```ts
const KeyModifiers = {
  Shift: 0x01,
  Alt:   0x02,
  Ctrl:  0x04,
  Meta:  0x08,
} as const;
```
