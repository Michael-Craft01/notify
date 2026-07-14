## 2024-07-14 - Keyboard Accessibility for Hidden Actions & Icon Toggles
**Learning:** `group-hover:opacity-100` alone makes actions invisible to keyboard users tabbing through elements. Interactive icon-only toggles need both `aria-label` and `aria-expanded` to communicate their current state accurately to screen readers.
**Action:** Always pair `group-hover:opacity-100` with `focus-within:opacity-100` for action containers. Ensure all details toggles and icon-only buttons include descriptive `aria-label`s and standard focus rings (`focus-visible:ring-2`).
