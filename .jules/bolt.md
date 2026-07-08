## 2024-05-24 - [Plan Review Directives]
**Learning:** High-level validation steps like "Verify syntax with custom Python script" violate the Specificity Rule of plan reviews, which requires concrete execution commands. Missing formatting steps violate the Completeness Rule.
**Action:** When proposing an execution plan, always explicitly spell out the tools/commands to be run (e.g., "Create python script", "Run script", "Delete script") and ensure codebase formatting steps (`clang-format`) are explicitly included.
