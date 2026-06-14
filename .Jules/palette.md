## 2026-06-14 - Assignment Card Accessibility
**Learning:** Interactive containers hidden by hover (e.g. `opacity-0 group-hover:opacity-100`) become inaccessible to keyboard navigation if focus visibility is missing. Icon-only buttons frequently miss required ARIA labels.
**Action:** Always pair hover-based visibility classes with `focus-within:opacity-100` and ensure icon-only buttons have `aria-label` alongside explicit `focus-visible` styling.
