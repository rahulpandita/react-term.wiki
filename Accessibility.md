react-term implements accessibility support through a parallel DOM tree that mirrors the terminal's visible content. Screen readers can navigate this tree using standard ARIA grid semantics without interacting with the `(canvas)` element, which is not accessible.

## Architecture

```mermaid
flowchart LR
  CG[CellGrid\nSharedArrayBuffer] -->|dirty rows| AM[AccessibilityManager]
  AM -->|extractRowText()| AT[ARIA grid DOM\nrole=grid > role=row > role=gridcell]
  AT -->|read by| SR[Screen Reader]
  AM -->|announcements| LR[aria-live region]
```

## AccessibilityManager

[`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) is instantiated by `WebTerminal` when the terminal is mounted.

**Parallel DOM structure:**

```html
(div role="grid" aria-label="Terminal output" aria-readonly="true"
     style="position:absolute; opacity:0; pointer-events:none; clip:rect(0 0 0 0)")
  (div role="row")
    <span role="gridcell">ls -la</span>
  (/div)
  
(/div)
(div aria-live="polite" aria-atomic="true")(/div)
```

The container is positioned off-screen using CSS clipping (`clip: rect(0 0 0 0)` and `clipPath: inset(50%)`) rather than `display: none` or `visibility: hidden`. This keeps the element accessible to screen readers while invisible to sighted users.

**Update throttling:**

Accessibility tree updates are throttled to **10 Hz** (100 ms interval). When the terminal receives a burst of output, a single `setTimeout` is set and only one DOM update is issued per 100 ms window. This prevents excessive DOM churn while keeping the screen reader experience responsive.

## extractRowText

The exported [`extractRowText`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts) utility reads a single terminal row from a `CellGrid` and returns it as a string, trimming trailing whitespace:

```ts
import { extractRowText } from '`@next_term/web`';

const text = extractRowText(grid, rowIndex);
```

This is also used internally by `SearchAddon` and `WebLinksAddon` to scan row content.

## ARIA Roles

| Role | Element | Purpose |
|------|---------|----------|
| `grid` | Container `(div)` | Terminal output region |
| `row` | Per-row `(div)` | One element per terminal row |
| `gridcell` | Per-row `<span>` | Contains the text content of the row |
| `aria-label` | Container | `"Terminal output"` |
| `aria-readonly` | Container | `"true"` (terminal is display-only from SR perspective) |
| `aria-live` | Separate `(div)` | `"polite"` live region for announcements |

## Screen Reader Behavior

- **VoiceOver / NVDA / JAWS**: can navigate the grid row by row using arrow keys on the ARIA `grid` role
- **Live region**: announcements (e.g., command output completions) are posted to the `aria-live="polite"` region
- **Canvas element**: the `(canvas)` has no ARIA attributes and is ignored by screen readers; all meaningful content is in the parallel DOM

> **Note:** Accessibility updates lag terminal output by up to 100 ms due to throttling. This is intentional — terminal output often arrives in rapid bursts that would otherwise generate hundreds of DOM updates per second.
