react-term maintains a **parallel DOM** that mirrors the visible terminal content for screen readers and assistive technologies.

## AccessibilityManager

**Source:** [`packages/web/src/accessibility.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts)

### Parallel DOM Structure

A visually-hidden container is inserted alongside the `(canvas)` element:

```html
(div
  role="grid"
  aria-label="Terminal output"
  aria-readonly="true"
  style="position:absolute; left:-9999px; top:-9999px;"
)
  (div role="row")
    <span role="gridcell">ls -la</span>
    <span role="gridcell"> </span>
    ...
  (/div)
  ...
(/div)
```

| ARIA attribute | Value | Purpose |
|---|---|---|
| `role="grid"` | container | Identifies the terminal as a grid widget |
| `aria-label` | `"Terminal output"` | Announces the widget to screen reader users |
| `aria-readonly="true"` | container | Signals that the content is read-only |
| `role="row"` | per row | One element per visible terminal row |
| `role="gridcell"` | per cell | Individual character cells |

### Throttled Updates

The parallel DOM is updated at a maximum rate of **10 Hz** (every 100 ms) to avoid excessive CPU usage when the terminal is receiving high-speed output (e.g., log tailing, build output).

Updates are batched: `notifyUpdate()` schedules a DOM refresh; if called again before the 100 ms window expires, the pending update absorbs the new content.

```ts
accessibilityManager.notifyUpdate(); // call after each render frame
accessibilityManager.dispose();       // removes the DOM node and clears timers
```

### Text Extraction

```ts
extractRowText(grid: CellGrid, row: number): string
```

Extracted text strips trailing whitespace and handles wide (double-width) characters by skipping the phantom second cell. This produces clean text for screen reader announcement.

## Enabling Screen Reader Support

The `AccessibilityManager` is instantiated automatically by `WebTerminal`. No additional configuration is required. Screen readers (NVDA, JAWS, VoiceOver, Orca) will discover the `role="grid"` element and can navigate rows and cells.

### Browser Behavior

- **NVDA / JAWS (Windows)** — navigate the grid with arrow keys; each `gridcell` is read aloud
- **VoiceOver (macOS/iOS)** — supports grid navigation; swipe or arrow through rows
- **Orca (Linux)** — reads `gridcell` content in browse mode

### Keyboard Focus

The terminal `(canvas)` element receives `tabindex="0"` so it is focusable via keyboard. When focused, key events are captured for terminal input. Screen reader users can switch between the canvas (for input) and the parallel DOM (for reading output).

## Limitations

- The parallel DOM reflects only the **visible viewport** rows, not scrollback history
- High-frequency output is throttled; at very high data rates some intermediate content may not be announced
- Color and style attributes (bold, italic, SGR colors) are not reflected in the ARIA DOM — only plain text
