## 2024-07-04 - Adding focus-within to hover containers
**Learning:** Containers with interactive elements that only use hover styles (`group-hover:opacity-100`) make those elements inaccessible to keyboard users tabbing through.
**Action:** Always add `focus-within:opacity-100` alongside hover-based visibility classes to ensure keyboard accessibility.
