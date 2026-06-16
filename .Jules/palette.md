## 2024-06-25 - Essential Accessibility Improvements for NexFlow

**Learning:** Static HTML landing pages often lack basic keyboard accessibility (like `:focus-visible` states) and inappropriately expose decorative emojis to screen readers, degrading the experience for users relying on keyboard navigation or assistive technologies.

**Action:** Always verify if global `*:focus-visible` styles exist in base CSS files and add them if missing. Ensure any emoji used purely as an icon or decoration has `aria-hidden="true"` applied to prevent confusing screen reader announcements.
