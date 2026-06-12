## 2024-05-18 - Missing Grouping and Toggle State ARIA attributes on Pills and Switchers
**Learning:** Found that custom stateful UI elements like filter pills and view switchers frequently lack `role="group"`, `aria-label`, and `aria-pressed` states. These are critical for screen readers to understand the grouping and current selection state of these options.
**Action:** Always wrap multi-state toggles or filter pills in a container with `role="group"` and `aria-label`. Apply `aria-pressed={isActive}` and consistent `focus-visible` states to each individual button.
