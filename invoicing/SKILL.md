---
name: invoicing
description: Use when generating, auditing, or validating consulting invoices from structured activity data, especially when deriving billable time from OB/Aya activities, producing invoice PDFs or worksheets, updating an invoice registry, handling stragglers/write-offs, or formalizing a human-in-the-loop billing workflow.
---

# Invoicing

## Core Rule

Derive billing from source activity data, not from handoff totals. Handoffs, prior plans, and draft
worksheets are evidence to audit, not authority.

## First Moves

1. Locate the invoicing repo and read its canonical docs first:
   - `docs/user-guide.md` when present;
   - `docs/conventions.md`;
   - `docs/invoice-registry.yaml`;
   - the relevant `docs/clients/<client>.yaml`.
2. Treat `docs/superpowers/` plans, specs, and handoffs as historical unless a current user says
   otherwise.
3. Confirm invoice number, issue date, client, service period, billing rate, and output paths before
   rendering final artifacts.
4. Inspect git status before edits. Never stage generated invoice artifacts, local tool config, or
   scratch files.

## Activity Derivation

Build the billable set from a cold start:

- Query both configured client facets and billable category/subcategory paths. For Art Authority,
  the discovered rule was facet union category; category-only search missed work.
- Use the activity API's current timestamp semantics. If the repo convention says returned
  timestamps are already local, do not re-convert from UTC.
- Sweep non-work categories for client facet hits so misfiled work is surfaced.
- Sweep prior periods for billable client work whose service date is not already in any registry
  `billed_dates`.
- Cross-check prior invoices when a prior-period candidate might already have been billed under a
  wrong date or different description.

## Human Gates

Pause for explicit human direction before billing ambiguous rows:

- prior-period stragglers: include, fold, or write off;
- cross-client/reserved-client work;
- finance/admin invoicing work;
- rows whose description/hours correlate to already-billed work under a different printed date;
- any change that would update `docs/invoice-registry.yaml`.

Daily markdown logs are a review surface, not the source of billable minutes. When generated logs
contain invoice descriptions, prefer canonical `invoice(kind):` text. A checked
`- [x] llm_invoice(kind):` may approve the proposal when canonical text is blank; unchecked LLM
proposals must not flow into the invoice.

## Artifact Workflow

1. Create reviewed records under `tmp/`.
2. Generate or update daily markdown review logs if the workflow uses them.
3. Extract approved descriptions.
4. Assemble invoice JSON.
5. Generate worksheet if the client uses one.
6. Render PDF.
7. Verify before issuance:
   - invoice number and issue date;
   - client identity and attention line;
   - line count, totals, rate math, and section labels;
   - PDF text via `pdftotext`;
   - worksheet read-back when present;
   - registry invariants and next available number;
   - leak check: no tracked artifacts or credentials.
8. Update and commit the registry only after approval.

## Repo Hygiene

Generated files normally belong under `tmp/` or `output/` and must stay ignored. Local MCP/tool
configuration such as `.codex/` may contain credentials and must stay untracked.

Before finalizing, run the repo's tests and fixture checks when present. In the current MagicWave
invoicing repo, that means:

```bash
python3 -m pytest tests -v
scripts/check-fixture.sh
```

Also inspect:

```bash
git status --short
git diff --name-only main..HEAD
```

No generated PDF, spreadsheet, scratch JSON, Obsidian daily log, or local credential file should be
tracked. Treat any such file in `git diff --name-only` as a leak to fix before finalizing.

## Skill Validation

For the next validation run, use a small reserved invoice such as Halterman #202565. Record where the
skill was clear, where it was underspecified, and whether any repo script still has hardcoded
client/date defaults that should become parameters.
