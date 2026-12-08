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
- **Work**: anything related to income or career — contracting/consulting, software development, Aya development, job search, career prep blocks, meetings, tech events
- **Family**: shared with Debra. Seldom used; for vacation scheduling and anything to agree on and see jointly
- **Mens Group**: EXCLUSIVELY mens group meetings. PUBLIC/SHARED calendar. NEVER place non-group events here
- **US Holidays, Birthdays**: system calendars, read-only

### Alert conventions (Eric, 2026-10-26)

- Default: one alert **1 h before** (`{"relativeOffset": -3600}`)
- Meetings: **2 h + 15 min** (`-7200`, `-900`)
- Prep-dependent or important events: **1 day + 1 h** (`-86400`, `-3600`)
- All-day events: a day-before alert via `absoluteDate` (e.g. 9:00 the previous morning) when a reminder is wanted
- Alarms need the EventKitCLI path (the MCP tool schemas hide `alarms`); always confirm the created event by reading it back

### Version status (checked 2026-10-26)

- Local: **1.3.0** (HEAD a441340, 2026-02-28; binary built 2026-03-05). Upstream: **v1.6.2** (2026-10-23), 225 commits ahead.
- Alarm, recurrence, structured-location and availability support confirmed present in the local CLI.
- **2026-11-03:** local checkout moved to branch `aya-occurrence-date` (pin + two Aya commits): `--occurrenceDate` on `update-event`/`delete-event`, 30 s CLI spawn timeout (`EVENTKIT_CLI_TIMEOUT_MS`), emoji accepted in text fields, `MAX_NOTE_LENGTH` 20000. Upstream 1.6.x turned out to be still EventKit (vendored `event` CLI; CalDAV only excepts occurrences on delete), so migrating gains nothing for cloud hosting; see `aya-calendar-bridge/docs/architecture/calendar-foundation-eventkit-vs-caldav_2026-11-02.md`.
- **Hold on 1.3.0 for now.** Upstream 1.6.x replaced the Swift `EventKitCLI` with a vendored `event` CLI; per its README, all-day toggles, calendar recurrence rules, structured locations and cross-calendar moves are **not writable** there (calendar alarms, URLs and availability still are). 1.6.0 added per-write confirmation via MCP form elicitation (opt-in since 1.6.1) and record provenance; reads gained attendees, read-by-id and ISO timestamps. The local 1.3.0 is the more capable writer. If updating later: fork to keep the Swift CLI, re-verify this file's actions and parameters against the new source, then smoke-test (read-calendars; create-event with two alarms; delete-event).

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
| `--span` | string | `this-event` or `future-events` for recurring; without `--occurrenceDate`, `this-event` addresses the series start |
| `--occurrenceDate` | string | Update/delete one occurrence of a recurring series: its start exactly as read-events returns `occurrenceDate` (e.g. `2026-11-11T09:00:00-08:00`). Not combinable with `--span`. Fails without changes on zero or several matches |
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
