## YYYY-MM-DD - Missing `aria-label`s on icon-only buttons
**Learning:** Found some icon-only buttons missing `aria-label`s. In addition, discovered hover-only buttons which means they might be inaccessible via keyboard focus. Focus-within can be added to the container to show these elements.
**Action:** Adding `aria-label`s to icon-only buttons, and adding `focus-within:opacity-100` alongside `group-hover:opacity-100`.
