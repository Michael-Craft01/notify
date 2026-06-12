## 2024-05-16 - ARIA States on Toggle Groups
**Learning:** Multi-state toggles (like view switchers and filters) must explicitly communicate their current state using `aria-pressed` and be grouped together with `role="group"` and `aria-label` to provide context for screen readers.
**Action:** Whenever adding stateful filter buttons or view toggles, always wrap them in a `role="group"` container and use `aria-pressed` on the active button, instead of relying purely on visual styling.
