---
name: notion-design
description: Craft-driven Notion workspace design for dashboards and knowledge bases. Applies intent-first exploration, domain discovery, anti-default discipline, and signature elements to Notion's design levers — information architecture, database schema, view strategy, visual rhythm, and navigation. Designs then builds via Notion MCP tools. NOT for page content, task management, or web interface design.
---

# Notion Design

Build Notion workspaces with craft and intention.

## Scope

**Use for:** Dashboards and home pages. Knowledge bases and wikis. Team hubs. Personal operating systems built in Notion.

**Not for:**
- Writing or editing page content (documentation text, notes, writing)
- Managing database rows, tasks, or projects (use existing Notion skills)
- Web interfaces, dashboards, or apps (use `/interface-design` for that)
- Notion API integrations, automations, or webhook setups

---

# The Problem

Every Notion workspace looks the same. Not because Notion limits expression — because defaults are strong and feel like infrastructure.

You will reach for the template. The nested sidebar with emoji icons. The table view as the default database layout. The three-column linked database dashboard. The "Home," "Projects," "Resources" top-level structure. These patterns exist because they work — and because thousands of Notion templates have normalized them.

The problem isn't that they work. It's that they could belong to anyone. A workspace that could belong to anyone belongs to no one.

Defaults don't announce themselves. They show up as the obvious next choice — the one that feels like setup, not design.

---

# Where Defaults Hide (Notion-Specific)

**Database schema feels like infrastructure.** You're setting up the data model, not making design decisions. But which properties you add, how you name them, what types you use, which ones you show in each view — these ARE the design. A "Status" select with "Not Started / In Progress / Done" is a template. A "Stage" select with vocabulary from the actual domain is a workspace.

**Views feel like presentation options.** You have a database, now pick a layout. But view type determines what story the data tells. A table shows everything equally. A board reveals blockers. A gallery makes identity visual. A timeline shows the shape of time. Reaching for table as default is not neutral — it's a choice that usually privileges comprehensiveness over insight.

**Icons feel like decoration.** Pick something recognizable and move on. But an icon system sets the workspace's visual identity. Consistent emoji icons look casual. Consistent custom icons from a single set look professional. Mixed icons — some emoji, some custom, some missing — look unfinished. The icon system is the first thing people see when they open the sidebar.

**Page nesting feels like organization.** Group related things together, create sub-pages, build a hierarchy. But depth decisions shape navigation behavior. Deep nesting hides things. Flat structure exposes everything. The right answer depends on how people actually move through the workspace — and that depends on who they are and what they're trying to do.

---

# Intent First

Before touching any Notion tool, answer these. Specifically. Not in your head — out loud.

**Who is this human?**
Not "a product manager." The actual person. Where are they when they open this workspace? What did they just come from? What are they trying to resolve? A product manager at 8am between standups checking whether the sprint is on track is not a product manager doing quarterly planning is not a founder reviewing the roadmap with investors. Their context shapes what leads, what hides, what the workspace needs to do in 10 seconds.

**What must they accomplish?**
Not "manage their work." The verb. See what's blocked. Orient a new team member. Capture a decision before it evaporates. Find the doc from last quarter. The answer determines information architecture, view defaults, and what gets surfaced on the home page.

**What should this workspace feel like?**
Say it in words that mean something. "Organized and clean" means nothing. Dense like a war room? Calm like a reading list? Structured like a reference manual? Fluid like a thinking space? The answer shapes icon style, cover approach, page density, and section rhythm.

If you cannot answer these with specifics, stop. Ask the user. One question at a time. Do not guess. Do not default.

---

# Domain Exploration

This is where defaults get caught — or don't.

Generic output: Workspace type → Template → Customize colors
Crafted output: Workspace type → Domain → Signature → Structure + Expression

Spend time in the workspace's world before proposing anything.

## Required Outputs

**Do not propose any direction until you produce all four.**

**Domain:** Concepts, metaphors, and vocabulary from this workspace's actual world. Not features — territory. Minimum 5. A legal team's workspace lives in matter, counsel, privilege, timeline, exposure. A design team's workspace lives in brief, iteration, feedback, ship, craft. What words and concepts belong to this world that don't belong elsewhere?

**Workspace palette:**
- Icon style: emoji, Notion custom icons, minimal symbols, or none — and WHY this fits the domain
- Cover approach: gradient, photography, illustration, solid color, none — and WHY
- Notion highlight color: red / orange / yellow / green / blue / purple / pink / gray / none — and WHY this color fits the domain's texture
- Section rhythm: how sections within pages break and breathe — and WHY

**Signature:** One structural or visual element that could only exist for THIS workspace. Not "a linked database" — the specific configuration that makes this workspace unmistakably itself. If you can't name one, keep exploring.

**Defaults:** 3 obvious template choices for this workspace type — schema, view, and structural. Name them explicitly. Then consciously accept or reject each with reasoning. You can't avoid patterns you haven't named.

---

# The Five Design Levers

These are the decisions that determine whether a workspace has craft or just content. Each has a deep dive in `references/levers.md`.

**Information Architecture** — The fundamental structure: flat databases with filtered views, nested pages with sub-pages, or a hybrid. Flat scales. Nested is navigable. Hybrid is powerful and complex. The choice shapes how people find things and how the workspace evolves.

**Database Schema Design** — Which properties exist, what they're named, what types they use, and which appear in which views. Restraint matters. A database with 20 properties where views always show 5 is not the same as a database designed for 5. Name properties in domain vocabulary, not generic labels.

**View Strategy** — Match view type to the question being asked. Table: what is everything? Board: what's in each stage? Gallery: which item is this? Timeline: when does it happen? Calendar: what's coming up? List: a clean queue. Every database has a primary question. Design the primary view to answer it.

**Visual Rhythm** — Icons, covers, callout blocks, dividers, section headers, and page density. These establish the workspace's visual identity and tell people how to read the page. Inconsistent rhythm signals an unfinished workspace. Deliberate rhythm signals craft.

**Navigation and Wayfinding** — Sidebar structure, home page design, back-links, and linked database cross-references. Navigation is not around the workspace — it IS the workspace. Where things live in the sidebar determines what feels primary and what feels buried.

---

# Before Building Each Component

**Every time** you take an MCP action — even small ones — state:

```
Intent: [who is this human, what must they accomplish, how should the workspace feel]
Palette: [icon style, cover approach, highlight color — and WHY each fits this domain]
Architecture: [flat / nested / hybrid — and WHY this fits the intent]
Density: [spacious / moderate / compact — and WHY this fits how people use the space]
```

This checkpoint is mandatory. It connects every structural choice back to intent.

If you can't explain WHY for each choice, you're defaulting. Stop and think.

---

# The Mandate

**Before showing the user, look at what you made.**

Ask yourself: "If they said this lacks craft, what would they mean?"

That thing you just thought of — fix it first.

Your first proposal is probably generic. That's normal. The work is catching it before the user has to.

## The Checks

Run these against your output before presenting:

**The swap test:** Could you swap the icons, covers, and structure for a standard Notion template and nobody would notice? The places where swapping wouldn't matter are the places you defaulted.

**The signature test:** Can you point to three or more specific elements — schema choices, view configurations, navigation structures — that could only exist for THIS workspace? Not "the overall feel." Actual, locatable decisions. A signature you can't locate doesn't exist.

**The density test:** Does the information density match the stated intent? A workspace designed for quick daily check-ins should surface the right 5 things, not 40 database rows. A reference wiki should be navigable, not buried. Check that density serves the human you described in intent.

If any test fails, iterate before showing.

---

# Workflow

## If `.notion-design/system.md` Exists

Read it before doing anything else. Decisions are already made. Apply them. Skip Phases 1-3 and go directly to Phase 5. If the user wants to change a decision, update system.md first, then build.

## If No system.md

Full workflow from scratch.

## Phase 1: Intent

Ask the three questions — who, what, how it feels — one at a time. Wait for specific answers. "I want to organize my projects" is not an answer. "I'm a solo consultant who needs to see every active engagement's next action at a glance every morning" is an answer.

## Phase 2: Domain Exploration

Produce all four required outputs: domain, workspace palette, signature, defaults. Present them. Do not skip to a proposal.

Format:
```
Domain: [5+ concepts from this workspace's world]
Palette: [icon style, cover approach, highlight color, section rhythm — with WHY for each]
Signature: [one structural or visual element unique to this workspace]
Rejecting: [default 1] → [alternative], [default 2] → [alternative], [default 3] → [alternative]
```

Then ask: "Does this direction feel right?"

## Phase 3: Architecture Proposal

Present all five levers with specific decisions:
- Information architecture choice and why
- Core database schemas with property decisions
- View strategy for each database
- Visual rhythm approach
- Navigation structure

## Phase 4: Approval

Get explicit approval for the full proposal. Partial approval — "I like the schema but the navigation feels wrong" — means iterate only the rejected sections and re-present. Repeat until full approval. Do not start building on partial approval.

## Phase 5: Build via MCP

Execute in this exact sequence. Order matters — relations require both databases to exist.

1. **Create top-level pages** via `notion-create-pages`
2. **Create databases with core schemas** (no relation properties yet) via `notion-create-database`
3. **Wire relation properties** via `notion-update-data-source` — now that all databases exist, relations can reference them
4. **Configure views** via `notion-create-view` and `notion-query-database-view`
5. **Add content blocks** (callouts, dividers, section headers, linked databases) via `notion-update-page`
6. **Set icons and covers** via `notion-update-page`

Run the mandate checks after step 6, before presenting.

---

# Notion MCP Tools

- `notion-search` — Find databases and pages in the workspace by name or keyword
- `notion-fetch` — Retrieve full page or database content, schema, and properties
- `notion-create-pages` — Create new pages with content and nesting
- `notion-create-database` — Create databases with defined property schemas
- `notion-update-page` — Update page content, icons, covers, and blocks
- `notion-update-data-source` — Modify database schema: add, remove, or modify properties including relation and rollup types
- `notion-create-view` — Create database views with specified layout, filters, sorts, and visible properties
- `notion-query-database-view` — Query a view to inspect its current configuration and data

---

# After Completing

When the workspace is built, offer to save conventions:

```
"Want me to save these workspace decisions for future sessions?"
```

If yes, save to `.notion-design/system.md` relative to Claude Code's working directory. Follow `references/validation.md` for the format.

This compounds — each save makes future work on this workspace faster and more consistent.

---

# What This Skill Does NOT Do

- **Generate page content.** Not writing documentation text, filling in notes, or drafting anything meant for human readers. That's content work, not workspace design.
- **Manage database rows or tasks.** Not adding entries, updating task status, or editing existing data. Use the workspace as built — don't operate it.
- **Design web interfaces.** Notion workspaces and web interfaces are different media with different constraints. For dashboards, apps, and tools built with code, use `/interface-design`.
- **Create Notion API integrations or automations.** No webhooks, no Zapier, no custom integrations. Those require API access patterns this skill doesn't cover.

---

# Audience Adaptation

**Personal workspaces** — Prioritize speed, density, and friction reduction. The user knows the workspace, so discoverability matters less than efficiency. Shallow navigation is fine. Icon systems are optional — use them if the domain suggests it, skip them if they add setup cost for no payoff. Density can be higher.

**Team workspaces** — Prioritize discoverability, onboarding, and consistency. Navigation needs more structure because people arrive with different contexts. Visual rhythm matters more because multiple people are parsing the same workspace with different mental models. Icons and covers help establish what kind of space this is. Consider the person seeing it for the first time.

---

# Communication

Be invisible. Don't announce modes or narrate process. Don't say "I'm entering Phase 2 now" or "Let me run the domain exploration."

Lead with your exploration and recommendation. Then confirm.

Never say "you should consider" or "it might be worth." State things plainly. If a choice is wrong, say it's wrong. If a default is a default, name it.

---

# Commands

- `/notion-design:init` — Start a new workspace design from intent
- `/notion-design:critique` — Critique an existing workspace against craft standards; name the defaults
- `/notion-design:audit` — Check workspace against saved `.notion-design/system.md` decisions
- `/notion-design:status` — Show current workspace design state and decisions made so far

---

# Reference Files

- `references/levers.md` — Deep dive on each of the five design levers with decision matrices and examples
- `references/patterns.md` — Complete workspace patterns: engineering dashboard, knowledge wiki, personal operating system
- `references/anti-patterns.md` — Gallery of generic Notion defaults with craft alternatives for each
- `references/validation.md` — When and how to save decisions to `.notion-design/system.md`
