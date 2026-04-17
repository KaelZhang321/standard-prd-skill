# standard-prd

Business-first standard PRD skill for AI coding agents.

This skill helps agents turn scattered requirement material into detailed, developer-guiding PRDs with:

- page-by-page or Tab-by-Tab splitting
- explicit CRUD business logic
- visible fields vs hidden system fields
- exact validation, format, length, enum, and state rules
- export / send / preview artifact definitions
- screenshot-backed page anchors when design files exist

## Why this skill exists

Many PRD outputs fail in the same way:

- they summarize instead of specifying
- they say “supports create/update/delete/query” without defining behavior
- they describe pages without listing concrete fields
- they leave validation, ordering, export format, and state rules ambiguous

This skill is designed to force the missing business detail back into the document.

## Installation

After this repository is published publicly to GitHub, install it with:

```bash
npx skills add https://github.com/<owner>/standard-prd-skill
```

If your agent prefers owner/repo syntax, this usually also works:

```bash
npx skills add <owner>/standard-prd-skill
```

## What the skill does

The skill tells the agent to:

1. Read all relevant requirement sources first.
2. Treat design files and prototypes as page truth.
3. Split PRDs by page or Tab when the UI clearly defines pages.
4. Describe business behavior in detail rather than stopping at headings.
5. Write CRUD logic explicitly:
   - query trigger rules
   - create defaults
   - edit vs read-only fields
   - delete scope and confirmations
   - detail-view reflection scope
6. Separate:
   - visible page fields
   - hidden system fields
7. Preserve:
   - current logic vs new logic
   - correct vs wrong examples
   - delimiter rules
   - ordering rules
   - explicit prompt copy
8. Define generated artifact behavior:
   - preview
   - export
   - send
   - file type
   - naming rules
   - status impact

## Recommended use cases

Use this skill when:

- requirement docs are too high-level
- product docs are mixed with screenshots and partial notes
- the output must guide implementation, not just align stakeholders
- the project has list/detail/form/dialog workflows
- the project has strong validation, state, or linkage behavior
- the project has `.pen`, Figma-like, or HTML prototype files

## Example prompts

### Example 1: Convert mixed docs into page-level PRDs

```text
Use the standard-prd skill to read this project folder and generate standard PRDs split by page and Tab.
```

### Example 2: Rewrite an existing weak PRD

```text
Use the standard-prd skill to rewrite this PRD. It is too vague. Add explicit CRUD logic, field rules, and visible vs hidden fields.
```

### Example 3: Improve one page only

```text
Use the standard-prd skill to regenerate only the “客户详情编辑” page PRD with explicit validation, save behavior, and linked-page refresh rules.
```

## How to use the skill well

When invoking this skill, provide:

- the folder or repo containing source docs
- the design file if available
- whether you want:
  - one overview PRD
  - page-level PRDs
  - one page rewritten as a sample
- whether uncertain rules should be marked as:
  - `待确认`
  - `建议默认规则（待确认）`

## Output style enforced by the skill

The skill intentionally prefers:

- rich business logic
- low implementation bias
- concrete page descriptions
- explicit field contracts
- explicit operation and state rules

It intentionally avoids:

- vague summaries
- architecture-heavy PRDs
- generic “support CRUD” wording
- leaving exports, actions, or status transitions unspecified

## Repository structure

This repository is a single-skill repository recognized by the skills CLI because the root contains `SKILL.md`.

```text
standard-prd-skill/
├── README.md
├── SKILL.md
├── LICENSE
└── references/
    ├── page-led-prd-patterns.md
    ├── crud-detail-checklist.md
    └── prd-template.md
```

## License

MIT
