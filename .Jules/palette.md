## 2026-07-15 - Accessible Hover Actions Container
**Learning:** Hidden action containers (using `opacity-0 group-hover:opacity-100`) become inaccessible to keyboard users because tabbing into them doesn't trigger the hover state, leaving the focused elements invisible.
**Action:** Always add `focus-within:opacity-100` alongside hover-based visibility classes (like `group-hover:opacity-100`) for containers with interactive elements. This ensures actions become visible and usable when keyboard-only users tab into them.
