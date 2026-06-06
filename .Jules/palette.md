
## 2024-06-06 - [Missing View Switcher Accessibility]
**Learning:** State-based multi-option toggle groups (like grid vs. list layout switchers) are fundamentally perceived as a single control by keyboard users but not screen readers unless explicitly marked. While previous accessibility sweeps fixed individual icon-button ARIA labels, they failed to communicate the relationship between these layout options.
**Action:** When creating grouped state-toggles, consistently wrap the container with `role="group"` and a descriptive `aria-label`, and use `aria-pressed={state}` on the child buttons. Treat the entire cluster as a single functional block for accessibility.
