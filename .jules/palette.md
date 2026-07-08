## 2024-06-11 - Add ARIA labels to chat pane icon-only buttons
**Learning:** Found that the "attach file", "stop generating", and "send" icon-only buttons in `ChatPane.svelte` were missing ARIA labels. The "send" button was also missing a `title` attribute for tooltips. For screen readers, providing icon-only buttons without accessible labels obscures their purpose.
**Action:** Always provide `aria-label` (and often a visual `title` tooltip) on icon-only interactive elements using proper i18n translation keys.
