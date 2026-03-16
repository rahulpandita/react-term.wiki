The `@react-term/native` package provides React Native terminal components with touch-first input, a Skia-based renderer, and hardware keyboard support.

Source: [`packages/native/src/`](https://github.com/rahulpandita/react-term/tree/main/packages/native/src)

## Component Layers

```mermaid
flowchart TD
  NT[NativeTerminal]
  TS[TerminalSurface]
  SKR[SkiaRenderer]
  GH[GestureHandler]
  KH[KeyboardHandler]
  BS[BufferSet + VTParser]

  NT --> TS
  NT --> SKR
  NT --> GH
  NT --> KH
  NT --> BS
  SKR -->|RenderCommand[]| TS
  GH -->|selection, scroll| NT
  KH -->|Uint8Array| NT
  BS -->|CellGrid| SKR
```

## NativeTerminal

[`NativeTerminal`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/NativeTerminal.tsx) is the top-level React Native component. It manages core VT parsing on the JS thread and drives a Skia render loop via `requestAnimationFrame`.

### Props (`NativeTerminalProps`)

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `cols` | `number` | `80` | Column count |
| `rows` | `number` | `24` | Row count |
| `fontSize` | `number` | `14` | Font size in pt |
| `fontFamily` | `string` | `'Menlo'` | Font name |
| `theme` | `Partial(Theme)` | VS Code Dark+ | Color theme |
| `scrollback` | `number` | `1000` | Scrollback limit |
| `onData` | `(data: Uint8Array) => void` | — | User input callback |
| `onResize` | `(size) => void` | — | Resize callback |
| `onRenderCommands` | `(commands: RenderCommand[]) => void` | — | Per-frame Skia commands |
| `style` | `Record(string, unknown)` | — | Style overrides |

### NativeTerminalHandle

```tsx
const termRef = useRef(NativeTerminalHandle)(null);

(NativeTerminal ref={termRef} ... /)

termRef.current.write('ls -la\r');
termRef.current.resize(80, 40);
termRef.current.focus();
termRef.current.blur();
```

## TerminalSurface

[`TerminalSurface`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/TerminalSurface.tsx) is a thin wrapper around the native rendering surface. It renders a `RCTView`-compatible element sized to the terminal dimensions. In a production build it would host a Metal/Vulkan native Fabric component; in the JS-fallback mode it provides a plain `View` that a `@shopify/react-native-skia` Canvas can draw into.

```ts
interface TerminalSurfaceProps {
  width: number;      // Device-independent pixels
  height: number;
  accessibilityLabel?: string;
  style?: Record(string, unknown);
  children?: React.ReactNode;
}
```

## SkiaRenderer

[`SkiaRenderer`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/renderer/SkiaRenderer.ts) generates a declarative list of `RenderCommand` objects for a Skia Canvas `onDraw` callback, keeping all rendering logic testable without native dependencies.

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
  opacity?: number;  // 0-1, used for selection overlay and cursor
}
```

### renderFrame()

`renderFrame(grid, cursor, selection)` produces commands in draw order:
1. Full-row background rects
2. Per-cell background rects (non-default backgrounds only)
3. Text glyphs
4. Underline / strikethrough line decorations
5. Selection overlay (semi-transparent rects)
6. Cursor (block at 50% opacity, underline 2px, or bar 2px)

Cell size is estimated as `width = ceil(fontSize × 0.6)`, `height = ceil(fontSize × 1.2)` — no canvas measurement needed in React Native.

## GestureHandler

`GestureHandler` translates touch events into terminal actions. Exported from `@react-term/core` (platform-agnostic).

```ts
const gesture = new GestureHandler(cellWidth, cellHeight, {
  onScroll: (deltaRows) => { /* scrollback navigation */ },
  onTap: (row, col) => { /* cursor placement or link activation */ },
  onDoubleTap: (row, col) => { /* word selection */ },
  onLongPress: (row, col) => { /* selection mode */ },
  onPinch: (scale) => { /* font size adjustment */ },
  onSelectionChange: (sel: SelectionRange | null) => { /* update selection state */ },
});

// Update after font size change
gesture.updateCellSize(newWidth, newHeight);
```

Recognized gestures: tap, double-tap, long-press, pinch, and scroll (single-finger swipe).

## KeyboardHandler

[`KeyboardHandler`](https://github.com/rahulpandita/react-term/blob/main/packages/native/src/input/KeyboardHandler.ts) translates hardware key events into VT sequences. It is pure logic with no React Native dependencies — the `NativeTerminal` component feeds events from a hidden `TextInput`.

```ts
const keyboard = new KeyboardHandler((data: Uint8Array) => {
  onDataCallback(data);
});

// From TextInput onKeyPress
keyboard.handleKeyPress('ArrowUp', { ctrl: false, alt: false, shift: false, meta: false });

// From TextInput onChangeText / paste
keyboard.handleTextInput('hello world');

// Toggle application cursor keys (DECCKM)
keyboard.setApplicationCursorKeys(true);
```

### KeyModifiers

```ts
interface KeyModifiers {
  ctrl: boolean;
  alt: boolean;
  shift: boolean;
  meta: boolean;
}
```

Key mapping follows DOM `KeyboardEvent.key` names. Ctrl+letter sends control characters (e.g. Ctrl+C → `\x03`). Alt+key sends ESC-prefixed sequences. Meta combos pass through as OS shortcuts. Function keys F1–F12, arrow keys (normal and application mode), Home, End, Page Up/Down, and Insert are all mapped.
