react-term provides screen reader support via a parallel DOM approach implemented in [`AccessibilityManager`](https://github.com/rahulpandita/react-term/blob/main/packages/web/src/accessibility.ts).

## Approach

The terminal renders to a `(canvas)` element, which is inherently inaccessible to screen readers. `AccessibilityManager` solves this by maintaining a hidden DOM tree that mirrors the terminal's visible content:

```mermaid
flowchart LR
  CG["CellGrid"] -->|"10 Hz update"| AM["AccessibilityManager"]
  AM --> TC["treeContainer\ndiv[role=grid]"]
  TC --> R0["div[role=row] row 0"]
  TC --> R1["div[role=row] row 1"]
  TC --> RN["... row N"]
  AM --> LR["liveRegion\naria-live=polite"]
  LR -->|screen reader| SR["Screen Reader"]
```

## ARIA Structure

The accessibility tree container has the following attributes:

```html
(div
  role="grid"
  aria-label="Terminal output"
  aria-readonly="true"
  style="position: absolute; clip-path: inset(50%); pointer-events: none; ..."
)
  (div role="row")line content here...(/div)
  (div role="row")another line...(/div)
  ...
(/div)
```

Each row element corresponds to one row of the terminal's visible area. Row text is extracted from `CellGrid` using `extractRowText()`, which:
- Iterates each column's codepoint
- Converts non-printable codepoints (≤ 0x20) to spaces
- Trims trailing whitespace for cleaner screen reader output

## Visibility Strategy

The tree container is styled with:

```css
position: absolute;
width: 1px;
height: 1px;
overflow: hidden;
opacity: 0;
pointer-events: none;
clip: rect(0 0 0 0);
clip-path: inset(50%);
white-space: nowrap;
```

This pattern makes the element **invisible to sighted users** while keeping it **accessible to screen readers** — unlike `display: none` or `visibility: hidden`, which cause most screen readers to skip the element entirely.

## Update Throttling

Terminal output can arrive at hundreds of lines per second. To avoid overwhelming the CPU with constant DOM updates, `AccessibilityManager` throttles updates to **10 Hz** (100 ms minimum interval between repaints).

When a repaint is requested during the throttle interval, it is scheduled for the next available slot. This ensures updates are never dropped — only delayed slightly.

## Live Region

A `aria-live="polite"` region is included for announcing discrete events (such as title changes or bell characters) without requiring the screen reader to navigate to a specific element.

## Enabling and Disabling

`AccessibilityManager` is instantiated automatically by `WebTerminal`. It attaches to the same container element as the `(canvas)`. Calling `terminal.dispose()` also disposes the `AccessibilityManager` and removes all DOM nodes it created.
