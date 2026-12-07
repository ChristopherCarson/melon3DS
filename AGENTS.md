# Qt Designer layouts

- When adding or moving items in a `.ui` grid layout, check every existing item in
  that layout, including row and column spans, and shift later items as needed.
  XML item order does not determine the displayed row; overlapping coordinates
  make controls render on top of each other.
- Validate the changed layout for overlapping grid cells and, when feasible,
  inspect the dialog at runtime.
