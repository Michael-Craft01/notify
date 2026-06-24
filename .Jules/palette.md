## 2024-05-18 - Action Container Keyboard Accessibility
**Learning:** For containers with action buttons that become visible on hover (`group-hover:opacity-100`), adding `focus-within:opacity-100` is crucial. This ensures that when a keyboard user tabs into the container, the previously invisible action buttons become visible, making them usable without a mouse.
**Action:** Always pair `focus-within:opacity-100` (or similar visibility classes) with hover-based visibility classes on containers with interactive elements.
