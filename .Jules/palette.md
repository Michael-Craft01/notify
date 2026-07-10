## 2026-07-10 - [Focus-within on hover menus]
**Learning:** When hiding action icons in a list item behind a hover state (e.g., using `group-hover:opacity-100`), they become inaccessible to keyboard-only users who navigate via tab, as they cannot trigger the hover state.
**Action:** Always add `focus-within:opacity-100` alongside `group-hover:opacity-100` on the container so that when a user tabs into the hidden buttons, the container becomes visible.
