## 2024-05-19 - Missing Keyboard Access on Hover Containers
**Learning:** Containers that reveal interactive elements (like edit/delete buttons) only on hover using `group-hover:opacity-100` completely hide these actions from keyboard-only users, breaking accessibility.
**Action:** Always add `focus-within:opacity-100` alongside `group-hover:opacity-100` (or similar visibility classes) to ensure actions become visible when a user tabs into the container.
