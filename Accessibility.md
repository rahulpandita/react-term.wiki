react-term maintains a parallel DOM structure alongside the canvas element, providing a text representation of terminal content for screen readers and assistive technology.

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) is responsible for keeping the accessibility tree in sync with terminal output.

### Architecture

```mermaid
flowchart LR
  A[Terminal Canvas] --> B[AccessibilityManager]
  B --> C[Parallel DOM]
  C --> D[Screen Reader]
  B --> E["extractRowText(row)
reads from CellGrid"]
```

The parallel DOM is a set of hidden `(div)` elements positioned over the canvas. Each row of the terminal has a corresponding DOM node. When rows are marked dirty after rendering, `AccessibilityManager` reads the new text content from the `CellGrid` using `extractRowText` and updates the corresponding DOM nodes.

### ARIA Attributes

| Element | Role / Attribute | Purpose |
|---------|-----------------|--------|
| Terminal container | `role="terminal"` | Identifies the region to assistive technology |
| Row nodes | `aria-label` | Contains the text content of the row |
| Live region | `aria-live="polite"` | Announces new output without interrupting the user |

### Throttled Updates

Accessibility DOM updates are throttled to avoid overwhelming screen readers during high-throughput output. Only rows that have been marked dirty since the last update are processed.

## Screen Reader Support

- New terminal output is announced via an ARIA live region at a controlled rate
- Existing terminal content is navigable via standard assistive technology browsing
- The canvas itself is hidden from the accessibility tree (`aria-hidden="true"`) to prevent duplicate announcements
