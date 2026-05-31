## 2024-06-25 - Focus-within for hover containers
**Learning:** Adding `focus-within:opacity-100` alongside `group-hover:opacity-100` is critical for keyboard accessibility. Otherwise, icon-only buttons nested in these context containers will receive focus but remain visually invisible, breaking keyboard navigation.
**Action:** Always pair hover-based visibility classes with focus-within equivalents for interactive container elements.
