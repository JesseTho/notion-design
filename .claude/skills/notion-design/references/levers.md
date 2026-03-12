---
title: Design Levers
---

# Design Levers

Deep dives on each of the five levers that determine whether a Notion workspace has craft or just content.

---

## Lever 1: Information Architecture

What it controls: How the workspace is fundamentally organized — whether databases or pages form the spine, how deep nesting goes, and what deserves its own page vs. being a database row.

### The Three Structures

**Flat-database:** Databases are the primary organizational unit. Pages exist mainly as detail views of database rows. Everything queryable, filterable, linkable.
- Best for: structured data (CRM, task tracking, inventory, project pipeline), any workspace where "show me all X where Y" is a frequent question
- Example: A consultant's workspace where every engagement is a database row with properties for client, status, revenue, next action — and the "page" for each engagement is just its detail view

**Nested-pages:** Pages are the primary organizational unit. Databases serve specific sections. Navigation happens through the sidebar tree.
- Best for: narrative content (handbooks, wikis, documentation), reading-heavy workspaces, content that isn't uniformly structured
- Example: A company handbook where HR policies, engineering standards, and team rituals are pages nested under departments — with a few databases for FAQs and decision logs

**Hybrid:** Pages and databases coexist intentionally. Pages for narrative/reference, databases for operational data.
- Best for: most team workspaces — a project hub where projects are database rows but each project has a linked spec page
- The default architecture for dashboards + knowledge bases

### Decision Matrix

| Question | Flat-DB | Nested-Pages | Hybrid |
|----------|---------|--------------|--------|
| "Show me all X where Y" frequent? | ✓ | ✗ | ✓ |
| Content is primarily long-form reading? | ✗ | ✓ | ✓ |
| Multiple people add different types of content? | ✓ | ✗ | ✓ |
| Single user, quick capture priority? | ✓ | ✗ | ✓ |
| Content varies widely in structure? | ✗ | ✓ | ✓ |

### Depth Limits

- Teams: max 3 levels (home → section → page). Beyond 3, people don't navigate — they search.
- Personal: max 4 levels acceptable if you built the hierarchy.
- Rule: if you can't describe the path to something in 3 words, it's too deep.

### The Core Decision: Row vs. Page

If something has properties that need filtering or sorting → database row.
If something is primarily long-form content that people read top to bottom → page.
If it's both → database row with a linked page for the narrative content.

### Interactions with Other Levers

- Flat-database → view strategy matters more (views replace navigation)
- Nested-pages → navigation lever matters more (sidebar structure IS the architecture)
- Hybrid → schema design matters for the database half; navigation for the page half

---

## Lever 2: Database Schema Design

What it controls: Which properties exist, what they're named, what types they use, and which appear in which views.

### The Restraint Principle

Start with the minimum. Add properties only when a real question demands them.

A database with 20 properties where every view shows 5 is not the same as a database with 5 well-chosen properties. The first signals accumulation. The second signals design.

Before adding a property, answer: "What question does this answer, and who asks it?" If you can't answer both, don't add it.

### Property Types and When to Use Each

**Select** — One value from a fixed list. Use for: status, stage, category, priority. Any dimension where the options are known and finite and mutually exclusive.

**Multi-select** — Multiple values from a list. Use for: tags, skills, topics. Any dimension where multiple values genuinely coexist. Overused — if people almost always pick one value, use select.

**Relation** — Links to another database. Use for: connecting projects to tasks, people to teams, clients to engagements. Creates navigable connections. More powerful than links.

**Rollup** — Aggregates a relation's data. Use for: counting related items, summing values, checking completion. Only create rollups that people will actually read.

**Formula** — Computed property. Use when the computation is simple and the result is always needed. Avoid complex formulas — they're fragile and hard to read.

**Date** — Single date or date range. Use for: deadlines, start dates, events. Don't use for tracking when something was created (Notion does that automatically).

**Person** — Assigns a Notion workspace member. Use for: owner, reviewer, assignee. Filters and notifies.

### Naming Conventions

- Domain vocabulary, not generic labels: "Stage" not "Status", "Matter" not "Project", "Counsel" not "Assignee"
- Title case for all properties
- No verbs: "Owner" not "Owned By", "Due" not "Due Date"
- No abbreviations: "Priority" not "P1/P2/P3"

### Visibility Strategy

Default: hide almost everything. Show only what answers this view's question.

For a board view grouped by Status: show Name, Owner, Due. Hide everything else.
For a table view that's an overview: show Name, Status, Owner, Priority, Due. Hide relations, formulas, created dates.
For a detail view (the page itself): show everything.

Properties that are always hidden in views but useful on the page: created date, last edited, complex formulas, rollups that only matter in context.

### Common Mistakes

- **The "just in case" property** — Added because "we might need it." Delete it. Add it when you need it.
- **The Status select with generic options** — "Not Started / In Progress / Done" belongs to every workspace. Rename to match the domain's actual vocabulary.
- **The rollup nobody reads** — Exists because someone thought it would be useful. If it's not in any view, delete it.
- **The formula that could be a select** — Complex formulas to compute something that could be a manual select with 3 options. Simpler is better.

---

## Lever 3: View Strategy

What it controls: Which view type each database uses as its default, what additional views exist, and what question each view answers.

### The Core Principle

Every view answers one question. Design the view for that question.

If a database needs to answer multiple questions, create multiple views — one per question. Don't create views that try to answer everything.

### View Types and Their Questions

**Table** — "What is everything?" Comprehensive, dense, sortable. Good for: overview, detailed search, power users who know what they're looking for. Bad for: first-time orientation, status awareness.

**Board** — "What's in each stage?" Groups rows by a select property. Best for: any workflow with stages (kanban, pipeline, review process). The board makes blockers visible instantly.

**Gallery** — "What does this look like?" Shows cards with cover images. Best for: visual content (design assets, profiles, products), any database where visual identity helps distinguish rows.

**Timeline** — "When does this happen and how long does it take?" Shows rows on a horizontal time axis. Best for: project planning, roadmaps, scheduling. Requires start and end date properties.

**Calendar** — "What's coming up when?" Shows rows on a calendar grid. Best for: events, recurring tasks, editorial calendars. Requires a date property.

**List** — "What's here?" Minimal, compact, scannable. Best for: reading lists, queues, references. No extra visual weight.

### Choosing the Default View

The default view is what people see when they open the database. It should answer the question people ask most often.

Not the most comprehensive view. The most useful view for the most frequent question.

### Multiple Views: When to Create Them

Create a new view when:
- A different role needs a different perspective on the same data (team board vs. individual list)
- A different time horizon matters (today vs. this week vs. all time)
- A different question is asked regularly (status board vs. timeline vs. detail table)

Don't create views for hypothetical questions. Create them when real questions arise.

### Filters and Sorts

Named views should have saved filters, not ad-hoc ones. "My Tasks" is a view filtered to the current user. "This Sprint" is a view filtered to the current sprint tag. Saved filters make views stable and communicable.

Sort by the property that makes the most important items float to the top: Priority descending, Due ascending, Stage by workflow order.

### Linked Databases

When to use a linked database (a view of a database embedded on another page):
- Home page showing "Active Projects" — a board view of the Projects DB filtered to In Progress
- Project page showing "Related Tasks" — a list view of Tasks DB filtered to this project via relation

When to use a separate database instead:
- When the data is structurally different enough to need different properties
- When the two databases need their own primary views and navigation

---

## Lever 4: Visual Rhythm

What it controls: Icons, covers, callout blocks, dividers, section headers, and page density. The workspace's visual identity and how people read a page.

### Icon Systems

Choose one approach. Apply it everywhere.

**Emoji-minimal** — One emoji per top-level section or category. Small set, consistent. Works when the workspace is dense and functional — icons orient, not decorate.

**Emoji-expressive** — Every page has a thematic emoji. Playful, personal. Works for personal systems and team wikis where warmth matters. Breaks down when pages multiply.

**No icons** — Clean, text-forward. Works for dense professional tools where decoration adds noise. Strong choice for engineering teams.

**Consistent icon set** — Custom Notion icons from a single set (all outline, all filled, all a single style). Looks polished. Higher setup cost.

Never mix systems. A workspace with some emoji, some custom icons, and some missing icons looks unfinished.

### Cover Strategies

**Photos** — Strong visual identity. Works for: team pages, project launches, wikis meant to feel welcoming. Requires curation — random Unsplash photos look random.

**Gradients** — Clean, colorful. Works when consistency matters more than individuality. All pages get a gradient in the same color family.

**Solid colors** — Maximum restraint. Works for dense, professional workspaces. Often combined with no-icons.

**None** — Fastest to load, most compact, least visual weight. Works for operational workspaces where people arrive knowing what they need.

### Section Rhythm

How sections within a page break and breathe.

**Callout-as-container** — Callout blocks with colored backgrounds group related content. Creates visual hierarchy without page nesting. Works for dashboards.

**Divider-between-sections** — Thin horizontal rules separate sections. Minimal, clean. Works for pages with clear sequential structure.

**Heading hierarchy** — H2 for major sections, H3 for sub-sections, no decorative elements. Works for documentation and wikis.

**Whitespace-only** — Empty lines create breathing room. No explicit separators. Works for personal pages where decoration adds friction.

### Callout Usage

Callouts should signal — warnings, tips, important context, key decisions. If removing a callout loses no meaning, it's decorative. Remove it.

Structural callouts (section containers on dashboards) are acceptable. Purely decorative callouts are noise.

### Density

**Spacious** — Generous callouts, multi-column layouts, covers on every page, whitespace between sections. Good for: onboarding pages, public wikis, pages people read slowly.

**Moderate** — Balanced. Some callouts, some whitespace, not all pages have covers. Good for: team dashboards, mixed-audience workspaces.

**Compact** — Minimal decoration, tight spacing, text-forward. Good for: personal operating systems, engineering tools, workspaces where people arrive and act, not browse.

---

## Lever 5: Navigation and Wayfinding

What it controls: How people orient themselves, find what they need, and understand where they are.

### Sidebar Structure

The sidebar is the workspace's map. What appears there communicates what's primary.

Put only top-level sections in the sidebar. Team members should be able to see the entire structure of the workspace from the sidebar without scrolling.

Sidebar items for teams: 4-8 top-level items. More than 8 and people stop reading the sidebar.
Sidebar items for personal: 3-6. The rest should be accessible from the home page or search.

### Home Page Patterns

**Hub-and-spoke** — Central page with links to all major sections. Good for: wikis, reference workspaces, anywhere people need orientation. The home page tells people where to go, not what's happening.

**Dashboard** — Home page is a live view of operational data via linked databases. Good for: project workspaces, anything with status that changes. The home page shows what's happening, not where to go.

**Directory** — Home page is a browsable list or gallery of the workspace's content organized by category. Good for: knowledge bases with many entries.

### Linked Databases as Navigation

The most powerful navigation pattern in Notion: a filtered view of a database embedded on another page.

On a home page:
- "My open tasks" — Tasks DB filtered to current user, status = open
- "Active projects" — Projects DB filtered to status = active
- "Recent documents" — Docs DB sorted by last edited, limit 10

These surfaces don't require clicking through to find things — the things come to the home page.

### For Teams: Discoverability

Test: can a new team member find what they need without being shown where it is?

If no: the workspace has a navigation problem, not a content problem. Fix the structure before adding more content.

Signs of poor discoverability: everything is one level deep in the sidebar, search is the only way to find things, databases have no named views, pages have no table of contents.

### For Personal: Reducing Friction

Test: can you get to your 3 most-used things in 2 clicks or fewer?

If no: the workspace has too much friction. Pin the daily-driver pages to the top of the sidebar. Put linked database views for active work on the home page. Archive older content so it doesn't compete for attention.
