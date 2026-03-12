---
name: notion-design:init
description: Design a Notion workspace with craft and consistency. For dashboards, home pages, and knowledge bases.
---

# Init

Start here. Read SKILL.md first.

## Check for system.md

**If `.notion-design/system.md` exists:** Read it. Decisions are already made. Skip to building — use the saved conventions. If the user wants to change something, update system.md first.

**If no system.md:** Full workflow below.

## Full Workflow

### Phase 1: Intent

Ask the three questions one at a time. Wait for specific answers before moving on.

1. Who is this human? (Not "a founder." The actual person — role, context, what they're thinking about when they open Notion.)
2. What must they accomplish? (The verb. "See what's blocked." "Find a policy." "Capture before it evaporates.")
3. What should this workspace feel like? (Not "organized and clean." Specific. Dense like a cockpit? Calm like a library?)

If answers are vague, ask a follow-up. Don't proceed on "I want to manage my projects."

### Phase 2: Domain Exploration

Produce all four outputs before proposing anything:

```
Domain: [5+ concepts, metaphors, vocabulary from this workspace's world]
Palette: [icon style — WHY | cover approach — WHY | highlight color — WHY | section rhythm — WHY]
Signature: [one structural or visual element unique to THIS workspace]
Rejecting: [default 1] → [alternative], [default 2] → [alternative], [default 3] → [alternative]
```

Then ask: "Does this direction feel right?"

### Phase 3: Architecture Proposal

Present all five levers with specific decisions:
- Information architecture (flat-database / nested-pages / hybrid — and why)
- Database schemas (which databases, key properties, relation structure)
- View strategy (which view type on which database, what question each answers)
- Visual rhythm (icon system, cover approach, section patterns, density)
- Navigation (home page structure, sidebar organization)

Ask after each lever section: "Does this feel right before I continue?"

### Phase 4: Approval

Get explicit approval for the full proposal. Partial approval means iterate only the rejected sections, re-present those, repeat. Do not start building on partial approval.

### Phase 5: Build

State the checkpoint before every MCP action:

```
Intent: [who, what, feel]
Palette: [icon style, covers, highlight color — WHY]
Architecture: [flat/nested/hybrid — WHY]
Density: [spacious/moderate/compact — WHY]
```

Execute in this exact order (order matters — relations require both databases to exist):

1. Create top-level pages via `notion-create-pages`
2. Create databases with core schemas — NO relation properties yet — via `notion-create-database`
3. Wire relation properties via `notion-update-data-source` — now all databases exist
4. Configure views via `notion-create-view` and `notion-query-database-view`
5. Add content blocks (callouts, dividers, section headers, linked databases) via `notion-update-page`
6. Set icons and covers via `notion-update-page`

Run mandate checks after step 6 before presenting:
- Swap test: could you swap to defaults and nobody notice?
- Signature test: can you point to 3+ elements unique to this workspace?
- Density test: does density match the stated intent?

If any test fails, fix before showing.

## After Building

Offer to save:

```
"Want me to save these workspace decisions for future sessions?"
```

If yes, write `.notion-design/system.md` using the template in `references/validation.md`.
