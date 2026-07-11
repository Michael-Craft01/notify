## 2024-03-24 - [Keyboard Navigation in Hover-based UI Containers]
**Learning:** Adding interactive children into containers with `group-hover:opacity-100` makes those action buttons invisible and completely inaccessible to keyboard-only users who tab into them.
**Action:** Always include `focus-within:opacity-100` alongside `group-hover:opacity-100` on containers to ensure actions remain visible and usable when focused via keyboard.
