## 2024-05-24 - Screen Reader Noise from CSS Mockups and Emojis
**Learning:** CSS-only mockups (like the phone mockup constructed with divs) and purely decorative emojis read out as confusing, irrelevant content to screen reader users if left exposed.
**Action:** Always add `aria-hidden="true"` to wrapper elements of CSS-only illustrations and purely decorative icons/emojis.
