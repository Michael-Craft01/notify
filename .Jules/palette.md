## 2024-07-16 - Keyboard Accessibility for Hover Actions
**Learning:** Hover-revealed action groups (using `group-hover:opacity-100`) become invisible and inaccessible to keyboard users unless explicitly handled.
**Action:** Always pair hover visibility classes with `focus-within:opacity-100` on the container, and ensure individual icon-only buttons receive `focus-visible` styling and `aria-label`s.
