## 2024-05-18 - Missing Focus Visible Styles
**Learning:** Static HTML/CSS sites often omit `:focus-visible` styles on interactive elements like links `a` if a CSS reset normalizes or removes outlines, which harms keyboard navigation accessibility.
**Action:** Always proactively search for and verify focus outlines (`a:focus-visible`, `button:focus-visible`) exist and have sufficient contrast against their backgrounds when reviewing static projects.
