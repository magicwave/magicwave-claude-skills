---
name: linear-export
description: Use when asked to back up, export, or snapshot Linear data — runs standalone script that exports all issues, projects, and labels to a dated JSON file
---

# Linear Export / Backup

## Overview

Export all Linear workspace data to a local JSON backup using the `linear-export` script.

## When to Use

- User asks to "backup linear", "export linear", "snapshot linear", or similar

## Process

Run the script:

```bash
linear-export
```

Or if the alias isn't set:

```bash
LINEAR_API_KEY="$LINEAR_API_KEY" /Users/eric/Programming/Projects/InProgress/AiACapture/scripts/linear-export
```

Report the output summary to the user.

## Details

- Backup location: `~/Documents/Backups/Linear/linear-backup_YY-MM-dd.json`
- Numeric increment for same-day duplicates
- Fetches: teams, all issues (paginated), projects, labels
- Uses Linear GraphQL API directly (no MCP, no context token cost)
- Requires `LINEAR_API_KEY` environment variable
