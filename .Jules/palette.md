## 2025-02-14 - Keyboard Visibility on Hover Containers
**Learning:** Containers with action buttons that only appear on hover (`group-hover:opacity-100`) become invisible traps for keyboard-only users navigating via Tab.
**Action:** Always pair hover-based visibility classes with focus-based visibility classes (e.g., `focus-within:opacity-100`) so hidden action elements become fully visible and usable when keyboard focus enters them.
