## 2024-06-26 - Sticky Navbar Obscuring Anchor Links
**Learning:** When using a sticky or fixed navbar, anchor links can cause the target section to be scrolled partially out of view, obscuring important headers or content. This hurts usability because users jump to a section and immediately have to scroll up to read the title.
**Action:** Use CSS `scroll-padding-top` on the `html` element set to a value slightly larger than the navbar's height. This value must be responsive (e.g., inside media queries) if the navbar height changes between desktop and mobile breakpoints.
