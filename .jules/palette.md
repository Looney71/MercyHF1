## 2025-02-18 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Icon-only buttons often lack accessible names. When adding ARIA labels to buttons using the translation system `$t()`, the corresponding strings must also be added to `i18n.ts`. Also, take care not to commit agent-generated artifacts (like `plan.md`) or lockfiles generated during verification processes.
**Action:** When adding accessible labels to UI elements, ensure any strings referenced via `$t()` are actually defined in `i18n.ts`. Clean up all temporary files before final commit.
