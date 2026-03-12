---

# Validation and Persistence

When and how to save workspace design decisions, and what to check when auditing a workspace for consistency.

---

## When to Save

Save to `.notion-design/system.md` when:
- A workspace design session establishes conventions that should persist
- A pattern is reused across multiple databases or pages (icon system, view defaults, property naming)
- A structural decision is made that future sessions should not re-litigate

## When Not to Save

Don't save:
- One-off page structures specific to a single page's content
- Temporary experiments or exploratory decisions
- Content decisions (what to write, not how to structure)
- Database-specific property choices that don't generalize to other databases

## System.md Format

Save to `.notion-design/system.md` relative to Claude Code's working directory. Use this template exactly:

```markdown
# Workspace Design System

## Intent
Who: [specific person/team description]
Task: [what they accomplish here]
Feel: [how the workspace should feel]

## Information Architecture
Structure: [flat-database | nested-pages | hybrid]
Spine: [what holds the workspace together]
Depth: [max nesting levels]

## Workspace Palette
Icons: [emoji-minimal | emoji-expressive | no-icons | consistent-set]
Covers: [photos | gradients | solid | none]
Highlight color: [red | orange | yellow | green | blue | purple | pink | gray | none]
Sections: [dividers | whitespace | callouts | headings]
Density: [spacious | moderate | compact]

## Database Conventions
Property visibility: [minimal | moderate | full]
Default view: [view type — and why]
Naming: [convention for database names]

## View Strategy
[Database name] → [view type]: [what question it answers]

## Navigation
Home structure: [description]
Sidebar depth: [max levels]

## Signature
[The one element unique to this workspace]

## Decisions
| Decision | Rationale | Date |
|----------|-----------|------|
```

## Pattern Reuse

Before designing a new workspace element, check system.md:
- Convention exists? Follow it. Don't create a parallel convention.
- Need variation? Extend the existing convention with reasoning added to the Decisions table.

This compounds — each saved decision makes future sessions faster and more consistent.

---

## Validation Checks

Used by `/notion-design:audit` when comparing a workspace against system.md.

**Icons** — Does every page follow the declared icon strategy? (If system.md says emoji-minimal: are there pages with random emoji? If no-icons: are any emoji present?)

**Views** — Do database default views match the view strategy table? (If system.md says Projects → Board: is the default view a board?)

**Property visibility** — Are visible properties consistent with the declared level? (If system.md says minimal: are there views showing 8+ columns?)

**Naming** — Do database names and property names follow the declared convention? (If system.md says Title Case with domain vocabulary: are there "Set Status" or "Due Date" properties?)

**Density** — Do section patterns match the declared density? (If system.md says compact: are there decorative callouts or photo covers?)

**Navigation** — Does the sidebar depth stay within the declared maximum? Are home page views consistent with what was designed?

After writing, commit:
```bash
cd /Users/Jesse/notion-design && git add .claude/skills/notion-design/references/validation.md && git commit -m "feat: add validation reference for system.md persistence"
```
