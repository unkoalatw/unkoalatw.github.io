## 2024-05-24 - Accessibility for Icon-only Dock Items
**Learning:** Using `<div>` tags for icon-only buttons with `onclick` handlers creates accessibility barriers because they lack semantic meaning and focus management, and screen readers may read the raw font data for the icons.
**Action:** Always convert interactive icon-only elements to semantic `<button>` tags, provide descriptive `aria-label` attributes to convey their purpose, and add `aria-hidden="true"` to the internal `<i>` elements.

## 2024-05-24 - Semantic Wrapping of Complex Components
**Learning:** Converting interactive `<div>` elements to `<button>` causes severe accessibility and HTML validation issues if the component contains block-level elements (`<div>`, `<h3>`) or other interactive elements (`<a>`), resulting in "Nested Interactive Controls" violations that break screen readers.
**Action:** For complex interactive components (like project cards) containing block elements, retain the `<div>` structure but enforce accessibility by manually adding `role="button"`, `tabindex="0"`, `focus` ring utility classes, and an `onkeydown` event listener that safely catches `Enter` and `Space` keys (and explicitly prevents default spacebar scrolling).
