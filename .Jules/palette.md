## 2023-10-27 - Keyboard Navigation & Screen Reader Noise
**Learning:** The static landing page lacked `:focus-visible` styles, making keyboard navigation difficult. Additionally, decorative emojis in the features section were not hidden from screen readers, adding unnecessary noise.
**Action:** Added `aria-hidden="true"` to `.icon` wrappers containing decorative emojis and implemented `:focus-visible` outlines using the `--primary-color` in `style.css` to ensure keyboard accessibility.
