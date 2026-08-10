## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2026-08-10 - Dynamic Text Accessibility
**Learning:** Found that applying static `aria-label` to buttons with dynamic text (like toggle state labels) masks the dynamically changing text from screen readers. In addition, decorative icons need to be hidden to prevent redundant announcements. Also, plain text updates like status messages require `aria-live="polite"` and `aria-atomic="true"` to be read.
**Action:** Remove static `aria-label` from toggle buttons where the inner text updates dynamically. Apply `aria-hidden="true"` to decorative icons. Ensure dynamic text fields (like status messages) have `aria-live="polite"` and `aria-atomic="true"`.
