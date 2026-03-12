---
name: notion-design:status
description: Show current Notion workspace design state from .notion-design/system.md.
---

# Status

Show the current workspace design state.

## If `.notion-design/system.md` exists

Read it and display:

```
Workspace Design

Who: [from Intent.Who]
Task: [from Intent.Task]
Feel: [from Intent.Feel]

Architecture: [Structure] — [Spine]
Max depth: [Depth]

Palette:
- Icons: [Icons]
- Covers: [Covers]
- Highlight: [Highlight color]
- Sections: [Sections]
- Density: [Density]

Databases:
[For each entry in View Strategy]
- [Database name] → [view type]: [question it answers]

Navigation:
- Home: [Home structure]
- Sidebar: [Sidebar depth] levels max

Signature: [Signature element]

Decisions recorded: [count of rows in Decisions table]
```

## If no system.md

```
No workspace design system found.

Options:
1. /notion-design:init — Design a new workspace from scratch
2. /notion-design:critique <page> — Evaluate an existing workspace for defaults
```
