## 2024-06-19 - Hover-revealed Icon Buttons Keyboard Accessibility
**Learning:** Icon-only action buttons (like Edit/Delete in AssignmentCard) that are hidden by `opacity-0 group-hover:opacity-100` are unreachable for keyboard users if they tab to them because they remain invisible. They also lacked ARIA labels, making them doubly inaccessible.
**Action:** Always add `focus-within:opacity-100` alongside hover-based visibility classes on containers with interactive elements. Ensure all icon-only buttons have an `aria-label` and distinct `focus-visible:ring-2` styling.
