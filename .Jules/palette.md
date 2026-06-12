## 2024-05-14 - Keyboard Access & ARIA State in Multi-State Toggles
**Learning:** Container components that behave as a toggle group (e.g. view mode list/grid, type filtering) often lack standard grouping roles and semantic state. Buttons visually indicated as active don't announce their state to screen readers.
**Action:** Always wrap radio-like custom toggle buttons in a container with `role="group"` and `aria-label`, and use `aria-pressed={state === id}` alongside focus-visible utility rings to make the interactive state semantically clear and keyboard accessible.
