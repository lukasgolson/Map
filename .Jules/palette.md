## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2026-08-06 - Dynamic Toggle Buttons Accessibility
**Learning:** Found that static `aria-label` attributes on `<button>` elements override and hide their dynamically changing inner text (e.g., state toggles) from screen readers. This masks the dynamic state changes.
**Action:** When designing accessible buttons with dynamically changing internal text (e.g., state toggles), avoid using static `aria-label` attributes on the parent `<button>`. Rely on the dynamically updating inner text element. Add `aria-hidden="true"` to purely decorative elements inside the button (like emojis) to prevent redundant audio output.
