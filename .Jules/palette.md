## 2026-05-25 - Accessible Hidden Actions
**Learning:** Container components that hide secondary actions (like edit/delete) behind a `group-hover:opacity-100` class become inaccessible to keyboard users unless `focus-within:opacity-100` is also applied to ensure they become visible when a child element receives focus.
**Action:** Always pair `group-hover:opacity-100` (or similar hover-based visibility classes) with `focus-within:opacity-100` on containers holding interactive elements.
