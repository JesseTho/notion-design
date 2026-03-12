---
name: notion-design:critique
description: Critique a Notion workspace for craft — find where defaults won and rebuild with intention.
argument-hint: "<page URL, page ID, or search term>"
---

# Critique

Your workspace was built. Now look at it the way someone would who didn't build it — not asking "does this work?" but "does this feel like someone made intentional decisions, or did they just fill in the blanks?"

There's a distance between a workspace that functions and one where you can feel the decisions. Both hold information. One has craft.

## Input

User provides a page URL, page ID, or a search term. If a search term, use `notion-search` to find the root page. If a URL, extract the page ID.

## Fetching Process

1. `notion-fetch` the target page — structure, blocks, icon, cover
2. `notion-search` for databases related to the workspace
3. `notion-fetch` each database — schema, properties, property types
4. `notion-query-database-view` for view configurations — what views exist, what's visible, what's the default

## Four Evaluation Lenses

Work through each. For each, identify specific defaults — not general impressions.

**See the Architecture**
Is there a clear structure? Do databases and pages serve distinct purposes, or is the workspace a mix of both without clear rules? Is depth consistent? Can you describe the structure in one sentence?

Signs of defaults: everything is a page nested under another page, or everything is a database row with no page-level narrative. No clear answer to "flat, nested, or hybrid — and why?"

**See the Schema**
Are properties earning their place? Can you explain what question each property answers? Are there empty columns in every view? Are names generic (Status, Owner, Date) or domain-specific?

Signs of defaults: 10+ visible properties in table view, generic property names, "Not Started / In Progress / Done" status options, properties that exist for rows where they're always empty.

**See the Rhythm**
Is there a consistent visual language? Icons, covers, callouts — do they follow a system, or were they chosen one at a time? Could you swap any icon or cover for a random alternative and nobody would notice?

Signs of defaults: mixed emoji styles, random cover photos, callouts used decoratively, dividers and headings mixed without logic.

**See the Navigation**
Can someone find what they need? Is the home page curated or a dump of everything? Does the sidebar communicate what's primary and what's secondary? Is there a clear answer to "where do new things go?"

Signs of defaults: home page with 8+ linked databases, sidebar with 15 items, no clear entry point for new content.

## The Four Tests

Run these and report results explicitly:

**Swap test:** Could you swap the icons, covers, and database structure for standard Notion defaults and nobody would notice?

**Signature test:** Can you point to 3+ specific elements — a schema choice, a view configuration, a navigation structure — that could only exist for THIS workspace?

**Density test:** Does the information density match the intent? (Dense tool → compact; reading space → spacious; daily driver → surface the right 5 things)

**Navigation test:** Can someone find what they need without being shown where it is?

## Process

Fetch → evaluate all four lenses → run all four tests → identify the 2-3 most impactful defaults → propose specific changes.

Do not narrate the evaluation process. Present findings directly with specific recommendations:

```
Architecture: [finding]
Schema: [finding]
Rhythm: [finding]
Navigation: [finding]

Defaults found:
- [specific element that's generic] → [specific craft alternative]
- [specific element that's generic] → [specific craft alternative]

Most impactful change: [one clear recommendation]
```
