## 2023-10-27 - [ARIA Labeling on Toggle Switches]
**Learning:** Found several `role="switch"` inputs that had headings and descriptions nearby, but screen readers wouldn't link them since they lacked `aria-labelledby` or `aria-describedby` targeting those IDs.
**Action:** Always link contextual text to `role="switch"` using ARIA properties by assigning `id`s to the explanatory `<h>` and `<p>` elements.
