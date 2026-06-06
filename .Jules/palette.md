## 2026-06-06 - Focus Visible Styles & ARIA Hidden
**Learning:** Decorative emojis in HTML are announced by screen readers if not hidden. Additionally, single-page sites often lack explicit focus indicators, which are critical for keyboard navigation.
**Action:** Add `aria-hidden="true"` to decorative elements, and ensure global `:focus-visible` styles are defined in CSS for interactive elements, considering both light and dark background contrasts.
