react-term provides screen reader support through a parallel DOM architecture that mirrors terminal content as structured HTML, alongside an ARIA live region for announcing new output.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) is instantiated by `WebTerminal` and maintains two off-screen DOM structures:

### ARIA Grid

A `(div role="grid" aria-label="Terminal output" aria-readonly="true")` container holds one child element per terminal row. Each row element carries:

| Attribute | Value |
|-----------|-------|
| `role` | `row` |
| `aria-posinset` | 1-based row index |
| `aria-setsize` | Total row count |

Row text content is populated using `extractRowText(grid, row)`, which reads codepoints directly from the `CellGrid`.

### Live Region

A `(div role="log" aria-live="polite" aria-relevant="additions")` announces new terminal output to screen readers. Announcements are coalesced and throttled to avoid overwhelming assistive technology with rapid PTY output.

When the terminal signals urgent output, the `aria-live` value is temporarily set to `"assertive"`.

### Update Throttle

All accessibility DOM updates are deferred through a `setTimeout`-based throttle (`AccessibilityManager.THROTTLE_MS`). This means the parallel DOM lags slightly behind visible output, which is an acceptable trade-off between responsiveness and CPU overhead.

## Off-Screen Positioning

Both the ARIA grid and live region are positioned off-screen (not `display:none` or `visibility:hidden`) so they remain in the accessibility tree and are discoverable by screen readers, while having no visual impact on the terminal layout.

## Usage

`AccessibilityManager` is created and managed automatically by `WebTerminal`. No application-level configuration is required. The `Terminal` React component exposes the underlying terminal element with `role="terminal"` and `aria-label="Terminal"` on the container.
