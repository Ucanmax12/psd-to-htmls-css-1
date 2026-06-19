## 2026-06-19 - Keyboard Focus Accessibility
**Learning:** The static template completely lacked keyboard focus styles for interactive elements (links). This makes the site completely unusable for keyboard-only users.
**Action:** Always implement `:focus-visible` using existing CSS variables to ensure keyboard navigability. Using `:focus-visible` specifically ensures we don't disrupt the mouse user experience with unnecessary outlines.
