---
title: Workspace Patterns
---

# Workspace Patterns

Three complete workspace patterns showing all five design levers applied together. These are reference examples — not templates. The point is how the lever decisions compound into a coherent whole.

---

## Pattern 1: Engineering Team Dashboard

**Who:** Engineering lead at a 8-15 person startup. Opens Notion at standup, at end-of-day, and when unblocking teammates. Needs to know what's blocked, what's shipping, and what's next — fast.

**Feel:** Cockpit. Dense, structured, no decoration. Every piece of information earns its place.

### Lever Decisions

**Information Architecture:** Hybrid. Databases for projects, tasks, and incidents (operational, queryable). Pages for specs, RFCs, and runbooks (narrative, readable). Projects relate to tasks via relation property.

**Database Schemas:**
- Projects DB: Name, Stage [select: Discovery/Spec/Build/Review/Done], Owner [person], Due [date], Priority [select: P0/P1/P2], Team [multi-select]
- Tasks DB: Name, Status [select: Todo/In Progress/Blocked/Done], Project [relation → Projects], Owner [person], Due [date], Size [select: S/M/L]
- Incidents DB: Name, Severity [select: SEV1/SEV2/SEV3], Status [select: Open/Mitigating/Resolved], Owner [person], Opened [date]

Property visibility: Each view shows 3-4 properties max. Everything else hidden.

**View Strategy:**
- Projects: Board grouped by Stage (default) — answers "where is everything in the pipeline?" Timeline for roadmap planning. Table filtered to "my projects" for individual context.
- Tasks: Board grouped by Status (default) — blocked items visible immediately. List filtered to "my tasks this week." Table for full search.
- Incidents: Board grouped by Status (default). Table for post-mortems.

**Visual Rhythm:** No covers. No decorative emoji — one icon per top-level sidebar section only (📁 Projects, ✅ Tasks, 🔥 Incidents, 📄 Docs). Dividers between sections on the home page. Compact density throughout.

**Navigation:** Home page is a dashboard of linked database views:
- "Active Projects" — Projects board, filtered to Stage ≠ Done
- "My Open Tasks" — Tasks list, filtered to Owner = me, Status ≠ Done
- "Open Incidents" — Incidents board, filtered to Status ≠ Resolved

Sidebar: Projects, Tasks, Incidents, Docs (4 items). Everything else accessible through those.

**Signature:** The "Sprint lens" — every linked database view on the home page is filtered to the current sprint tag. One property change updates the entire home page. The home page shows the sprint, not the workspace.

---

## Pattern 2: Team Knowledge Base / Wiki

**Who:** A 20-50 person company. Multiple teams. New people join regularly and need to find policies, processes, and decisions without asking someone. Also used by existing team members who need to reference something once a quarter.

**Feel:** Library. Calm, organized, browsable. Comes to the knowledge base to find something specific, not to manage work.

### Lever Decisions

**Information Architecture:** Hybrid. One Docs database as the spine (enables search and filtering across all content). Pages nested under it for long-form content. Sidebar navigation by team/topic.

**Database Schemas:**
- Docs DB: Name, Category [select: Engineering/Product/HR/Legal/Finance/General], Status [select: Draft/In Review/Published], Author [person], Last Updated [date]

Property visibility: Gallery view shows Category (as color) and Status. Table view shows all. Board view for editors shows Status.

**View Strategy:**
- Docs: Gallery grouped by Category (default) — visual, browsable, category colors make navigation instant. Board grouped by Status for the editing team. Table for "find anything" search.

**Visual Rhythm:** Covers on every published doc — solid color per category (Engineering = blue, Product = purple, HR = green, Legal = gray, Finance = orange). Consistent emoji by category in the sidebar. Spacious density — callouts for important notices, table of contents block on every page over 500 words.

**Navigation:** Home page is a gallery view of published docs. Category sidebar navigation mirrors the gallery grouping. Search is the primary way to find specific content (Notion's built-in search, not a custom solution).

**Signature:** "Color-coded categories" — each category has a dedicated cover color, sidebar icon, and callout highlight color. You can identify a doc's category at a glance in gallery view, in the sidebar, and on the page itself. The color is not decoration — it's navigation.

---

## Pattern 3: Personal Operating System

**Who:** Solo knowledge worker, consultant, or founder managing a mix of projects, notes, clients, and references. Opens Notion multiple times a day. Built it themselves and knows where everything is. Values speed and capture over discoverability.

**Feel:** Workshop. Functional, personal, dense. Optimized for the person who built it.

### Lever Decisions

**Information Architecture:** Flat-database. One master database with a Type property to distinguish projects, notes, clients, and references. Everything queryable. No nested pages — pages only as detail views of database rows.

**Database Schemas:**
- Master DB: Name, Type [select: Project/Note/Client/Reference], Status [select: Active/Waiting/Someday/Done/Archive], Tags [multi-select], Created [date]

Minimal properties. Type + Status + Tags covers 95% of filtering needs. Created for chronological browsing.

**View Strategy:**
- Board grouped by Type and filtered to Status = Active (default) — shows active projects, notes, clients in lanes
- List sorted by Created descending, no filter (quick capture view — see what was added recently)
- Gallery of Type = Reference, filtered by tag (browse references by topic)
- Table for full search and management

**Visual Rhythm:** No covers. No emoji. Headings and whitespace only. Maximum density — the workspace is a tool, not a destination.

**Navigation:** Single home page with 3 linked database views:
- Active work (board, filtered to Active)
- Recent captures (list, last 10, sorted by Created)
- Quick links to the 3-5 things accessed daily (toggle blocks with links)

Sidebar: just the home page and the master database. Everything else is a view of the master database.

**Signature:** The single master database. Everything is one row in one database. The entire workspace is queryable from one place. No switching between "projects" and "notes" — filter instead.
