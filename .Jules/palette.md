## 2024-05-27 - Action button visibility on hover
**Learning:** Action buttons that are hidden by default and revealed on hover (`opacity-0 group-hover:opacity-100`) are invisible to keyboard-only users when tabbed into, despite receiving focus.
**Action:** Always pair `group-hover:opacity-100` with `focus-within:opacity-100` on the container so the actions become visible when any child element receives keyboard focus.
