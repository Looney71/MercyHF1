## 2024-06-30 - Accessible Dynamic Search Bar Counters
**Learning:** Screen readers will not announce updates to dynamic text blocks like "1 of 5 matches" when cycling through search results unless explicitly told to do so, leaving keyboard users without context of their search state. Icon-only buttons (like Prev/Next) also frequently lack context.
**Action:** Always add `aria-live="polite"` to dynamically updating search/match counters, and pair it with `aria-label` and `title` attributes (using i18n keys) on surrounding icon-only controls.
