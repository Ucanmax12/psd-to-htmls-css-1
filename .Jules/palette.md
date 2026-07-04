## 2024-05-24 - Sticky Navbar Scroll Padding
**Learning:** When using a sticky navbar with anchor links, the section headers can become obscured by the navbar when jumping to them.
**Action:** Always set `scroll-padding-top` on the `html` element, ensuring you account for varying navbar heights across responsive breakpoints (e.g., mobile vs desktop).