---
name: apple-calendar-mcp
description: Use when creating, updating, or reading Apple Calendar events or Reminders via the apple-events MCP server, especially when needing alarms, recurrence, structured locations, or availability settings
---

# Apple Calendar MCP

## Overview

The apple-events MCP server (fradser/mcp-server-apple-events) provides calendar and reminder management. Claude Code truncates its tool schemas, hiding parameters like `alarms`, `recurrence`, and `structuredLocation`. For features needing those parameters, **use the EventKitCLI binary directly via Bash**.

## When to Use Bash vs MCP Tool

- **MCP tools** (`calendar_events`, `calendar_calendars`): simple reads, creates without alarms/recurrence, deletes
- **Bash + EventKitCLI**: any operation needing alarms, clearAlarms, recurrence, structuredLocation, availability, or span

## Calendar Conventions

- **Default calendar**: Personal (use unless another is specified)
- **Work**: career activities — meetings, tech events, workshops, live coding
- **Family**: shared with Debra (Google Calendar). Rare use; for her visibility/alerts
- **Mens Group**: EXCLUSIVELY mens group meetings. PUBLIC/SHARED calendar. NEVER place non-group events here
- **US Holidays, Birthdays**: system calendars, read-only

## EventKitCLI Reference

**Binary**: `~/Programming/repos/mcp-server-apple-events/bin/EventKitCLI`
**Source repo**: `~/Programming/repos/mcp-server-apple-events` (v1.3.0)

### Actions

| Action | Required Args |
|--------|--------------|
| `read-calendars` | (none) |
| `read-events` | `--startDate`, `--endDate` |
| `create-event` | `--title`, `--startDate`, `--endDate` |
| `update-event` | `--id` |
| `delete-event` | `--id` |

### Key Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `--targetCalendar` | string | Calendar name for create/update |
| `--filterCalendar` | string | Filter reads by calendar name |
| `--alarms` | JSON string | Array of alarm objects |
| `--clearAlarms` | flag | Remove all alarms (update only) |
| `--location` | string | Location text or URL |
| `--structuredLocation` | JSON string | `{"title","latitude","longitude","radius"}` |
| `--availability` | string | `busy`, `free`, `tentative`, `unavailable` |
| `--recurrenceRules` | JSON string | Array of recurrence rule objects |
| `--clearRecurrence` | flag | Remove recurrence (update only) |
| `--span` | string | `this-event` or `future-events` for recurring |
| `--note` | string | Event notes |
| `--url` | string | Associated URL |
| `--isAllDay` | flag | All-day event |

### Alarm Object Format

Each alarm in the `--alarms` JSON array must specify exactly ONE of:
- `relativeOffset`: seconds before start (negative). `-7200` = 2h, `-1800` = 30m, `-900` = 15m
- `absoluteDate`: date string for exact trigger time
- `locationTrigger`: `{"title","latitude","longitude","radius","proximity":"enter"|"leave"}`

### Examples

```bash
CLI=~/Programming/repos/mcp-server-apple-events/bin/EventKitCLI

# Create event with two alarms
$CLI --action create-event --title "Meeting" \
  --startDate "2026-03-06 11:00:00" --endDate "2026-03-06 12:00:00" \
  --targetCalendar "Work" \
  --alarms '[{"relativeOffset": -7200}, {"relativeOffset": -900}]'

# Clear all alarms from an event
$CLI --action update-event --id "EVENT_ID" --clearAlarms true

# Update single occurrence of recurring event
$CLI --action update-event --id "EVENT_ID" --title "New title" --span "this-event"

# Read events on a specific calendar
$CLI --action read-events --startDate "2026-03-01" --endDate "2026-03-31" \
  --filterCalendar "Work"
```

## Updating

To pull the latest upstream changes and rebuild:

```bash
cd ~/Programming/repos/mcp-server-apple-events && git pull && npm install && npm run build
```

This rebuilds both the TypeScript MCP server and the Swift EventKitCLI binary. The MCP server will pick up changes on next restart (new Claude Code session).
