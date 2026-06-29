## 2026-06-29 - Combining focus-within with group-hover for Accessible Hidden Actions
**Learning:** Hidden containers containing interactive elements (like edit/delete actions only visible on hover) are inaccessible to keyboard users if they remain invisible when tabbed into.
**Action:** Always include `focus-within:opacity-100` alongside hover visibility classes (like `group-hover:opacity-100`) to ensure hidden actions become visible and usable for keyboard navigation.
