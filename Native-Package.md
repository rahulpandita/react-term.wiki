The `@react-term/native` package provides terminal emulation for React Native. It uses the same `@react-term/core` data model as the web package, with a Skia-based renderer and touch/keyboard input layer.

**Source:** [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

## Component Architecture

```mermaid
flowchart TD
  NT["NativeTerminal\nReact component"]
  GH["GestureHandler\ntouch → selection/scroll"]
  KH["KeyboardHandler\nhardware keys → VT sequences"]
  VTP["VTParser\nfrom `@react-term/core`"]
  BS["BufferSet\nfrom `@react-term/core`"]
  SR["SkiaRenderer\nRenderCommand[]"]
  SC["Skia Canvas\n@shopify/react-native-skia"]

  NT --> GH
  NT --> KH
  NT --> VTP
  VTP --> BS
  BS --> SR
  SR -->|"RenderCommand[]"| SC
  KH -->|"VT bytes"| VTP
  GH -->|"selection"| SR
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is a `forwardRef` React Native component.

### NativeTerminalProps

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Terminal columns |
| `rows` | `number` | `24` | Terminal rows |
| `fontSize` | `number` | `14` | Font size |
| `fontFamily` | `string` | `'Menlo'` | Font family |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Max scrollback lines |
| `onData` | `(data: Uint8Array) => void` | — | PTY input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onRenderCommands` | `(commands: RenderCommand[]) => void` | — | Per-frame render command callback |
| `style` | `Record(string, unknown)` | — | React Native style |

### NativeTerminalHandle

```ts
const ref = useRef(NativeTerminalHandle)(null);
ref.current?.write('Hello!\r\n');   // string or Uint8Array
ref.current?.resize(100, 30);
ref.current?.focus();
ref.current?.blur();
```

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) produces a declarative list of `RenderCommand` objects instead of drawing directly, keeping rendering logic fully testable without native dependencies.

The command list is consumed by a `@shopify/react-native-skia` `Canvas` component in a single pass.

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
  opacity?: number;   // 0–1; used for selection overlay and cursor
}
```

Each frame the renderer emits:
1. Background `rect` commands for non-default background colors and selection
2. `text` commands for visible characters with their colors and font attributes
3. A cursor `rect` command
4. `line` commands for underline decorations

## GestureHandler

`GestureHandler` translates React Native touch events to terminal actions:

- Tap → position cursor
- Long press → start text selection
- Pan → extend selection or scroll
- Pinch → not implemented (reserved for font scaling)

### GestureState enum

```ts
enum GestureState { IDLE, SELECTING, SCROLLING }
```

### GestureConfig

```ts
interface GestureConfig {
  longPressDuration?: number;  // ms before selection starts (default: 500)
  scrollSensitivity?: number;  // pixels per scroll line (default: 20)
}
```

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates React Native key events to VT escape sequences. It has no React Native dependencies — the `NativeTerminal` component feeds events from a hidden `TextInput` into this handler.

### KeyModifiers

```ts
interface KeyModifiers {
  ctrl: boolean;
  alt: boolean;
  shift: boolean;
  meta: boolean;
}
```

### Usage

```ts
const kb = new KeyboardHandler((data: Uint8Array) => {
  parser.write(data);
});

// From React Native TextInput's onKeyPress:
kb.handleKeyPress('Enter', { ctrl: false, alt: false, shift: false, meta: false });
kb.handleKeyPress('ArrowUp', { ctrl: false, alt: false, shift: false, meta: false });

// Toggle application cursor keys mode (DECCKM)
kb.setApplicationCursorKeys(true);
```

Key names follow the DOM `KeyboardEvent.key` convention (`'Enter'`, `'Backspace'`, `'ArrowUp'`, `'a'`, `'A'`, etc.).
