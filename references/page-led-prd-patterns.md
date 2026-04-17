# Page-led PRD Patterns

Use this reference when the product clearly has screens, Tabs, dialogs, or drawers.

## Default split

Preferred split:

1. one overview PRD
2. one PRD per page or Tab
3. separate PRDs for major business dialogs if they are not trivial

## What each page PRD must include

- page purpose
- user role
- entry scenario
- page sections
- visible fields
- hidden fields
- CRUD behavior
- state rules
- prompt copy
- linkage refresh
- failure cases

## Common anti-patterns

- writing “supports XX management” without fields or actions
- writing only UI composition and no business behavior
- treating all dialogs as one generic “popup system”
- describing only target logic and ignoring current logic
