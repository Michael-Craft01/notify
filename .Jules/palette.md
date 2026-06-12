## 2024-06-12 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Icon-only buttons (like the `ChevronRight` button in `NextUpWidget` and standard close buttons like `X` in multiple modals) frequently lack `aria-label` attributes, which makes them inaccessible to screen readers. Relying on `title` attributes alone is not sufficient for keyboard and screen reader accessibility.
**Action:** When adding icon-only buttons, always ensure an explicit `aria-label` is provided describing the action the user is about to take. Also add a standard `title` for sighted users if a tooltip isn't used.
