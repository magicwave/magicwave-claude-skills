---
name: capture-memory
description: Use when saving durable knowledge to Aya Strategic Memory — triggered by "save this to Aya memory", "that's a strategic memory", "capture this convention", or when proposing Aya-grade knowledge via Layer 2 behavioral instruction
---

# Capture Memory

Save durable, system-level knowledge to Aya Strategic Memory (`aya-kb/memory/`). Strategic Memory is curated knowledge that shapes future behavior — not ephemeral status or task tracking.

## Scope — What Belongs Here

| Yes — Strategic Memory | No — Goes Elsewhere |
|------------------------|---------------------|
| Architecture decisions and rationale | Feature ideas → `aya-docs/ideas/` |
| Workflow conventions | Activity observations → aya-activities captures |
| Cross-component learnings | Implementation status → session extracts / auto-memory |
| User preferences affecting system design | Priority orderings → Claude auto-memory (changes frequently) |
| Communication patterns | Temporary project state → Claude auto-memory |
| Durable "how we do things" knowledge | Bug reports → Linear |

If the knowledge doesn't fit Strategic Memory, tell the user where it belongs and offer to route it there.

## Capture Flow

### Step 1: Draft the entry

Draft a memory entry with this structure:

**Frontmatter:**
```yaml
---
type: memory-entry
date: <today's date>
access: internal
domain: <workflow | architecture | communication | planning>
source: <manual | session-derived>
model: <primary authoring model or human>
created_with: <harness + version, optional/best-effort>
reviewed_with: []
collaborators: []
tags: [relevant, tags]
entities: [Named-Entity, Another-Entity]
---
```

`model` must be a scalar string naming the primary authoring model. Omit `created_with` if the harness is unavailable or the doc is human-authored. Use `reviewed_with` and/or `collaborators` for multi-model or human review; do not make `model` a YAML array.

**Body:** A concise statement of the learning, preference, or convention. Then a `**Context:**` line grounding it in the specific situation where it was captured.

**Filename:** `<domain>-<descriptive-slug>.md` — e.g., `architecture-icloud-last-writer-wins.md`

### Step 2: Dedup check

Before writing, search for existing entries that cover the same ground:

```bash
cd /Users/eric/Programming/Projects/InProgress/Aya/aya-kb
pnpm query list memory-entry
pnpm query search "<key terms from the proposed entry>"
```

If a related entry exists:
- **Same topic, needs updating** → propose updating the existing file (same filename, updated content and date)
- **Related but distinct** → proceed with new entry
- **Duplicate** → inform the user, skip writing

### Step 3: Present for confirmation

Show the user the complete entry (frontmatter + body + filename). Wait for explicit approval before writing. Never write without confirmation.

### Step 4: Write and index

After user confirms:

```bash
# Write the file
# (use the Write tool to create aya-kb/memory/<filename>)

# Rebuild index to make it immediately queryable
cd /Users/eric/Programming/Projects/InProgress/Aya/aya-kb && pnpm index
```

### Step 5: Confirm

Report: "Saved to `aya-kb/memory/<filename>` and indexed. Queryable via `/kb-search`."

## Domain Guide

| Domain | Use for |
|--------|---------|
| `workflow` | How we work — PR conventions, testing patterns, session habits, tool usage |
| `architecture` | System design — component boundaries, data flow, constraints, trade-offs |
| `communication` | Interaction patterns — multi-model brainstorming, response style, collaboration |
| `planning` | Planning approach — prioritization, initiative sequencing, decision frameworks |

## Important

- **Always confirm before writing.** Strategic Memory is curated, not automatic.
- **Keep entries concise.** One learning per entry. If you're writing more than a few paragraphs, it's probably a doc, not a memory.
- **Context line is required.** Ground every entry in when/why it was captured.
- **Claude auto-memory continues independently.** This is alongside, not replacing. Write to both when appropriate.
