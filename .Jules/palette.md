## 2024-06-08 - Added Focus Visible Pattern
**Learning:** Found that this particular app lacked any default focus indicators for keyboard navigation across its interactive elements (links, buttons). Given its dark/light section structure, a robust standard focus outline is needed.
**Action:** Established a new baseline accessibility pattern in `style.css` using `a:focus-visible, button:focus-visible, input:focus-visible` with a 3px solid outline using the existing primary color token (`--primary-color`) and an `outline-offset` of 3px for high visibility on varying backgrounds.
