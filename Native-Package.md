`@next_term/native` provides a React Native terminal component with touch-first input, a React Native Skia renderer, and TurboModule-ready native bindings.

Source: [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

## Component Architecture

```mermaid
flowchart LR
  App[Application] --> NT[NativeTerminal]
  NT --> TS[TerminalSurface]
  NT --> GH[GestureHandler]
  NT --> KH[KeyboardHandler]
  TS --> SR[SkiaRenderer]
  TS --> BS[BufferSet]
  TS --> VTP[VTParser]
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level component. It composites all native subsystems — `BufferSet`, `VTParser`, `SkiaRenderer`, `GestureHandler`, and `KeyboardHandler` — and drives a `requestAnimationFrame` render loop.

### NativeTerminalProps

| Prop | Type | Description |
|------|------|-------------|
| `cols` | `number` | Terminal columns |
| `rows` | `number` | Terminal rows |
| `fontSize` | `number` | Font size |
| `fontFamily` | `string` | Font family |
| `theme` | `Partial(Theme)` | Color theme |
| `scrollback` | `number` | Scrollback lines |
| `onData` | `(data: Uint8Array) => void` | Outbound data callback |
| `onResize` | `(size) => void` | Resize callback |
| `onRenderCommands` | `(cmds: RenderCommand[]) => void` | Custom Skia render hook |
| `style` | `ViewStyle` | React Native style |

### NativeTerminalHandle

```ts
interface NativeTerminalHandle {
  write(data: string | Uint8Array): void;
  resize(cols: number, rows: number): void;
  focus(): void;
  blur(): void;
}
```

## TerminalSurface

`TerminalSurface` is the low-level rendering surface component. It exposes `TerminalSurfaceProps` for consumers who want fine-grained control over the buffer and render pipeline without the input-handling overhead of `NativeTerminal`.

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) produces a declarative `RenderCommand[]` list consumed by the React Native Skia `(Canvas)` component.

### RenderCommand

```ts
type RenderCommand =
  | { type: 'rect'; x: number; y: number; width: number; height: number; color: string }
  | { type: 'text'; x: number; y: number; text: string; fontSize: number;
      fontFamily: string; bold?: boolean; italic?: boolean; color: string }
  | { type: 'line'; x: number; y: number; width: number; color: string; opacity?: number };
```

`SkiaRenderer` handles:
- Cell-by-cell background rect generation
- Glyph rendering with bold/italic variants
- Underline and strikethrough decoration lines
- Inverse video mode
- Full 256-color palette (same `build256Palette` as the web renderer)

## GestureHandler

`GestureHandler` translates React Native touch events into mouse protocol sequences:

- **Tap** — mouse click at the tapped cell
- **Drag** — mouse button drag (selection)
- **Scroll** — two-finger scroll, translated to mouse wheel sequences
- **Long press** — triggers paste UI

Gesture state is tracked via the `GestureState` enum and configured via `GestureConfig`.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) handles hardware keyboard input on physical keyboard-equipped devices:

- `handleKeyPress(key, modifiers)` — maps DOM key names to VT escape sequences
- `handleTextInput(text)` — handles printable character input
- `setApplicationCursorKeys(bool)` — switches between normal and application cursor key mode (DECCKM)
- Supports `KeyModifiers`: `{ ctrl, alt, shift, meta }`
- Pure logic with no React Native dependencies — can be unit-tested independently
