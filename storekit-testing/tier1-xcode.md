# Tier 1: Xcode Local Testing

Fully automated, deterministic, headless. No network, no Apple ID.

---

## 1. Configuration Setup

### Adding Non-Consumable Products to XcodeSK.storekit

Non-consumable products go in the top-level `"products"` array (currently empty). Each entry follows this structure:

```json
{
  "displayPrice" : "1.99",
  "familyShareable" : false,
  "internalID" : "<unique hex string>",
  "localizations" : [
    {
      "description" : "Permanent access to the Impressionist Room",
      "displayName" : "Impressionist Room",
      "locale" : "en_US"
    }
  ],
  "productID" : "net.artauthority.room.42",
  "referenceName" : "Room 42 - Impressionist",
  "type" : "NonConsumable"
}
```

**Practical approach:** Start with a representative subset (3-5 rooms) for testing. You don't need all ~137 in the test config.

Example subset covering both room types:

| productID | Room Type | Notes |
|-----------|-----------|-------|
| `net.artauthority.room.1` | Period | Test period room |
| `net.artauthority.room.2` | Period | Second period room for multi-purchase tests |
| `net.artauthority.room.100` | Artist | Test artist room |
| `net.artauthority.room.101` | Artist | Second artist room |
| `net.artauthority.room.999` | — | Invalid/nonexistent ID for negative tests |

### Xcode Scheme Configuration

To use a `.storekit` config for `⌘R` debugging:
- Product > Scheme > Edit Scheme > Run > Options > StoreKit Configuration > select `XcodeSK.storekit`

For unit tests:
- Same path but under the **Test** action instead of **Run**
- Alternatively, `SKTestSession(configurationFileNamed:)` loads it programmatically in test code

---

## 2. SKTestSession Lifecycle

### Test File Template

```swift
import Testing
import StoreKit
import StoreKitTest

struct RoomPurchaseTests {
    var session: SKTestSession

    init() throws {
        session = try SKTestSession(configurationFileNamed: "XcodeSK")
        session.disableDialogs = true
        session.clearTransactions()
    }
}
```

**Key session properties for test setup:**

| Property | Default | Set to | Why |
|----------|---------|--------|-----|
| `disableDialogs` | `false` | `true` | Enables headless test execution (no confirmation sheets) |
| `clearTransactions()` | — | Call in init | Isolates each test from prior state |
| `resetToDefaultState()` | — | Call if overriding session properties | Reverts `askToBuyEnabled`, `failTransactionsEnabled`, etc. to config file defaults |

### Cleanup Pattern

For tests that modify session state (Ask to Buy, fail transactions), reset after:

```swift
@Test func askToBuyApproval() async throws {
    session.askToBuyEnabled = true
    defer { session.resetToDefaultState() }
    // ... test body ...
}
```

---

## 3. Non-Consumable Test Recipes

### 3a. Product Loading

```swift
@Test func productsLoad() async throws {
    let productIds = ["net.artauthority.room.1", "net.artauthority.room.100"]
    let products = try await Product.products(for: productIds)

    #expect(products.count == 2)
    for product in products {
        #expect(product.type == .nonConsumable)
    }
}

@Test func invalidProductIdReturnsEmpty() async throws {
    let products = try await Product.products(for: ["net.artauthority.room.999"])
    #expect(products.isEmpty)
}
```

### 3b. Successful Purchase

```swift
@Test func purchaseRoomSucceeds() async throws {
    let products = try await Product.products(for: ["net.artauthority.room.1"])
    let product = try #require(products.first)

    let result = try await product.purchase()

    guard case .success(let verification) = result else {
        Issue.record("Expected success, got \(result)")
        return
    }

    let transaction = try #require(verification.payloadValue)
    #expect(transaction.productID == "net.artauthority.room.1")
    await transaction.finish()

    // Verify entitlement
    var found = false
    for await entitlement in Transaction.currentEntitlements {
        if case .verified(let txn) = entitlement,
           txn.productID == "net.artauthority.room.1" {
            found = true
            break
        }
    }
    #expect(found, "Purchased room should appear in currentEntitlements")
}
```

### 3c. User Cancellation

With `disableDialogs = true`, the purchase auto-completes. To test cancellation, use simulated errors:

```swift
@Test func purchaseCancellation() async throws {
    let products = try await Product.products(for: ["net.artauthority.room.1"])
    let product = try #require(products.first)

    try await session.setSimulatedError(
        SKTestFailures.Purchase.generic(.userCancelled),
        forAPI: .purchase
    )
    defer {
        Task { try await session.setSimulatedError(nil, forAPI: .purchase) }
    }

    // Depending on implementation, purchase may throw or return .userCancelled
    // Test that no entitlement is granted
}
```

> **Note:** The exact `setSimulatedError` API for purchase cancellation may vary. Use `apple-docs` skill to confirm the current `SKTestFailures.Purchase` cases and `FailableStoreKitAPI` conformances.

### 3d. Ask to Buy (Pending → Approved)

```swift
@Test func askToBuyFlow() async throws {
    session.askToBuyEnabled = true
    defer { session.resetToDefaultState() }

    let products = try await Product.products(for: ["net.artauthority.room.1"])
    let product = try #require(products.first)

    let result = try await product.purchase()
    #expect(result == .pending, "Ask to Buy should return .pending")

    // Find the pending transaction and approve it
    let transactions = session.allTransactions()
    let pending = try #require(transactions.first)
    try session.approveAskToBuyTransaction(identifier: pending.identifier)

    // Verify Transaction.updates delivers the approved transaction
    // (implementation depends on how your listener is structured)
}
```

### 3e. Ask to Buy (Pending → Declined)

```swift
@Test func askToBuyDeclined() async throws {
    session.askToBuyEnabled = true
    defer { session.resetToDefaultState() }

    let products = try await Product.products(for: ["net.artauthority.room.1"])
    let product = try #require(products.first)

    let result = try await product.purchase()
    #expect(result == .pending)

    let transactions = session.allTransactions()
    let pending = try #require(transactions.first)
    try session.declineAskToBuyTransaction(identifier: pending.identifier)

    // Verify no entitlement granted
    var found = false
    for await entitlement in Transaction.currentEntitlements {
        if case .verified(let txn) = entitlement,
           txn.productID == "net.artauthority.room.1" {
            found = true
            break
        }
    }
    #expect(!found, "Declined Ask to Buy should not grant entitlement")
}
```

### 3f. Failed Transaction

```swift
@Test func failedTransactionHandled() async throws {
    session.failTransactionsEnabled = true
    defer { session.resetToDefaultState() }

    let products = try await Product.products(for: ["net.artauthority.room.1"])
    let product = try #require(products.first)

    // Purchase should fail — verify graceful handling
    do {
        let result = try await product.purchase()
        // If it doesn't throw, check the result type
        Issue.record("Expected purchase to fail, got \(result)")
    } catch {
        // Expected — verify error is handled, no entitlement granted
    }
}
```

### 3g. Simulated API Errors

```swift
@Test func productLoadError() async throws {
    try await session.setSimulatedError(
        SKTestFailures.LoadProducts.generic(.networkError(URLError(.notConnectedToInternet))),
        forAPI: .loadProducts
    )
    defer {
        Task { try await session.setSimulatedError(nil, forAPI: .loadProducts) }
    }

    do {
        _ = try await Product.products(for: ["net.artauthority.room.1"])
        Issue.record("Expected error")
    } catch {
        // Verify error handling logic
    }
}
```

> **Note:** Confirm exact `SKTestFailures` enum cases and `FailableStoreKitAPI` static members with `apple-docs` skill. The API surface evolved across iOS versions.

### 3h. Restore / currentEntitlements Idempotency

```swift
@Test func restoreReflectsOwnedRooms() async throws {
    // Purchase two rooms
    let products = try await Product.products(for: [
        "net.artauthority.room.1",
        "net.artauthority.room.100"
    ])
    for product in products {
        let result = try await product.purchase()
        if case .success(let verification) = result {
            await verification.payloadValue.finish()
        }
    }

    // Enumerate entitlements
    var ownedIds: Set<String> = []
    for await entitlement in Transaction.currentEntitlements {
        if case .verified(let txn) = entitlement {
            ownedIds.insert(txn.productID)
        }
    }

    #expect(ownedIds.contains("net.artauthority.room.1"))
    #expect(ownedIds.contains("net.artauthority.room.100"))
    #expect(!ownedIds.contains("net.artauthority.room.101"),
            "Unpurchased room should not appear")
}
```

### 3i. clearTransactions Resets State

```swift
@Test func clearTransactionsRemovesEntitlements() async throws {
    // Purchase a room
    let products = try await Product.products(for: ["net.artauthority.room.1"])
    let product = try #require(products.first)
    let result = try await product.purchase()
    if case .success(let verification) = result {
        await verification.payloadValue.finish()
    }

    // Clear all transactions
    session.clearTransactions()

    // Verify entitlement is gone
    var found = false
    for await entitlement in Transaction.currentEntitlements {
        if case .verified(let txn) = entitlement,
           txn.productID == "net.artauthority.room.1" {
            found = true
            break
        }
    }
    #expect(!found, "Cleared transactions should remove entitlement")
}
```

---

## 4. Subscription Test Recipes

The existing `XcodeSK.storekit` already defines monthly and yearly subscriptions.

### 4a. Subscription Purchase

```swift
@Test func subscriptionPurchaseSucceeds() async throws {
    let products = try await Product.products(for: ["net.artauthority.membership.monthly"])
    let product = try #require(products.first)
    #expect(product.type == .autoRenewable)

    let result = try await product.purchase()
    guard case .success(let verification) = result else {
        Issue.record("Expected success")
        return
    }

    let transaction = try #require(verification.payloadValue)
    #expect(transaction.productID == "net.artauthority.membership.monthly")
    await transaction.finish()
}
```

### 4b. Subscription Status Check

```swift
@Test func subscriptionStatusAfterPurchase() async throws {
    let products = try await Product.products(for: ["net.artauthority.membership.monthly"])
    let product = try #require(products.first)

    let result = try await product.purchase()
    if case .success(let verification) = result {
        await verification.payloadValue.finish()
    }

    // Check subscription status
    let statuses = try await product.subscription?.status ?? []
    let activeStatus = statuses.first { $0.state == .subscribed }
    #expect(activeStatus != nil, "Should have active subscription")
}
```

### 4c. Subscription Expiration

```swift
@Test func subscriptionExpiration() async throws {
    let products = try await Product.products(for: ["net.artauthority.membership.monthly"])
    let product = try #require(products.first)

    let result = try await product.purchase()
    if case .success(let verification) = result {
        await verification.payloadValue.finish()
    }

    // Force expiration
    try session.expireSubscription(productIdentifier: "net.artauthority.membership.monthly")

    let statuses = try await product.subscription?.status ?? []
    let active = statuses.first { $0.state == .subscribed }
    #expect(active == nil, "Expired subscription should not be active")
}
```

### 4d. Billing Retry / Grace Period

```swift
@Test func billingRetrySimulation() async throws {
    session.shouldEnterBillingRetryOnRenewal = true
    session.billingGracePeriodIsEnabled = true
    defer { session.resetToDefaultState() }

    let products = try await Product.products(for: ["net.artauthority.membership.monthly"])
    let product = try #require(products.first)

    let result = try await product.purchase()
    if case .success(let verification) = result {
        await verification.payloadValue.finish()
    }

    // Check that subscription enters grace period state
    let statuses = try await product.subscription?.status ?? []
    let inGracePeriod = statuses.first { $0.state == .inGracePeriod }
    // Note: may need to advance time or wait for renewal cycle
    // depending on timeRate setting
}
```

---

## 5. EntitlementService Integration Tests

These test the service layer, not just raw StoreKit APIs.

### 5a. Room Access After Purchase

```swift
@Test func entitlementServiceGrantsRoomAccess() async throws {
    let service = EntitlementService()

    #expect(!service.hasRoomAccess(1), "Should not have access before purchase")

    let products = try await Product.products(for: ["net.artauthority.room.1"])
    let product = try #require(products.first)
    let result = try await product.purchase()
    if case .success(let verification) = result {
        await verification.payloadValue.finish()
    }

    // Trigger entitlement refresh (implementation-dependent)
    await service.refreshEntitlements()

    #expect(service.hasRoomAccess(1), "Should have access after purchase")
    #expect(!service.hasRoomAccess(100), "Should not have access to unpurchased room")
}
```

### 5b. Subscription Overrides Room Checks

```swift
@Test func subscriptionGrantsAllRoomAccess() async throws {
    let service = EntitlementService()

    // Purchase subscription
    let products = try await Product.products(for: ["net.artauthority.membership.monthly"])
    let product = try #require(products.first)
    let result = try await product.purchase()
    if case .success(let verification) = result {
        await verification.payloadValue.finish()
    }

    await service.refreshEntitlements()

    #expect(service.hasMembership, "Should have membership from subscription")
    #expect(service.hasRoomAccess(1), "Subscriber should access any room")
    #expect(service.hasRoomAccess(999), "Subscriber should access any room")
}
```

### 5c. Subscription Lapse Reveals Room Purchases

```swift
@Test func subscriptionLapseKeepsRoomPurchases() async throws {
    let service = EntitlementService()

    // Purchase a room AND a subscription
    let allProducts = try await Product.products(for: [
        "net.artauthority.room.1",
        "net.artauthority.membership.monthly"
    ])
    for product in allProducts {
        let result = try await product.purchase()
        if case .success(let verification) = result {
            await verification.payloadValue.finish()
        }
    }

    await service.refreshEntitlements()
    #expect(service.hasMembership)
    #expect(service.hasRoomAccess(1))

    // Expire subscription
    try session.expireSubscription(productIdentifier: "net.artauthority.membership.monthly")
    await service.refreshEntitlements()

    #expect(!service.hasMembership, "Subscription should be expired")
    #expect(service.hasRoomAccess(1), "Room purchase should survive subscription lapse")
    #expect(!service.hasRoomAccess(100), "Unpurchased room should remain locked")
}
```

---

## 6. Definition of Done — Tier 1

- [ ] All tests pass locally with `⌘U`
- [ ] Tests are deterministic — no flakes from network or timing
- [ ] No reliance on real Apple ID or App Store servers
- [ ] `clearTransactions()` called in test init for isolation
- [ ] Tests that modify session state (`askToBuyEnabled`, `failTransactionsEnabled`) use `defer { resetToDefaultState() }`
- [ ] Both non-consumable and subscription product types covered
- [ ] `EntitlementService` integration tests verify the actual service layer
- [ ] Swift Testing (`@Test`, `#expect`, `#require`) used as primary framework

---

## 7. Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `SKTestError.fileNotFound` | Config file not in test bundle | Ensure `.storekit` file is in the test target's bundle resources |
| Products array empty | Product IDs don't match config | Check `productID` strings match exactly between code and `.storekit` file |
| Test hangs on `purchase()` | `disableDialogs` not set | Set `session.disableDialogs = true` |
| Previous test state leaking | Missing `clearTransactions()` | Call in test `init()` or `setUp` |
| `setSimulatedError` unavailable | Wrong iOS deployment target | Requires iOS 17.0+ for some `FailableStoreKitAPI` conformances |
| Subscription tests timing-dependent | `timeRate` not configured | Set `session.timeRate` for accelerated renewal if testing renewal cycles |
