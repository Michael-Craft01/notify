## 2026-06-17 - Toggle Group Accessibility
**Learning:** Multi-state toggle widgets like View Switchers and Filter Pills require `role="group"`, an `aria-label`, and `aria-pressed` states for their buttons to be fully accessible to screen readers, allowing users to understand the current selection state.
**Action:** Always wrap multi-state UI toggles in a container with `role="group"` and a descriptive `aria-label`, and bind `aria-pressed` to the active state of each toggle button.
