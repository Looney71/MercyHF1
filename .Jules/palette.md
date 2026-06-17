## 2024-06-17 - [Chat Search Bar ARIA Labels]
**Learning:** Added missing `aria-label` attributes to icon-only buttons ("Previous match", "Next match", "Close search") in ChatSearchBar.svelte to improve screen reader accessibility. Also learned that adding `tabindex="0"` to transparent backdrops/overlays creates invisible, confusing tab stops, and adding it to container elements wrapping focusable elements forces double-tabbing.
**Action:** Always ensure icon-only interactable elements have descriptive `aria-label` or `title` attributes. Avoid modifying tab flow indiscriminately.
