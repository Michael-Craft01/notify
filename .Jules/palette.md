## 2024-05-18 - Keyboard inaccessible buttons in hover-only containers
**Learning:** Containers using `opacity-0 group-hover:opacity-100` hide interactive elements from keyboard-only users who tab through the interface.
**Action:** Always include `focus-within:opacity-100` alongside `group-hover:opacity-100` for containers that hold interactive elements (like Edit/Delete buttons) to ensure they become visible when focused via keyboard.
