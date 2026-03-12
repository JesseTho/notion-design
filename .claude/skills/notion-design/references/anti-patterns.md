---
title: Anti-Patterns
---

# Anti-Patterns

Eight generic Notion defaults. Each one looks like a reasonable choice until you look at it closely. Named here so you can avoid them without having to discover them again.

---

## 1. The Property Hoarder

**What it looks like:** Every database has 12-20+ properties. Every view shows all of them. The table scrolls horizontally. Half the columns are empty for most rows.

**Why it happens:** "We might need it later." Properties are easy to add and feel productive. Each one answers a hypothetical question. The database fills up with potential.

**What craft looks like:** Start with 3-5 properties that answer real, current questions. Add a property only when someone asks a question that the existing schema can't answer. Hide all but what a specific view needs. A database with 5 intentional properties is more useful than one with 20 accidental ones.

---

## 2. Table View Everything

**What it looks like:** Every database in the workspace uses table as its default view. The table shows all rows, all properties, in a grid. Navigation is scrolling and searching.

**Why it happens:** Table is Notion's default view. It shows "all the data," which feels complete and safe. Other view types require a decision about what question to answer.

**What craft looks like:** Choose the view that answers the question most people ask most often. A project tracker's primary question is "what's in progress?" — board answers that. Table doesn't. The table still exists as a secondary view for full search, but the default view matches the primary question.

---

## 3. The Emoji Rainbow

**What it looks like:** Every page has a different emoji icon chosen in the moment. 📋 for some pages, 🎯 for others, 🧩, 💡, ✨ — no pattern, no system. The sidebar is a fruit salad.

**Why it happens:** Notion prompts you to add an icon when you create a page, and picking a contextual emoji feels natural. It happens one page at a time, so the inconsistency is invisible until you look at the sidebar as a whole.

**What craft looks like:** Choose an icon strategy before creating pages. Emoji-minimal (one per top-level section only). Emoji-expressive (every page has one, from a consistent thematic set). No icons (clean, text-forward). Or Notion's custom icon set with consistent style. Apply the system. Don't pick icons by feel.

---

## 4. The Nesting Abyss

**What it looks like:** Pages nested 5, 6, 7 levels deep. To find anything, you navigate Home → Department → Team → Project → Phase → Task → Subtask. New pages get created inside the closest relevant parent, which gets closer to the bottom of the tree every week.

**Why it happens:** Nesting feels like organizing. Putting a sub-topic inside its parent page is intuitive. The problem compounds invisibly — each nesting decision makes sense in isolation; the result is a workspace where everything is buried.

**What craft looks like:** Use databases instead of nesting. A flat database with a "Project" relation and a "Phase" select replaces 3 levels of page nesting — and makes the data queryable. Impose a depth limit (3 levels for teams, 4 for personal) and stick to it. When you want to create a sub-page, ask first: should this be a database row instead?

---

## 5. The Template Dump Home Page

**What it looks like:** The home page contains every linked database in the workspace. All projects, all tasks, all documents, all meeting notes — surfaced simultaneously. It's comprehensive and overwhelming. People stop using the home page as a starting point and go directly to what they remember.

**Why it happens:** "I want to see everything from one place." The home page becomes a control panel with too many controls. Each linked database was added because it seemed useful. The cumulative result is unusable.

**What craft looks like:** The home page shows the 1-3 things people do most, not everything that exists. An engineering lead needs to see blocked tasks and active projects — not all tasks and all projects. Curate the home page around the primary question. Surface the data relevant to today's work. Everything else is one click away via the sidebar.

---

## 6. Ghost Properties

**What it looks like:** The schema has a "Stakeholder," "Budget," and "Risk Level" property that are empty for 80%+ of rows. They were added for a specific project or a one-time process. They never got removed. They take up columns in every view.

**Why it happens:** Properties are easier to add than to remove. Removing feels permanent and might lose data (even if the data is all empty). So they accumulate.

**What craft looks like:** Audit database schemas when setting up or redesigning a workspace. Any property empty for most rows is either misplaced (should it be on the page itself, not the property?) or unnecessary (delete it). A quarterly audit catches accumulation before it becomes permanent.

---

## 7. Decorative Callouts

**What it looks like:** Callout blocks used to make a page look more designed. Green callout for "Introduction." Blue callout with a 💡 icon containing text that could be a paragraph. Yellow callout at the top of every page with the page's description. Visual variety through callout colors, not through meaning.

**Why it happens:** Callouts make pages look more structured and polished. They break up text visually. They're easy to add. The result is pages where the visual structure signals importance that isn't there.

**What craft looks like:** Callouts should signal meaning: warnings ("⚠️ This doc is outdated"), tips ("💡 Shortcut: use the template"), decisions ("✅ Decided: we're shipping this approach"). If removing a callout loses no meaning, remove it. Use heading hierarchy and whitespace instead. Reserve callout color for status (red = danger, yellow = caution, green = good) and apply it consistently.

---

## 8. The Un-Navigable Wiki

**What it looks like:** Documentation that can only be found by someone who knows where it is. Pages nested in non-obvious places. No consistent taxonomy. "Where do we keep the onboarding docs?" requires asking someone.

**Why it happens:** Wikis grow organically. Each page is added somewhere reasonable to whoever added it. Without a structural convention, pages accumulate in personal logic that doesn't generalize. New pages get added near similar content, which may or may not be where someone else would look.

**What craft looks like:** Every document lives in a database with a Category property. One gallery or table view is the front door — browsable by category. The structure is explicit, not implicit. Someone who has never opened the workspace can browse to what they need. Search handles "I know exactly what I want." The gallery handles "I'm looking for something in this area."
