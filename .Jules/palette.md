## 2024-06-12 - Accessibility states for hidden interactive containers
**Learning:** Containers using `opacity-0 group-hover:opacity-100` to hide child interactive elements (like Edit/Delete buttons) make those elements invisible to keyboard-only users who navigate via `Tab`.
**Action:** Always include `focus-within:opacity-100` alongside hover-based visibility classes on containers with interactive elements to ensure they appear when focused via keyboard.
