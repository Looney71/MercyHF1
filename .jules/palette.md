## 2024-07-04 - Add ARIA Labels to ChatSearchBar buttons
**Learning:** The ChatSearchBar component has prev/next/close icon-only buttons that are missing ARIA labels and title tooltips, making them inaccessible to screen readers and confusing to users without hover text.
**Action:** Always provide `aria-label` and `title` attributes for icon-only buttons, mapped to i18n translation keys.
