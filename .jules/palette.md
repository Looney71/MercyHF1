## 2025-02-28 - [Chat Search Accessibility]
**Learning:** Icon-only buttons in dynamically injected features (like the chat search bar) are often overlooked for accessibility, leaving screen reader users without context for "Previous/Next/Close" actions.
**Action:** Always ensure that icon-only interactive elements contain an `aria-label` and `title` attribute, utilizing the i18n store for localized labels.
