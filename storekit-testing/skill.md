---
name: storekit-testing
description: Use when writing or planning StoreKit 2 tests — SKTestSession unit tests, sandbox/TestFlight manual testing checklists, App Store Connect pre-submission validation, for both non-consumable and subscription product types
---

# StoreKit 2 Testing

## Overview

Workflow-oriented skill for testing StoreKit 2 features across three tiers of increasing realism. Covers both **non-consumable** (room IAP) and **auto-renewable subscription** (membership) product types.

Complements the `apple-docs` skill (API lookup) with structured testing recipes, checklists, and code templates.

## When to Use

- Setting up a `.storekit` configuration file for local testing
- Writing `SKTestSession`-based unit tests for purchase flows
- Planning TestFlight / sandbox manual test passes
- Preparing App Store Connect product configuration for submission
- Debugging a purchase test failure or flaky test
- Verifying entitlement logic across product types (subscription + non-consumable)
- Adding new products to an existing StoreKit test configuration

## Testing Tiers

| Tier | Environment | Automation | Files |
|------|-------------|------------|-------|
| **1 — Xcode** | `SKTestSession` + `.storekit` config | Fully automated (XCTest / Swift Testing) | [tier1-xcode.md](tier1-xcode.md) |
| **2 — Sandbox** | TestFlight + sandbox Apple ID | Manual with structured checklist | [tier2-sandbox.md](tier2-sandbox.md) |
| **3 — App Store Connect** | Production / pre-submission | Manual verification | [tier3-asc.md](tier3-asc.md) |

### Tier Selection Guide

| Question | Go to |
|----------|-------|
| Writing automated tests for purchase logic? | Tier 1 |
| Testing on a real device with sandbox Apple ID? | Tier 2 |
| Verifying ASC product setup before App Review? | Tier 3 |
| Debugging a test failure in CI? | Tier 1 |
| Checking restore behavior across devices? | Tier 2 |
| First time adding products to `.storekit` config? | Tier 1 (setup section) |

## Project Context

### Codebase Locations

| Item | Path (relative to museum codebase root) |
|------|----------------------------------------|
| AppStoreService | `Code/Store/AppStoreService.swift` |
| XcodeSK config | `Code/Store/XcodeSK.storekit` |
| SandboxSK config | `Code/Store/SandboxSK.storekit` |
| Unit test target | `UnitTests/` |
| Architecture doc | `../Resources/aa-room-iap/ARCHITECTURE.md` (workspace level) |

### Two Config Files — Different Purposes

| | XcodeSK.storekit | SandboxSK.storekit |
|---|---|---|
| Purpose | Tier 1 — local deterministic testing | Tier 2 — real sandbox server testing |
| Connected to ASC | No (synthetic IDs) | Yes (syncs from App Store Connect) |
| Used by | `SKTestSession`, scheme Run config | TestFlight builds, sandbox Apple ID |
| Edit manually | Yes — add test products here first | No — syncs automatically from ASC |

### Product Types in Scope

| Type | Product IDs | Status |
|------|-------------|--------|
| Auto-renewable subscription | `net.artauthority.membership.monthly`, `.yearly` | Shipping (both configs) |
| Non-consumable (room IAP) | `net.artauthority.room.<roomId>` | Planned (~137 products) |

### Key StoreKit 2 APIs Under Test

- `Product.products(for:)` — Fetch product metadata
- `Product.purchase()` — Initiate purchase
- `Transaction.currentEntitlements` — Check owned products
- `Transaction.updates` — Live transaction listener
- `ProductView` — SwiftUI purchase UI (iOS 17+)
- `AppStore.Environment` — `.xcode`, `.sandbox`, `.production`

## Companion Skills

- **apple-docs** — Use to look up specific API signatures or behavior details referenced in these recipes
- When a recipe says "confirm API" or "check docs", invoke `apple-docs` with the relevant topic

## Notes

- Tier 1 tests should use Swift Testing (`@Test`, `#expect`) where possible, per project conventions
- `SKTestSession` requires `import StoreKitTest` (only available in test targets)
- Always call `session.clearTransactions()` in test setup for isolation
- Non-consumable products in `XcodeSK.storekit` go in the `"products"` array (not `subscriptionGroups`)
