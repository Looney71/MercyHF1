
## 2024-05-18 - [Accessibility] Screen reader feedback for dynamic match counters
**Learning:** Screen reader users rely on `aria-live` attributes to receive feedback on dynamically updating counters, such as a search match counter (e.g. "1 of 5 matches"), while typing in an input field. Furthermore, icon-only buttons like "Previous", "Next", and "Close" often lack accessible names.
**Action:** When creating inline search widgets or any dynamic counters, always apply `aria-live="polite"` to the container holding the result text. Additionally, ensure every icon-only button is provided with `aria-label` and `title` attributes pointing to i18n translation keys.
