## 2024-05-18 - Keyboard accessibility of hover-revealed containers
**Learning:** Containers with interactive elements that are revealed on hover (e.g., via `opacity-0 group-hover:opacity-100`) become inaccessible to keyboard-only users who navigate via tabbing, as the items remain invisible.
**Action:** Always include `focus-within:opacity-100` alongside hover-based visibility classes on the container to ensure actions are revealed when a child element receives keyboard focus.
