## 2024-05-15 - [AssignmentContainer view switcher a11y]
**Learning:** Found custom UI toggle groups that visually act as tabs/toggles but lack semantic structural relationships or states. The pattern of missing `aria-label`, `aria-pressed`, and explicit `focus-visible` states is common on grouped view switcher buttons in the app.
**Action:** Always verify that multi-state UI toggles are structurally wrapped with `role="group"` and `aria-label`, have descriptive `aria-label`s and `aria-pressed` on the buttons themselves, and utilize `focus-visible` for keyboard access.
