## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2024-11-20 - Dynamic State Toggles and ARIA Overrides
**Learning:** Found that static `aria-label` attributes on parent buttons override their dynamically changing inner text (like ON/OFF states), making the changes opaque to screen readers.
**Action:** Remove static `aria-label` attributes from buttons whose text dynamically updates, and apply `aria-hidden="true"` to any purely decorative inner elements (like emoji icons) to prevent redundant readouts. Use `aria-live="polite"` and `aria-atomic="true"` for text elements (like status messages) that dynamically update to ensure screen readers announce changes.
