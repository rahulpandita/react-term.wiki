react-term implements accessibility via a parallel DOM tree that mirrors terminal output for screen readers, using ARIA roles and a live region for announcements.

Source: [`packages/web/src/accessibility.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts)

## AccessibilityManager

`AccessibilityManager` creates and maintains two hidden DOM structures alongside the terminal's `(canvas)` element:

1. **ARIA grid** (`role="grid"`) — a `(div)` containing one child `(div role="row")` per terminal row, each populated with the row's text content. This gives screen readers a structured view of the full terminal output.
2. **Live region** (`role="log"`, `aria-live="polite"`) — a `(div)` into which text announcements can be appended for screen reader broadcast.

Both elements are visually hidden using absolute positioning, zero dimensions, and `clip-path: inset(50%)`. They are *not* `display: none` or `visibility: hidden`, which would cause screen readers to ignore them.

## ARIA Structure

```html

(div role="grid" aria-label="Terminal output" aria-readonly="true")
  (div role="row" aria-posinset="1" aria-setsize="24")line 1 text(/div)
  (div role="row" aria-posinset="2" aria-setsize="24")line 2 text(/div)
  
(/div)


(div role="log" aria-live="polite" aria-relevant="additions")
  <span>recent output chunk</span>
(/div)
```

| ARIA attribute | Value | Purpose |
|----------------|-------|---------|
| `role="grid"` | — | Marks the container as a structured data table |
| `aria-label` | `"Terminal output"` | Describes the grid to screen reader users |
| `aria-readonly` | `"true"` | Indicates the grid is not editable |
| `role="row"` | — | Each terminal row |
| `aria-posinset` | row index (1-based) | Row position in the grid |
| `aria-setsize` | total row count | Total number of rows |
| `role="log"` | — | Announces additions to screen readers |
| `aria-live` | `"polite"` or `"assertive"` | Priority for announcements |

## Update Throttling

The `update()` method is called after every render frame. It compares `isDirty(row)` flags from the `CellGrid` and updates only changed rows. Updates are throttled to **10 Hz** (100 ms minimum interval) to avoid excessive CPU usage:

```ts
accessibilityManager.update(); // safe to call every frame
```

If `update()` is called again while a throttle timer is pending, the call is coalesced — the pending timer will fire a second update after the interval.

## Announcements

Use `announce()` to broadcast arbitrary text to screen readers via the live region:

```ts
accessibilityManager.announce('Connection established', 'polite');
accessibilityManager.announce('Error: connection lost', 'assertive');
```

The live region retains the last 20 announcement spans; older spans are pruned to prevent unbounded DOM growth.

## Resize Handling

When the terminal is resized, call `setGrid()` to update the accessibility tree dimensions:

```ts
accessibilityManager.setGrid(newGrid, newRows, newCols);
```

Row elements are added or removed as needed, and `aria-posinset` / `aria-setsize` attributes are updated on all rows.

## Text Extraction

The `extractRowText(grid, row)` helper reads a row from a `CellGrid` and returns trimmed plain text. Trailing whitespace is stripped for cleaner screen reader output. Codepoints at or below `0x20` (space) are rendered as a space character.
