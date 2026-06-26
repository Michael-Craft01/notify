## 2024-10-24 - Keyboard Access for Hover Actions
**Learning:** Container elements that reveal inner actions (like edit/delete buttons) only on hover (`group-hover:opacity-100`) become inaccessible to keyboard-only users navigating via Tab.
**Action:** Always add `focus-within:opacity-100` alongside hover-based visibility classes. Additionally, ensure all icon-only buttons have explicit `aria-label`s and proper focus ring states for accessibility.
