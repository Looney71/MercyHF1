## 2024-05-18 - Missing labels on icon-only buttons in Search Component
**Learning:** Found a recurring pattern where icon-only action buttons (like previous/next match in chat search) lacked `aria-label` and `title` attributes, which hinders screen reader users and those seeking tooltips.
**Action:** When creating or modifying components with icon-only buttons, systematically ensure they include both `aria-label` (for accessibility) and `title` (for tooltip hints), referencing existing translation keys or creating new ones in `i18n.ts` if needed.
