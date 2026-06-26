---
name: kb-pipeline
description: Use when refreshing the Aya Knowledge Base — archiving new Claude Code and Codex sessions, extracting append-aware markdown transcripts, enriching with LLM metadata, rebuilding the SQLite index, and reporting pipeline issues. Triggered by "update the KB", "refresh the knowledge base", "archive new sessions", or before KB searches when sessions may be stale
---

# KB Pipeline

Run the full Aya Knowledge Base refresh: archive raw Claude Code and Codex sessions, extract append-aware markdown transcripts, enrich with LLM metadata, rebuild the index, and print a consolidated run report.

## Quick Run

```bash
cd /Users/eric/Programming/Projects/InProgress/Aya/aya-kb
bash scripts/archive-sessions.sh && pnpm extract && pnpm enrich && pnpm index && pnpm report
```

## Individual Stages

| Stage | Command | What it does |
|-------|---------|-------------|
| Archive | `bash scripts/archive-sessions.sh` | Copy new or updated Claude Code and eligible Codex session JSONL to `raw/` |
| Extract | `pnpm extract` | Transform Claude and Codex raw JSONL into append-aware markdown extracts/transcripts with frontmatter |
| Enrich | `pnpm enrich` | Add LLM-generated tags, entities, access classification (sessions + aya-docs context files) |
| Index | `pnpm index` | Rebuild SQLite + FTS5 from all KB markdown files |
| Report | `pnpm report` | Read per-stage `.kb-runs/` artifacts; print + persist the consolidated end-of-run report (`--verbose` lists touched paths; `--strict` exits non-zero on error-severity issues) |
| No-frontmatter audit | `pnpm audit:no-frontmatter` | Print markdown files under context roots that intentionally opted out by omitting frontmatter |

All stages are incremental and idempotent:
- Archive skips already-copied unchanged files
- Extract skips unchanged sessions in `processed.json` manifest
- Enrich skips sessions in `enriched.json` manifest; skips context docs in `enriched-context.json` manifest (re-enriches on content change)
- Index does a full rebuild (drop + recreate from source files)
- Report reads the latest `.kb-runs/<stage>.json` artifacts each stage wrote and overwrites `.kb-runs/report.json` (all gitignored)

## Session Source Notes

- Claude Code raw sessions archive under `raw/sessions/claude-code/<project>/`.
- Codex raw sessions archive under `raw/sessions/codex/<project>/`.
- Codex markdown transcripts use `type: codex-session-transcript`.
- Claude and Codex extraction is append-aware: if a resumed raw log's fingerprint advances, the existing transcript is rewritten and stale session enrichment is invalidated.
- Enrichment renames both Claude and Codex session extracts to descriptive slug filenames; stable source identity remains in frontmatter and `processed.json`.
- The archive intentionally skips projectless Codex sessions unless Eric explicitly opts in.
- A first-backfill guard can pause large newly eligible archive sets. Surface the guard list to Eric instead of treating the run as complete.

## Frontmatter And Reports

- No frontmatter means intentional opt-out; use `pnpm audit:no-frontmatter` for advisory visibility.
- Malformed frontmatter or missing required `type`/`date` appears in `pnpm report`.
- Missing or non-scalar `model` is a non-blocking provenance warning; the doc still indexes.
- `model` is a scalar primary authoring model. Use `reviewed_with` or `collaborators` for multi-model work.

## After Running

`pnpm report` prints the consolidated report. **Always surface it to the user.** If it shows any **error**-severity issues (malformed/unparseable frontmatter, `unknown` rejections, or enrichment failures), do not treat the run as complete until Eric has seen the report and decided how to proceed. Warning-only provenance issues do not make `pnpm report --strict` fail. A clean run ends with `✓ Pipeline complete — … no warnings or errors.`

## When to Run

- Before KB searches if new sessions exist since last run
- After a working session to capture it in the KB
- Periodically to keep the index current
