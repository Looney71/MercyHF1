## 2026-06-16 - Add aria-labels to header buttons
**Learning:** Icon-only buttons without `aria-label` attributes are inaccessible to screen readers, preventing users with visual impairments from understanding their purpose. In Svelte components like `+page.svelte`, adding `aria-label` alongside `title` is a simple yet crucial step for a11y compliance.
**Action:** Always verify icon-only buttons include descriptive `aria-label` attributes, and use dynamic labels (e.g., `aria-label={sidebarOpen ? $t('hide_sidebar') : $t('show_sidebar')}`) when the button's function changes based on state.
