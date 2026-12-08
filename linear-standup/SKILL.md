---
name: linear-standup
description: Use for daily standup / task review — triggered by "/standup", "morning standup", "let's do standup", "daily review", or "what should I work on today". Generates a focused daily report from Linear and loads session context for task management
---

# Linear Standup — Daily Focus Report

Generate a focused daily task report from Linear, then load it as session context for the rest of the conversation.

## Prerequisites

The `linear-workflow` skill contains the behavioral contract for all Linear interactions. If it hasn't been loaded this session, load it now — its principles (especially Approval Before Mutation and Human-Readable Output) apply to everything that follows standup.

## Step 1: Query Linear

Use the Linear MCP tools to fetch current state:

1. **`list_issues`** for each active team (Eric, Partners) — include all statuses
2. **`list_projects`** — for project context and grouping

Scope to active teams only (see linear-workflow Principle 8).

## Step 2: Generate the Daily Focus Report

Format the report with these sections:

### Today's Focus (3-5 items)
The most actionable items right now. Order by:
1. **Overdue** — past due date
2. **Due today**
3. **High-priority in-progress** — actively being worked
4. **Stale in-progress** — in-progress with no update for 3+ days (use judgment: "research X" at 5 days is normal, "reply to email" at 3 days is stale)
5. **Next up** — highest priority ready-to-start items

Each item format:
```
- [ERIC-42] Task title — Status — why it's here ("due today", "in-progress 5 days", "overdue by 2 days")
```

### In Progress
All in-progress items, grouped by project. Include how long they've been in-progress.

### Blocked / Needs Attention
Items with blockers, stale status, or missing context. Explain what looks off.

### Recently Completed
Items completed in the last 24 hours, or since start of business day (whichever surfaces more useful info). On Monday mornings, show items completed this past week.

### Upcoming (Next 7 Days)
Items with due dates in the coming week, ordered by due date.

## Step 3: Ask Follow-Up Questions

Ask **1-2 focused questions** based on what the report surfaces. These should be genuinely useful, not mechanical threshold alerts.

Good questions:
- "ERIC-38 has been in-progress 5 days with no sub-tasks — still active or should we break it down?"
- "Project X has 3 things due this week but nothing started — want to pull one into today's focus?"
- "You completed 4 tasks in aya-activities yesterday but the NAS backup project hasn't moved — intentional?"

Bad questions (avoid):
- "ERIC-38 has been in-progress for more than 3 days" (just flagging a number)
- "Do you want to update any statuses?" (too generic)

Think about **why** something looks off, not just **that** it looks off.

## Step 4: Load Session Context

After generating the report, treat everything in it as **session context** for the remainder of this conversation. This means:

- "That blocked task" → you know which one
- "The thing due tomorrow" → you can resolve it
- If the user asks to decompose, update, or discuss any task mentioned in the report, you have full context
- Proactive Linear suggestions are now **enabled** for this session (per Principle 7)

## Important

- This skill is **read-only**. Do not mutate anything in Linear during standup.
- If the user wants to act on something surfaced in the report, switch to the appropriate interaction pattern (decomposition, quick update) following the behavioral contract.
- The report should feel like a **briefing from a thoughtful colleague**, not a database dump.
