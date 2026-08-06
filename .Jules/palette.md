## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2026-08-06 - Dynamic Buttons and Live Text Accessibility
**Learning:** Static `aria-label` attributes on `<button>` elements override their inner text, masking dynamically changing content from screen readers. Decorative inner emojis also read redundantly if not hidden. Furthermore, dynamically updated text elements (e.g., status messages) require `aria-live="polite"` and `aria-atomic="true"` for screen readers.
**Action:** Remove static `aria-label`s from buttons containing dynamic text and add `aria-hidden="true"` to decorative inner emojis. Add `aria-live="polite"` and `aria-atomic="true"` to dynamic status messages.
