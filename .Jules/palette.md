## 2024-03-25 - Responsive Scroll Padding for Sticky Navbars
**Learning:** When implementing sticky navbars, native anchor links (`<a href="#section">`) cause the target element to scroll to the very top of the viewport, placing it underneath the navbar and hiding section headers.
**Action:** Always apply `scroll-padding-top` to the `html` element to match the height of the sticky navbar. Critically, this padding must be responsive (using media queries) to match the navbar's changing height on mobile breakpoints.
