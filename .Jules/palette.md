## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2023-11-20 - Dynamic Text and Redundant Icons Accessibility
**Learning:** Found that dynamic text elements (e.g., status messages) were not automatically announced by screen readers, and purely decorative emoji icons inside buttons with existing ARIA labels were creating redundant audio output.
**Action:** Always add `aria-live="polite"` and `aria-atomic="true"` to dynamic text elements that need to be announced without interrupting the user. Add `aria-hidden="true"` to purely decorative elements or emojis inside interactive elements that already have text or aria-labels to prevent redundant screen reader announcements.
