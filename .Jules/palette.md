## 2024-10-24 - Sticky Navbar Anchor Accessibility
**Learning:** When using sticky navbars, anchor links (#home, #features, etc) jump too far up and get hidden behind the navbar, worsening accessibility and user experience.
**Action:** Always add `scroll-padding-top` to the `html` element matching the navbar height, and ensure the value updates for mobile breakpoints where the navbar might be taller.
