## 2024-06-30 - Focus Within Pairing with Group Hover
**Learning:** Container elements that rely on `group-hover:opacity-100` to reveal interactive child elements (like edit/delete buttons) must also include `focus-within:opacity-100` to ensure those elements are visible and usable for keyboard-only users who tab into them.
**Action:** Always verify that interactive elements hidden by hover-based opacity classes also have focus-based visibility classes, and ensure those elements have proper `focus-visible` ring styling.
