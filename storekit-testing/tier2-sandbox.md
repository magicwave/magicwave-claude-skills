# Tier 2: Sandbox / TestFlight Testing

Manual testing with real (sandbox) Apple ID, real App Store servers. Cannot be automated — use structured checklists.

---

## 1. Environment Setup

### Prerequisites

| Item | Where | Status Check |
|------|-------|-------------|
| Products created in App Store Connect | My Apps > In-App Purchases | Each product status = Ready to Submit (or Approved) |
| SandboxSK.storekit synced | Xcode: Product > Scheme > Edit Scheme > Run > Options | `_lastSynchronizedDate` populated; products visible |
| Sandbox tester account | App Store Connect > Users and Access > Sandbox > Testers | Account created with valid email |
| TestFlight build uploaded | App Store Connect > TestFlight | Build processing complete, available for testing |

### SandboxSK.storekit Role

This config **syncs automatically** from App Store Connect. Do not manually edit product definitions in it.

- Connected via `_applicationInternalID` and `_developerTeamID`
- Use Xcode's "Sync" button to pull latest product definitions after creating them in ASC
- Subscription group IDs, product IDs, and pricing come from ASC

### Sandbox Account Tips

- Use a dedicated email not associated with any real Apple ID
- Sandbox accounts can be region-specific — match your storefront testing needs
- Sign into sandbox account: Settings > App Store > Sandbox Account (iOS) or Xcode > Settings > Accounts (mac)
- Sandbox purchases can be cleared: App Store Connect > Users and Access > Sandbox > select tester > Clear Purchase History

### Environment Verification

In your app code, verify the environment at runtime:

```swift
// In a debug/testing view or log
for await entitlement in Transaction.currentEntitlements {
    if case .verified(let txn) = entitlement {
        Logger.store.info("Environment: \(txn.environment.rawValue)")
        // Should log "Sandbox" for TestFlight builds
    }
}
```

Expected values: `AppStore.Environment.sandbox` for TestFlight, `.xcode` for local Xcode testing.

---

## 2. Non-Consumable (Room IAP) Test Checklist

Run these tests on a real device via TestFlight with a sandbox Apple ID.

### Basic Purchase Flow

| # | Scenario | Steps | Expected Result | Pass? |
|---|----------|-------|-----------------|-------|
| NC-1 | Product display | Open My Rooms pane | Room names and localized prices load from App Store servers | |
| NC-2 | Successful purchase | Tap unpurchased room > ProductView > Buy > Authenticate | Sandbox payment sheet appears; purchase completes; room moves to Purchased section | |
| NC-3 | Cancel purchase | Tap unpurchased room > ProductView > Buy > Cancel | Returns to My Rooms; room stays in unpurchased section; no charge | |
| NC-4 | Duplicate purchase guard | Tap already-purchased room | Alert: "You already own this room" (no second charge) | |
| NC-5 | Price display | Verify displayed price | Matches price tier set in App Store Connect for sandbox storefront | |

### Restore & Sync

| # | Scenario | Steps | Expected Result | Pass? |
|---|----------|-------|-----------------|-------|
| NC-6 | Restore on fresh install | Delete app > Reinstall from TestFlight > Launch | `Transaction.currentEntitlements` restores previous purchases; Purchased section populated | |
| NC-7 | Multi-device sync | Purchase on Device A > Launch on Device B (same sandbox account) | Purchase appears in `currentEntitlements` on Device B | |
| NC-8 | App update persistence | Update to new TestFlight build | Previously purchased rooms remain accessible | |

### Edge Cases

| # | Scenario | Steps | Expected Result | Pass? |
|---|----------|-------|-----------------|-------|
| NC-9 | Network interruption | Start purchase > Toggle airplane mode mid-flow | Graceful error; no partial state; retry works | |
| NC-10 | Background transaction | Purchase room > Force-quit app > Relaunch | `Transaction.updates` or `currentEntitlements` picks up the transaction | |
| NC-11 | Ask to Buy (if applicable) | Use sandbox child account with Family Sharing | Purchase returns `.pending`; parent approval completes it | |

---

## 3. Subscription Test Checklist

### Basic Subscription Flow

| # | Scenario | Steps | Expected Result | Pass? |
|---|----------|-------|-----------------|-------|
| S-1 | Monthly subscribe | Subscribe to monthly plan | Membership active; My Rooms pane hidden; all rooms accessible | |
| S-2 | Yearly subscribe | Subscribe to yearly plan | Same as S-1 | |
| S-3 | Cancel subscription | Subscribe > Settings > Subscriptions > Cancel | Remains active until period end; then membership revoked | |
| S-4 | Subscription restore | Delete app > Reinstall > Launch | Active subscription detected via `Transaction.currentEntitlements` | |

### Subscription + Room IAP Interaction

| # | Scenario | Steps | Expected Result | Pass? |
|---|----------|-------|-----------------|-------|
| S-5 | Subscriber sees no My Rooms | Subscribe > Check directory | My Rooms pane is hidden |  |
| S-6 | Lapse reveals room purchases | Purchase room > Subscribe > Let subscription expire | My Rooms visible again; purchased room in Purchased section; unpurchased rooms locked | |
| S-7 | Resubscribe hides My Rooms | After S-6 > Resubscribe | My Rooms hidden again; all rooms accessible via subscription | |

### Sandbox Subscription Timing

Sandbox accelerates subscription renewal. Approximate periods:

| Real Duration | Sandbox Duration |
|---------------|------------------|
| 1 week | 3 minutes |
| 1 month | 5 minutes |
| 2 months | 10 minutes |
| 3 months | 15 minutes |
| 6 months | 30 minutes |
| 1 year | 1 hour |

Auto-renewable subscriptions renew up to **6 times** in sandbox before auto-canceling (12 times for 1-year subscriptions).

### Introductory Offer Testing

| # | Scenario | Steps | Expected Result | Pass? |
|---|----------|-------|-----------------|-------|
| S-8 | Free trial offer | New sandbox account > Subscribe | Free trial period applied; no charge during trial | |
| S-9 | Trial to paid conversion | Wait for trial to expire in sandbox | Subscription converts to paid; membership continues | |
| S-10 | Trial already used | Clear sandbox history > Purchase > Cancel > Re-purchase | Trial no longer offered on second purchase attempt | |

---

## 4. Cross-Platform Checks

If testing on multiple platforms (iOS, macOS, visionOS):

| # | Scenario | Platforms | Expected Result | Pass? |
|---|----------|-----------|-----------------|-------|
| X-1 | Purchase on iOS, verify on macOS | iOS > macOS | Room purchase visible on both platforms | |
| X-2 | Purchase on macOS, verify on iOS | macOS > iOS | Same as X-1 | |
| X-3 | Subscription on one, access on all | Any > Others | Membership active on all platforms | |

---

## 5. Logging & Diagnostics

During sandbox testing, verify logging output:

- `Logger.store` messages for product loading, purchase initiation, transaction verification
- Environment logged as `Sandbox` (not `Production` or `Xcode`)
- Transaction IDs and product IDs in logs for traceability
- Error paths logged with enough context to diagnose failures

---

## 6. Known Sandbox Limitations

- Sandbox accounts occasionally have intermittent authentication failures — retry after a few minutes
- Family Sharing / Ask to Buy may not fully work with all sandbox account configurations
- Sandbox does not support `SKTestSession.TimeRate` accelerated renewals (those are Xcode-only)
- Receipt data in sandbox is signed differently than production — not relevant for StoreKit 2 but affects legacy receipt validation
- `AppTransaction.appID` is `nil` in sandbox (and Xcode) — only populated in production
