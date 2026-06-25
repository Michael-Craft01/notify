## 2026-06-25 - Hover-revealed Keyboard Accessibility
**Learning:** Containers using `group-hover:opacity-100` to reveal actions on mouse hover hide those actions from keyboard-only users who tab through the interface.
**Action:** Always combine `group-hover:opacity-100` with `focus-within:opacity-100` (or similar visibility classes) to ensure the interactive elements become visible when they receive focus.
