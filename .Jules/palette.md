## 2024-05-29 - Improve multi-state toggles accessibility
**Learning:** Multi-state toggles and filter pills often lack `role="group"` containers and `aria-pressed` states for screen readers. Icon-only buttons (like search clear 'X') frequently lack `aria-label`s and focus states for keyboard navigation.
**Action:** Always wrap related toggle buttons in a `role="group"` container with an `aria-label`. Ensure individual buttons use `aria-pressed` to denote active state, and always apply `focus-visible` utility classes for clear keyboard navigation indicators.
