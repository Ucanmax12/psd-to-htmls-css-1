## 2026-06-09 - Screen Reader Support for Decorative Emojis
**Learning:** Decorative emojis used as icons (like in feature cards) are read aloud by screen readers by default, which can be confusing or redundant when accompanied by descriptive text.
**Action:** Always add `aria-hidden="true"` to emoji characters or elements containing them when they serve a purely decorative purpose.
