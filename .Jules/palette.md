## 2024-05-18 - Hover-visible Action Containers and Keyboard Accessibility
**Learning:** Containers that reveal interactive elements on hover (e.g., `opacity-0 group-hover:opacity-100`) become inaccessible to keyboard users unless explicitly managed.
**Action:** Always pair `group-hover:opacity-100` with `focus-within:opacity-100` (or similar focus-based visibility classes) to ensure actions remain visible and usable for keyboard-only users tabbing into them.
