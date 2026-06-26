---
name: kb-search
description: Use when searching the Aya Knowledge Base for session history, development context, or past decisions — triggered by questions like "when did we discuss X", "find sessions about Y", "what did we decide about Z"
---

# KB Search

Search the Aya Knowledge Base — 82 indexed items spanning Claude Code session extracts (61) and system documentation (21), with full-text search, tag/entity filtering, and related-item discovery.

## Behavior Guide

Match your response to what the user is asking for:

**"Find sessions about X" / "What sessions mention Y"** — Search and report. Run the query, present results as a list with dates and slugs. Let the user decide what to dig into.

**"When did we discuss X?" / "What did we decide about Y?" / "Summarize the Z discussion"** — Search and summarize. Run the query, read the top 1-3 results, and answer the user's question from the content. Session extracts include thinking blocks, so decision reasoning is preserved.

**"What relates to X?" / "What else touches Y?"** — Search and relate. After the initial search, use `related` on the top result to find items sharing tags or entities.

**"Show me everything tagged X"** — Filtered listing. Use `list` with `--tag`.

When in doubt, default to search-and-report — present what you find and let the user guide the depth.

## Quick Reference

All commands run from `/Users/eric/Programming/Projects/InProgress/Aya/aya-kb`:

```bash
# Full-text search (FTS5, ranked by relevance)
pnpm query search "normalization"
pnpm query search "bridge"

# List by type
pnpm query list session-extract
pnpm query list context-doc

# Filter by tag
pnpm query list session-extract --tag architecture
pnpm query list context-doc --tag vision

# Filter by date range
pnpm query list session-extract --after 2026-03-01
pnpm query list session-extract --after 2026-03-01 --before 2026-03-15

# Filter by access level (tiered: career returns career + blog + public)
pnpm query list session-extract --access career

# Get a specific item by path
pnpm query get extracts/sessions/2026-03-18-aya-akb-architecture-design-brainstorm.md

# Find related items (shared tags/entities)
pnpm query related extracts/sessions/2026-03-18-aya-akb-architecture-design-brainstorm.md

# Index statistics
pnpm query stats
```

## Direct SQLite Access

For ad hoc queries beyond the CLI:

```bash
sqlite3 /Users/eric/Programming/Projects/InProgress/Aya/aya-kb/index/aya-kb.sqlite
```

```sql
-- Recent sessions
SELECT date, path FROM items WHERE type='session-extract' ORDER BY date DESC LIMIT 10;

-- Find by tag
SELECT i.date, i.path FROM items i JOIN tags t ON t.item_id=i.id WHERE t.tag='brainstorming';

-- Most common tags
SELECT tag, COUNT(*) as c FROM tags GROUP BY tag ORDER BY c DESC LIMIT 20;

-- Most common entities
SELECT entity, COUNT(*) as c FROM entities GROUP BY entity ORDER BY c DESC LIMIT 20;

-- Sessions with a specific access level
SELECT date, path FROM items WHERE access='career' ORDER BY date DESC;

-- Cross-reference: sessions and docs sharing a tag
SELECT i.type, i.date, i.path FROM items i
JOIN tags t ON t.item_id=i.id WHERE t.tag='architecture' ORDER BY i.date DESC;
```

## What's In the Index

| Type | Count | Description |
|------|-------|-------------|
| `session-extract` | 61 | Claude Code sessions (Feb 20 – Mar 19, 2026), enriched with LLM-generated tags, entities, slugs, and access classification |
| `context-doc` | 21 | aya-docs files: architecture specs, plans, handoffs, research, memoir |

**Enrichment metadata on session extracts:**
- **Tags** (401 total) — topic-level labels like `architecture`, `brainstorming`, `normalization`, `storekit`
- **Entities** (694 total) — named references like `bridge-core`, `SQLite`, `Linear`, `AiACapture`
- **Access levels** — `internal` (most), `career` (design/architecture sessions), `blog` (memoir), `public` (none yet)
- **Slugs** — human-readable filenames replacing UUIDs (e.g., `2026-03-18-aya-akb-architecture-design-brainstorm.md`)

## Important Notes

- **FTS5 tokenizes on hyphens** — search `bridge` not `bridge-core`, search `knowledge` not `knowledge-base`
- **Index is derived** — rebuildable anytime via `pnpm index` from source files with frontmatter
- **Keeping current** — run `/kb-pipeline` to archive new sessions, extract, enrich, and re-index
- **Extracts include thinking blocks** — decision reasoning and judgment are preserved, not just the conversation surface

## Current Limitations

- No vector/semantic search (Tier 3, deferred) — queries are keyword-based via FTS5
- No chronicle entries yet (curated narrative synthesis from extracts — separate design)
- No strategic memory entries yet (learnings, preferences — separate from Claude auto-memory)
- One session extract (`2026-03-01-aia-linear-workflow-design-brainstorm.md`) was manually enriched due to content that triggered agentic behavior in the enrichment LLM
