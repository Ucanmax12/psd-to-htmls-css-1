## 2024-05-24 - Sticky Navbar Scroll Position Fix
**Learning:** When implementing a sticky navbar, standard anchor links will cause the target section to be partially obscured by the navbar. Using `scroll-padding-top` on the HTML element solves this elegantly without needing JavaScript or padding hacks on every section.
**Action:** Always check how anchor links behave with sticky navigation, and ensure `scroll-padding-top` accounts for varying navbar heights across different breakpoints.
