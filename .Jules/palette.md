## 2026-06-02 - Focus-Within for Keyboard Visibility
**Learning:** Hover-only visibility utilities (like `group-hover:opacity-100`) can completely hide interactive elements from keyboard-only users who tab into them. These interactive elements won't visually appear when focused.
**Action:** Always pair hover visibility utilities with `focus-within:opacity-100` on the container so that keyboard navigation naturally reveals the hidden actions.
