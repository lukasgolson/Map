## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2026-07-25 - Screen Reader Accessibility for Dynamic Status and Decorative Icons
**Learning:** Found that dynamically updating status text (like telemetry status) is missed by screen readers unless specifically marked. Furthermore, decorative emoji icons inside buttons that already have textual labels or aria-labels can cause redundant and confusing screen reader output if not hidden.
**Action:** Always add `aria-live="polite"` and `aria-atomic="true"` to containers whose text changes dynamically and needs to be announced. Always add `aria-hidden="true"` to purely decorative icons (like emojis) inside interactive elements.
