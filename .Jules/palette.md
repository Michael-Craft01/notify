## 2026-07-04 - Focus Visibility on Hover Containers
**Learning:** When using `group-hover:opacity-100` to reveal interactive elements on hover, keyboard-only users cannot see the elements when tabbing into them since hover isn't active.
**Action:** Always add `focus-within:opacity-100` alongside `group-hover:opacity-100` on the container wrapping the interactive elements.
