## 2026-06-09 - Interactive Container Focus Visibility
**Learning:** When hiding interactive element actions inside a container using `group-hover:opacity-100`, they remain invisible to keyboard-only users who tab into them unless `focus-within` is also provided.
**Action:** Always include `focus-within:opacity-100` alongside `group-hover:opacity-100` on container elements that hold interactive nested children to maintain keyboard accessibility.
