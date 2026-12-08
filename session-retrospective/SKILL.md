---
name: session-retrospective
description: Use at the conclusion of any substantive session — triggered by session wrap-up, before merging/PR, or explicitly via "/session-retrospective". Captures structured retrospective for the Aya Knowledge Base.
---

# Session Retrospective

Capture a structured retrospective at the end of a substantive work session. This feeds the AKB knowledge pipeline — retrospectives are indexed and queryable, making learnings discoverable across sessions.

**Announce at start:** "Capturing session retrospective before wrapping up."

## When to Invoke

- Before using `finishing-a-development-branch` (merge, PR, discard)
- At the end of brainstorming sessions (after design doc is written)
- At the end of investigation or debugging sessions
- When the user says "let's wrap up" or "we're done"
- Explicitly via `/session-retrospective`

## The Retrospective

Draft a markdown file with this structure:

### Frontmatter

```yaml
---
type: session-retrospective
date: <today's date>
access: internal
project: <component worked on — aya-kb, aia, aya-docs, aya, etc.>
session_type: <implementation | brainstorming | investigation | debugging | design | maintenance>
model: <primary authoring model or human>
created_with: <harness + version, optional/best-effort>
reviewed_with: []
collaborators: []
tags: [relevant, topic, tags]
entities: [Named-Entity, Component]
---
```

`model` must be a scalar string naming the primary authoring model. Omit `created_with` if the harness is unavailable or the doc is human-authored. Use `reviewed_with` and/or `collaborators` for multi-model or human review; do not make `model` a YAML array.

### Body Template

```markdown
# Session Retrospective — <brief title>

**Date:** <date>
**Duration:** <approximate — from first to last substantive message>
**Purpose:** <1-2 sentences: what was this session trying to accomplish?>

## Outcomes

<Bulleted list of what was accomplished. Be specific — file paths, commit counts, test results.>

## Key Decisions

<Decisions made during this session and their rationale. Include alternatives considered and why they were rejected.>

## Learnings

<What was discovered, understood, or clarified that wasn't known before. These are Strategic Memory candidates.>

## Mistakes / Course Corrections

<Wrong turns, bad assumptions, things that had to be redone. These are especially valuable for future sessions.>

## Open Questions

<Unresolved questions, deferred decisions, things that need investigation.>

## Next Steps

<What should the next session pick up? What's blocked on what?>
```

### Filename

`<date>-<project>-<brief-slug>.md` — e.g., `2026-03-21-aya-kb-strategic-memory-design.md`

### Location

Write to: `/Users/eric/Programming/Projects/InProgress/Aya/aya-kb/retrospectives/`

## After Writing

1. **Present to user for review.** The user may want to add, correct, or remove items.
2. **After approval**, consider if any Learnings or Key Decisions warrant Strategic Memory entries. If so, propose them via `/capture-memory`.
3. **Touch the Aya-dev published face** at `aya-docs/plane/faces/aya-dev.md`. Writing a retrospective is the face's primary update event (its update protocol, event 1). Re-stamp only the streams this session actually changed — at minimum the **Active workstreams** row and any attention-set item or edge whose gate state the session moved; add a new attention item if the session opened a workstream the face does not know about. Update the `Face updated` line and TTL. Never re-stamp a stream you did not sweep (silent staleness is the founding crime, ledger D5a). If the face has expired (past its TTL), say so in the retrospective's Mistakes section — the expiry is a standing confession, not a trigger. The face sat untouched from 2026-07-08 to 2026-11-03 because no session remembered this step; this step exists so that does not recur.
4. **Do not run `pnpm index` yet** — retrospectives and the face will be picked up on the next pipeline run.

## Quality Standards

- **Be honest about mistakes.** The point is to learn, not to look good.
- **Be specific.** "Fixed a bug" is useless. "Fixed NOT NULL constraint failure in indexer caused by config file with YAML-like frontmatter but no `type` field" is valuable.
- **Include rationale for decisions.** "We chose X" is less useful than "We chose X because Y, and rejected Z because W."
- **Flag Strategic Memory candidates.** If a learning is durable and system-level, explicitly note it as a Strategic Memory candidate in the Learnings section.
- **Keep it concise.** A retrospective should take 2-3 minutes to read, not 20.
