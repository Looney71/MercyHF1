## $(date +%Y-%m-%d) - Adding ARIA Labels to Icon-Only Buttons
**Learning:** In the WebUI, there are icon-only buttons (e.g., stop generating, send message, search actions) which lack descriptive labels. Using `aria-label` and `title` via `$t('translation_key')` is essential for making these buttons accessible and discoverable.
**Action:** Always check icon-only buttons for missing ARIA labels or tooltips when performing UX/accessibility reviews in the frontend components, and leverage existing i18n infrastructure.
