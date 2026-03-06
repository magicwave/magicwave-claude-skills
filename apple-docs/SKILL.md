---
name: apple-docs
description: Use when needing to look up Apple developer documentation — API signatures, usage patterns, StoreKit testing, TestFlight sandbox, App Store Connect workflows, SwiftUI views, SwiftData models, Swift Testing patterns, or RealityKit
---

# Apple Docs Lookup

## Overview

Look up Apple developer documentation on demand via Context7. Routes queries to the correct official Apple documentation source based on framework keywords.

## When to Use

- Need API signatures, usage examples, or behavior details for an Apple framework
- Implementing StoreKit 2 features (products, transactions, entitlements, non-consumables)
- Setting up StoreKit testing (SKTestSession, .storekit config files, simulated errors)
- Preparing TestFlight / sandbox IAP testing workflows
- Writing Swift Testing unit tests (@Test, #expect, #require)
- Building SwiftUI views, modifiers, navigation patterns
- Working with SwiftData models, queries, CloudKit sync
- App Store Connect configuration, review guidelines

## Framework Registry

| Keyword triggers | Framework | Context7 Library ID |
|---|---|---|
| StoreKit, Product, Transaction, purchase, IAP, SKTestSession, .storekit, entitlement, non-consumable, subscription | StoreKit | `/websites/developer_apple_storekit` |
| SwiftUI, View, modifier, NavigationStack, Sheet, List, toolbar | SwiftUI | `/websites/developer_apple_swiftui` |
| SwiftData, Model, ModelContext, ModelContainer, Query, @Attribute | SwiftData | `/websites/developer_apple_swiftdata` |
| @Test, #expect, #require, Swift Testing, test suite, XCTest migration | Swift Testing | `/websites/developer_apple_testing` |
| TestFlight, sandbox, App Store Connect, beta testing, IAP configuration | App Store Connect | `/websites/developer_apple_help_app-store-connect` |
| App Store Connect API, JWT, API key, server notification | ASC API | `/websites/developer_apple_appstoreconnectapi` |
| RealityKit, Entity, immersive, 3D, spatial, visionOS scene | RealityKit | `/websites/developer_apple_realitykit` |
| TipKit, Tip, tips | TipKit | `/websites/developer_apple_tipkit` |
| App Store review, guidelines, rejection | App Review | `/websites/developer_apple_app-store_review` |

Supplementary sources (use when official docs are thin on a topic):

| Source | Context7 Library ID |
|---|---|
| StoreKit deep wiki | `/zhangyu1818/storekit.md` |
| SwiftUI deep wiki | `/zhangyu1818/swiftui.md` |

## How to Use

### 1. Identify the framework

Match the query against keyword triggers above. If ambiguous or no match, use `resolve-library-id` with the query.

### 2. Call Context7

```
Tool: mcp__MCP_DOCKER__get-library-docs
Parameters:
  context7CompatibleLibraryID: <library ID from registry>
  topic: <the specific query/topic>
  tokens: <5000 default; use 2000-3000 for specific API lookups,
           8000-15000 for broad topics>
```

### 3. If results are insufficient

- Try the supplementary source for the same framework
- Broaden or narrow the topic string
- Increase token count

## Quick Reference: Common Lookups

| Task | Framework | Example topic string |
|---|---|---|
| Non-consumable purchase flow | StoreKit | `Product.purchase non-consumable Transaction` |
| Check owned products at launch | StoreKit | `Transaction.currentEntitlements non-consumable` |
| StoreKit test config setup | StoreKit | `SKTestSession configuration file non-consumable` |
| Simulate purchase errors | StoreKit | `setSimulatedError SKTestSession` |
| ProductView SwiftUI | StoreKit | `ProductView SwiftUI non-consumable style` |
| TestFlight sandbox IAP | ASC | `sandbox testing in-app purchase TestFlight` |
| App Store Connect IAP setup | ASC | `create in-app purchase product App Store Connect` |
| Swift Testing basics | Testing | `@Test #expect async throws` |
| Parameterized tests | Testing | `parameterized test arguments collection` |
| NavigationStack patterns | SwiftUI | `NavigationStack navigationDestination` |
| SwiftData CloudKit sync | SwiftData | `ModelContainer CloudKit configuration` |

## Notes

- Context7 serves the latest Apple docs (not version-pinned). Apply your project's target OS constraints (from CLAUDE.md) when interpreting results.
- For multi-framework questions, make parallel calls to each relevant library.
- Source URLs are included in results for verification against developer.apple.com.
