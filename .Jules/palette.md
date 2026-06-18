## 2024-06-18 - Accessible View Switcher
**Learning:** Multi-state toggle groups (like view switchers) often lack the proper ARIA semantics (`role="group"`, `aria-pressed`) to convey state to screen readers.
**Action:** When creating toggle groups, ensure the container has `role="group"` and `aria-label`, and individual buttons use `aria-pressed` to indicate active state, alongside standard `focus-visible` styling.
