## 2024-07-03 - Smooth Scrolling with Sticky Navbars
**Learning:** When using sticky navbars and anchor links, the navbar can obscure the section header when navigating to it.
**Action:** Always use `scroll-padding-top` on the `html` element set to the height of the sticky navbar (and adjust it for mobile breakpoints) to ensure the target section is fully visible below the navbar.
