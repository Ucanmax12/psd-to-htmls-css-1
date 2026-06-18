## 2024-05-18 - Keyboard Focus and CSS Mockups
**Learning:** In plain HTML/CSS projects, browser default focus styles can be inconsistent or invisible. Also, explicitly using `aria-hidden="true"` is critical for pure CSS decorative elements (like mockups) so screen readers skip them.
**Action:** Always include a global `*:focus-visible` rule in projects to secure keyboard accessibility. Hide decorative non-content visual elements from screen readers.
