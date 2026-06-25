## 2024-06-03 - Sticky Navbar Anchor Links Offset
**Learning:** In projects with a sticky navbar (like this one where the `.navbar` is `position: sticky`), using simple anchor links (e.g., `<a href="#features">`) causes the section header to be obscured behind the navbar. The height of the navbar varies based on responsive breakpoints (e.g., ~71px on desktop, ~138px on mobile where links stack).
**Action:** Always measure the navbar height across responsive breakpoints and set `scroll-padding-top` on the `html` element accordingly to ensure smooth anchor scrolling without obscuring content.
