react-term provides screen reader support through a parallel DOM approach: an off-screen `(div)` tree mirrors the terminal's visible cell content and is kept in sync with the renderer.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) is instantiated by `WebTerminal` and attached to the terminal's container element.

### Parallel DOM Structure

The accessibility tree is an absolutely-positioned, transparent container that overlays the canvas but does not capture pointer events:

```html
(div class="terminal-container")
  
  (canvas)(/canvas)

  
  (div role="grid" aria-label="Terminal" aria-live="polite")
    (div role="row")row 0 text content(/div)
    (div role="row")row 1 text content(/div)
    
  (/div)

  
  (div aria-live="polite" aria-atomic="true")(/div)
(/div)
```

### Update Throttling

Accessibility tree updates are throttled to **10 Hz** (100 ms intervals) to avoid excessive CPU usage during high-throughput terminal output. When `update()` is called:

1. If no timer is pending, schedule an update in 100 ms
2. On the timer callback, call `extractRowText` for each dirty row and update the corresponding `role="row"` element's `textContent`
3. Reset dirty tracking

### `extractRowText`

```ts
export function extractRowText(grid: CellGrid, row: number): string
```

Reads codepoints from `CellGrid` for the given row, converts each to a character (or a space for control/blank cells), and trims trailing whitespace. The result is a clean string representation of the terminal row for screen reader consumption.

### ARIA Roles and Attributes

| Element | Role / Attribute | Purpose |
|---------|------------------|---------|
| Tree container | `role="grid"` | Identifies the terminal as an interactive grid |
| Tree container | `aria-label="Terminal"` | Names the grid for screen readers |
| Tree container | `aria-live="polite"` | Announces terminal output without interrupting the user |
| Row elements | `role="row"` | Maps each terminal row to an ARIA row |
| Live region | `aria-live="polite"` | For explicit announcements (e.g., bell, title change) |
| Live region | `aria-atomic="true"` | Reads the announcement as a complete unit |

### Lifecycle

`AccessibilityManager` is created once per `WebTerminal` instance and disposed when the terminal is destroyed. It calls `dispose()` to detach the DOM elements and cancel any pending throttle timers.
