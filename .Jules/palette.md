## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2024-05-14 - Dynamic Button ARIA Accessibility
**Learning:** Found that static `aria-label` attributes on buttons that have dynamically changing text inside them (like "ON"/"OFF" state toggles) will override the inner text. This masks the dynamic state changes from screen readers, rendering the buttons unhelpful.
**Action:** Remove static `aria-label` attributes from buttons with changing internal text. If the button contains decorative elements like emojis, add `aria-hidden="true"` to them to prevent redundant readout.
