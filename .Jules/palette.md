## 2024-05-18 - Sticky Navbars Obscuring Anchor Targets
**Learning:** When navigating via anchor links (e.g. `#about`), sticky navbars often obscure the top content of the target section. The height of the sticky navbar needs to be subtracted from the scroll position to prevent this UX issue.
**Action:** Used the `scroll-padding-top` CSS property on the `html` element to offset scroll destinations by the exact height of the sticky navbar. Accounted for responsive differences (desktop 70px vs mobile 138px navbar height) by updating `scroll-padding-top` inside the appropriate media queries.
