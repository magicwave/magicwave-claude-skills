# magicwave-claude-skills

Claude Code skills for Apple development, calendar integration, and more.

## Installation

Clone into your Claude Code skills directory:

```bash
git clone git@github.com:magicwave/magicwave-claude-skills.git ~/.claude/skills
```

Or cherry-pick individual skills by copying their directories into `~/.claude/skills/`.

## Skills

| Skill | Description | Dependencies |
|-------|-------------|--------------|
| [apple-calendar-mcp](apple-calendar-mcp/) | Apple Calendar & Reminders via EventKit MCP server — includes CLI workaround for Claude Code schema truncation | [mcp-server-apple-events](https://github.com/fradser/mcp-server-apple-events) v1.3.0+ |
| [apple-docs](apple-docs/) | Apple developer documentation lookup via Context7 | [Context7 MCP server](https://github.com/upstash/context7) |
| [invoicing](invoicing/) | Consulting invoices from structured activity data with registry and HIL checks | OB/Aya activities + invoicing repo |
| [storekit-testing](storekit-testing/) | StoreKit 2 testing — unit tests, sandbox/TestFlight checklists, App Store Connect validation | None |

## Dependencies

### apple-calendar-mcp

Requires [mcp-server-apple-events](https://github.com/fradser/mcp-server-apple-events) installed and configured as an MCP server. The skill also documents direct CLI usage of the `EventKitCLI` binary for features that Claude Code's schema truncation prevents accessing via MCP tools (alarms, recurrence, structured locations). See [claude-code#31302](https://github.com/anthropics/claude-code/issues/31302).

### apple-docs

Requires a [Context7](https://github.com/upstash/context7) MCP server configured with the tool name prefix `mcp__MCP_DOCKER__`. The skill uses `get-library-docs` and `resolve-library-id` to query Apple's developer documentation.

## License

MIT
