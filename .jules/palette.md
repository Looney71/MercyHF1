## 2025-02-28 - [Accessible Switch Controls]
**Learning:** Adding `role="switch"` to custom toggles is not enough for screen readers. They need context about what is being toggled and its description.
**Action:** Always add `id` to the heading and description texts, and use `aria-labelledby` and `aria-describedby` on the switch element to explicitly associate them.
