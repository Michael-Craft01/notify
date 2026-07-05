## 2024-06-03 - Accessible Hover-Revealed Actions
**Learning:** Actions revealed only via hover (`group-hover:opacity-100`) become invisible and inaccessible to keyboard users because they cannot be seen when tabbing into them.
**Action:** Always include `focus-within:opacity-100` on the container element when using `group-hover:opacity-100` for interactive children to ensure actions are visible during keyboard navigation.
