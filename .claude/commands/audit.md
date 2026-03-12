---
name: notion-design:audit
description: Check a Notion workspace for consistency with saved design decisions in .notion-design/system.md.
---

# Audit

Check a workspace against its saved design decisions.

## Prerequisite

`.notion-design/system.md` must exist. If it doesn't: suggest running `/notion-design:init` to design the workspace, or `/notion-design:critique` to evaluate it without saved decisions.

## Process

1. Read `.notion-design/system.md`
2. Use `notion-search` to find databases and key pages in scope
3. Use `notion-fetch` to retrieve database schemas and page structures
4. Use `notion-query-database-view` to inspect view configurations
5. Compare each system.md convention against what's in the workspace

## Checks

**Icons** — Does every page follow the declared icon strategy?
**Views** — Do database default views match the view strategy table?
**Property visibility** — Are visible properties consistent with the declared level?
**Naming** — Do names follow the declared convention?
**Density** — Do section patterns match the declared density?
**Navigation** — Does sidebar depth stay within the declared max?

## Report Format

```
Audit: [workspace name or root page]

✓ Icons: consistent (emoji-minimal)
✗ Views: Projects DB uses Table (system.md: Board)
✗ Property visibility: Docs DB shows 8 properties (system.md: minimal)
✓ Naming: consistent Title Case with domain vocabulary
✓ Density: compact throughout

Issues:
- Switch Projects DB default view to Board grouped by Stage
- Hide Created, Last Edited, Author properties from Docs DB table view
```

## After Reporting

Offer to fix violations:

```
"Want me to fix these? I'll update each one and confirm before applying."
```

Fix one at a time, confirm with the user after each change. Use `notion-update-data-source` for schema changes and `notion-create-view` for view changes.
