## 2024-07-03 - Icon-only Buttons Missing ARIA Labels
**Learning:** Many icon-only `<button>` elements (such as close buttons with `X` icons, or view switchers) across the app lack `aria-label` attributes and state indicators like `aria-expanded` or `aria-pressed`. This makes them inaccessible to screen readers.
**Action:** Always verify that icon-only buttons have descriptive `aria-label`s and that stateful buttons include appropriate ARIA states (e.g., `aria-expanded`, `aria-pressed`) when building or reviewing components.
