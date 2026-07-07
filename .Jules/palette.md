## 2024-07-07 - Anchor Link Scroll UX
**Learning:** In single-page websites with sticky navbars, clicking an anchor link often obscures the section header because the browser scrolls the element to the very top of the viewport. Since the mobile navbar stacks elements and becomes significantly taller than the desktop navbar, the overlap issue is worse on mobile.
**Action:** Always measure responsive navbar heights and set `scroll-padding-top` on the `html` element (using media queries for different heights) to ensure smooth anchor scrolling that respects the sticky header boundaries.
