react-term maintains a parallel DOM alongside the visible canvas to support screen readers and assistive technologies.

Source: [`packages/web/src/accessibility.ts`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts)

## AccessibilityManager

`AccessibilityManager` builds and maintains an invisible DOM tree that mirrors the terminal's visible content. Screen readers interact with this DOM rather than the canvas.

### DOM structure

The accessibility tree is a `(div role="grid")` positioned over the canvas with CSS properties that hide it visually while keeping it available to assistive technology:

```css
position: absolute;
clip: rect(0, 0, 0, 0);
width: 1px;
height: 1px;
overflow: hidden;
opacity: 0;
pointer-events: none;
```

Each row is a child element with `role="row"` containing `role="gridcell"` elements. An `aria-live` region announces new terminal output to screen readers.

### Update throttling

The accessibility DOM is updated at most every 100 ms (10 Hz). This prevents excessive DOM churn during high-throughput terminal output (e.g., `cat` of a large file) while still keeping the screen reader content reasonably current.

The update cycle:
1. `schedule()` — set a 100 ms timer if not already pending
2. `flush()` — read dirty rows from the `CellGrid` using `extractRowText`, update the corresponding DOM row elements, announce changes via the `aria-live` region

### extractRowText

The `extractRowText(grid, row)` utility reads the cell codepoints for a given row from the `CellGrid` and joins them into a plain string, which is used as the text content of the corresponding accessibility DOM row.

## ARIA attributes

| Element | Role | Attribute | Value |
|---------|------|-----------|-------|
| Container | `grid` | `aria-label` | Terminal |
| Row | `row` | `aria-rowindex` | 1-based row number |
| Cell | `gridcell` | — | Row text content |
| Live region | — | `aria-live` | `polite` |

## Screen reader support

The parallel ARIA DOM approach allows screen readers to navigate the terminal grid using standard table/grid navigation commands. The live region announces new output automatically when new content is written and the 100 ms debounce window expires.

> **Note:** Screen reader support is best-effort. Terminal applications that frequently overwrite lines (e.g., progress bars, interactive TUIs) may produce noisy announcements. Consider disabling the live region for applications where this is disruptive.
