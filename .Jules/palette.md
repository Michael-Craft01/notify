## 2024-05-24 - Group-hover Accessibility Fixes
**Learning:** Actions revealed by `group-hover:opacity-100` remain invisible to keyboard users when they tab into the actions unless accompanied by `focus-within:opacity-100` on the container.
**Action:** When implementing `group-hover:opacity-100` to reveal hidden action bars (like edit/delete buttons), always pair it with `focus-within:opacity-100` on the container. Ensure the buttons inside have visible focus rings (`focus-visible:ring-2 focus-visible:outline-none`) and appropriate `aria-label`s since they are often icon-only.
