The [`@next_term/native`](https://github.com/rahulpandita/react-term/tree/main/packages/native) package provides React Native terminal components. VT parsing uses the same `@next_term/core` primitives as the web package; rendering produces declarative [`RenderCommand`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) objects that a `@shopify/react-native-skia` Canvas can consume.

## Component Layers

```mermaid
flowchart TD
  NT[NativeTerminal]
  TS[TerminalSurface\nRCTView / Fabric surface]
  SR[SkiaRenderer\nRenderCommand[]]
  GH[GestureHandler\ntouch → terminal actions]
  KH[KeyboardHandler\nkey → VT sequences]
  BS[BufferSet + VTParser\n@next_term/core]

  NT --> BS
  NT --> SR
  NT --> GH
  NT --> KH
  NT --> TS
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level React Native component. It manages the `BufferSet`, `VTParser`, `SkiaRenderer`, `GestureHandler`, and `KeyboardHandler` lifecycles.

### NativeTerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size in px |
| `fontFamily` | `string` | `'Menlo'` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark | Color theme |
| `scrollback` | `number` | `1000` | Scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | User input callback |
| `onResize` | `(size: {cols, rows}) => void` | — | Resize callback |
| `onRenderCommands` | `(cmds: RenderCommand[]) => void` | — | Called each frame with Skia render commands |
| `style` | `Record(string, unknown)` | — | View style overrides |

### NativeTerminalHandle (imperative ref)

| Method | Signature | Description |
|--------|-----------|-------------|
| `write` | `(data: string \| Uint8Array) => void` | Write data to terminal |
| `resize` | `(cols: number, rows: number) => void` | Resize terminal |
| `focus` | `() => void` | Focus input |
| `blur` | `() => void` | Blur input |

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is a thin wrapper that renders an `RCTView`-compatible element. In production it would be replaced with a Fabric native component hosting a Metal/Vulkan rendering surface. Its props:

| Prop | Type | Description |
|------|------|-------------|
| `width` | `number` | Surface width (device-independent px) |
| `height` | `number` | Surface height (device-independent px) |
| `accessibilityLabel` | `string` | Accessibility label (default: `'Terminal'`) |
| `children` | `ReactNode` | Skia Canvas or other content |

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) produces a declarative `RenderCommand[]` list on each frame, keeping all rendering logic testable without native dependencies.

**RenderCommand types:**

| `type` | Fields | Purpose |
|--------|--------|---------|
| `'rect'` | `x, y, width, height, color, opacity?` | Cell background, cursor, selection overlay |
| `'text'` | `x, y, color, text, fontSize, fontFamily, bold?, italic?` | Glyph rendering |
| `'line'` | `x, y, width, color` | Underline decoration |

A Skia Canvas consumer maps these commands to `(Rect)`, `(Text)`, and `(Line)` components in the `onDraw` callback. The renderer uses the same 256-color palette builder as the web `Canvas2DRenderer`.

## GestureHandler

`GestureHandler` is re-exported from `@next_term/core` — the same implementation is shared between web (DOM touch events) and native (React Native gesture events). It recognizes:

- **Tap** — focus the terminal
- **Pan** — scroll the viewport
- **Long press** — begin text selection
- **Pinch** — zoom font size

The `GestureState` enum tracks the current gesture state (`IDLE`, `TAP`, `SCROLL`, `SELECT`, `ZOOM`). Configuration is passed via `GestureConfig`.

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates React Native key events to VT escape sequences. It mirrors the logic of `@next_term/web`'s `InputHandler`:

- `handleKeyPress(key, modifiers)` — accepts DOM-style key names (`'Enter'`, `'ArrowUp'`, `'a'`) with `KeyModifiers` (`ctrl`, `alt`, `shift`, `meta`)
- `handleTextInput(text)` — handles IME composition and multi-character paste
- `setApplicationCursorKeys(enabled)` — toggles `\x1bOA` vs `\x1b[A` arrow key encoding

Input is fed via a hidden `TextInput` equivalent in the NativeTerminal component.
