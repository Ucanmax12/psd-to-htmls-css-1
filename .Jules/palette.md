## 2024-05-24 - Sticky Navbar Anchor Scrolling
**Learning:** When navigating via anchor links with a sticky navbar, the target section headers can be obscured by the navbar.
**Action:** Always dynamically measure the sticky navbar height (e.g., using Playwright `offsetHeight`) and set `scroll-padding-top` on the `html` element to ensure content remains visible.
