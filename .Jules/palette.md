## 2024-05-18 - Keyboard Navigation in Hover-Only Containers
**Learning:** Using `opacity-0 group-hover:opacity-100` to hide interactive elements (like edit/delete buttons) creates a serious accessibility issue because those elements remain invisible when users navigate to them using the keyboard (Tab).
**Action:** Always combine `group-hover:opacity-100` with `focus-within:opacity-100` (or similar focus-based visibility classes) on the container so that actions become visible and usable for keyboard-only users.
