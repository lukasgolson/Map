## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2024-05-15 - Dynamic Button ARIA Labels
**Learning:** Static `aria-label` attributes on buttons mask dynamically changing inner text from screen readers. Purely decorative elements like emojis should be hidden with `aria-hidden="true"`, and dynamic state text should be announced using `aria-live="polite"` and `aria-atomic="true"`.
**Action:** Remove static `aria-label`s from buttons whose inner text changes. Add `aria-hidden="true"` to decorative icons and `aria-live="polite" aria-atomic="true"` to dynamic text spans.
