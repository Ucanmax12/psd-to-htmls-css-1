## 2026-06-29 - Sticky Navbar Anchor Links
**Learning:** When using a sticky navbar, anchor links cause the section headers to be obscured by the navbar. This is a common pattern that requires accounting for responsive navbar heights (e.g., 70px on desktop, 138px on mobile in this app).
**Action:** Always set `scroll-padding-top` on the `html` element matching the sticky navbar's height at different breakpoints to ensure smooth and accessible anchor navigation.
