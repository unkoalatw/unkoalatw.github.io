## 2024-05-24 - Accessibility for Icon-only Dock Items
**Learning:** Using `<div>` tags for icon-only buttons with `onclick` handlers creates accessibility barriers because they lack semantic meaning and focus management, and screen readers may read the raw font data for the icons.
**Action:** Always convert interactive icon-only elements to semantic `<button>` tags, provide descriptive `aria-label` attributes to convey their purpose, and add `aria-hidden="true"` to the internal `<i>` elements.

## 2024-05-25 - Accessibility for Complex Context Menu Items
**Learning:** Converting interactive `<div>` elements into semantic `<button>` tags for accessibility is tricky when the element contains meaningful inner text or sub-elements (like shortcut key spans). Adding a static `aria-label` completely overrides and masks the inner content, causing screen readers to ignore the rich text structure inside.
**Action:** When converting complex interactive text elements (like `.ctx-item` in a context menu) to `<button>`, avoid adding generic static `aria-labels`. Instead, rely on the native textual content of the button to be read naturally, while ensuring any decorative internal icons receive `aria-hidden="true"`.
