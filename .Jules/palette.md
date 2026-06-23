## 2024-06-25 - Prevent Sticky Navbar from Occluding Anchor Links
**Learning:** When using a sticky navbar in conjunction with anchor links for in-page navigation, navigating to a section often causes the section header to be partially or completely obscured by the navbar. This leads to poor UX as users lose context of the section they navigated to.
**Action:** Always measure the navbar height (including on mobile where it may wrap and become taller) and apply a corresponding `scroll-padding-top` to the `html` element. Use media queries to adjust the padding for different screen sizes.
