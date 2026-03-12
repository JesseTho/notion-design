# notion-design

A Claude Code plugin that applies interface-design's craft philosophy to Notion workspace design.

Requires the [Notion plugin](https://github.com/makenotion/claude-code-notion-plugin) to be installed for MCP tools.

## What it does

Guides you through designing Notion dashboards and knowledge bases with craft — intent-first exploration, domain-specific decisions, and anti-default discipline — then builds them directly in your workspace via Notion MCP tools.

**Scope:** Dashboards, home pages, and knowledge bases. Not for managing rows, writing content, or building web interfaces.

## Commands

- `/notion-design:init` — Design a new workspace from intent through build
- `/notion-design:critique` — Critique an existing workspace for generic defaults
- `/notion-design:audit` — Check a workspace against saved design decisions
- `/notion-design:status` — Show current workspace design state

## Persistence

Design decisions are saved to `.notion-design/system.md` in your working directory and applied automatically in future sessions.
