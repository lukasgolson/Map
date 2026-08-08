## 2023-10-27 - Custom Progress Bars Accessibility
**Learning:** Found that custom visual progress and battery bars built with `<div>` elements were completely opaque to screen readers. We must explicitly set `role="progressbar"`, `aria-label`, `aria-valuemin`, `aria-valuemax` in the HTML, and dynamically update `aria-valuenow` via JavaScript (`app.js`) to maintain screen reader accessibility. Also, using `:focus-visible` ensures clear keyboard accessibility indicators without displaying persistent outlines for mouse users.
**Action:** Always add ARIA properties and `aria-valuenow` logic to custom data visualization/progress bars. Use `:focus-visible` with a theme-appropriate color (`var(--neon-cyan)`) for interactive elements.

## 2024-05-15 - Dynamic Button ARIA Labels
**Learning:** Adding static `aria-label` to buttons with dynamic text content (like "FOLLOW: ON" changing to "FOLLOW: OFF") overrides the changing text, meaning screen reader users never hear the state change.
**Action:** Let the dynamic inner text serve as the label, and use `aria-hidden="true"` on decorative internal elements like emojis so they don't add noise to the reading. Use `aria-live="polite"` and `aria-atomic="true"` for dynamic status text elements.
