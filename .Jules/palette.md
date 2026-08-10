## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2025-01-01 - Dynamic Text Accessibility
**Learning:** Found that static `aria-label` attributes on `<button>` elements override and mask dynamically changing internal text content (like "ON/OFF" states). Also, purely visual UI status texts do not get announced when updated unless `aria-live` is explicitly set.
**Action:** Remove static `aria-label` attributes from buttons whose inner text changes dynamically to indicate state. Always add `aria-live="polite"` and `aria-atomic="true"` to dynamic text elements (like status messages) for screen readers, and `aria-hidden="true"` to decorative elements like emojis next to text.
