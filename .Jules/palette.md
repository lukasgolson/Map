## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2024-07-24 - Screen Reader Optimization for Decorative Icons & Dynamic Status
**Learning:** Discovered that decorative emoji icons within buttons with aria-labels cause redundant screen reader announcements. Dynamically updated status messages require specific ARIA live region attributes to be announced.
**Action:** Always add aria-hidden="true" to purely decorative elements, especially emojis within interactive controls. Apply aria-live="polite" and aria-atomic="true" to elements containing dynamically updated text (like statuses or notifications).
