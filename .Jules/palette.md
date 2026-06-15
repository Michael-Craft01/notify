## 2024-05-24 - Interactive Elements Visibility for Keyboard Users
**Learning:** Using `opacity-0 group-hover:opacity-100` pattern hides interactive elements (like Edit/Delete buttons on assignment cards) from keyboard-only users who tab into them.
**Action:** Always include `focus-within:opacity-100` alongside hover-based visibility classes on containers to ensure actions become visible when inner buttons receive keyboard focus.
