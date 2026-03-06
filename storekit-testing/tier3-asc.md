# Tier 3: App Store Connect / Pre-Submission Validation

Final verification before App Review submission and post-release monitoring.

---

## 1. Product Configuration Checklist

Verify every in-app purchase product in App Store Connect > My Apps > In-App Purchases.

### Non-Consumable Products (Room IAP)

| # | Check | How to Verify | Status |
|---|-------|---------------|--------|
| P-1 | All ~137 room products created | ASC > In-App Purchases > filter by Non-Consumable | |
| P-2 | Product IDs match code | Each ID follows `net.artauthority.room.<roomId>` convention | |
| P-3 | Product type is Non-Consumable | Type column in ASC product list | |
| P-4 | Pricing tier set | Review Price column; consistent across room products | |
| P-5 | Display name set (all localizations) | Click each product > App Store Information | |
| P-6 | Description set | Same location as P-5 | |
| P-7 | Review screenshot uploaded | Required for first submission of each product | |
| P-8 | Status = Ready to Submit | Products must be Ready to Submit (or Approved from prior version) | |
| P-9 | No duplicate product IDs | Search for duplicates in product list | |

### Subscription Products (Existing)

| # | Check | How to Verify | Status |
|---|-------|---------------|--------|
| SP-1 | Monthly subscription active | ASC > Subscriptions > Art Authority Museum Membership group | |
| SP-2 | Yearly subscription active | Same location | |
| SP-3 | Introductory offers configured | Subscription > Introductory Offers tab | |
| SP-4 | Offer codes configured (if used) | Subscription > Offer Codes tab | |
| SP-5 | Subscription group localization | Group > App Store Localization | |

---

## 2. Code-to-ASC Alignment Verification

Before submission, verify that code references match ASC configuration exactly.

### Product ID Audit

```
Code (AppStoreService / EntitlementService):
  Subscription IDs: net.artauthority.membership.monthly, .yearly
  Room IDs: net.artauthority.room.<roomId> for each room in RoomProduct mapping

App Store Connect:
  Must have matching product for every ID the code requests via Product.products(for:)
```

**Test:** Run app in sandbox and verify `Product.products(for:)` returns the expected count. Any IDs in code but missing from ASC will silently return no product.

### Entitlement Logic Audit

| Scenario | Expected Behavior | Verified? |
|----------|-------------------|-----------|
| Active subscription | `hasMembership = true`, all rooms accessible, My Rooms hidden | |
| No subscription, room purchased | `hasMembership = false`, `hasRoomAccess(roomId) = true` for purchased rooms only | |
| No subscription, no purchases | `hasMembership = false`, no room access | |
| Subscription + room purchases | Subscription controls access; room purchases persist silently | |

---

## 3. App Review Preparation

### Review Notes Template

Include in App Store Connect > App Review Information > Notes:

```
This version introduces individual room purchases (non-consumable in-app purchases)
as an alternative to the monthly/yearly membership subscription.

TESTING INSTRUCTIONS:
1. Use sandbox account: [email] / [password]
2. Launch app > navigate to "My Rooms" pane (visible for non-subscribers)
3. Tap any room to see the purchase sheet
4. Complete a sandbox purchase to verify the room moves to the "Purchased" section
5. The "My Rooms" pane is hidden when a subscription is active

PRODUCT TYPES:
- ~137 Non-Consumable products (net.artauthority.room.*) — individual room access
- 2 Auto-Renewable Subscriptions (net.artauthority.membership.monthly/yearly) — existing

NOTES:
- Non-consumable purchases grant permanent access to individual gallery rooms
- Subscribers have access to all rooms; individual purchases are for non-subscribers
- "My Rooms" pane visibility is conditional on subscription status
```

### Common App Review Rejection Points for IAP

| Issue | Prevention |
|-------|-----------|
| Products not in "Ready to Submit" state | Verify all products are submitted alongside the app binary |
| Missing purchase restoration mechanism | Ensure `Transaction.currentEntitlements` runs at launch; provide "Restore Purchases" if required |
| Misleading product descriptions | Display name and description should clearly state what the user gets |
| IAP required for content that should be free | Ensure free rooms / demo content is still accessible |
| Missing screenshot for IAP review | Upload at least one screenshot per product in ASC |
| Price not displayed before purchase | `ProductView` handles this, but verify it's visible |

### Restore Purchases

App Review expects a restore mechanism. With StoreKit 2, `Transaction.currentEntitlements` at launch handles this automatically. If you also provide a manual "Restore Purchases" button:

- Call `AppStore.sync()` to force a sync with the App Store
- Then re-enumerate `Transaction.currentEntitlements`
- Show appropriate feedback (success/no purchases found)

---

## 4. Submission Sequence

| Step | Action | Notes |
|------|--------|-------|
| 1 | Create all non-consumable products in ASC | Status: Ready to Submit |
| 2 | Sync SandboxSK.storekit | Verify products appear in synced config |
| 3 | Complete Tier 2 sandbox testing | All checklist items pass |
| 4 | Archive and upload build | Xcode > Product > Archive > Distribute |
| 5 | Select IAP products for this version | ASC > App Version > In-App Purchases section > select products |
| 6 | Fill review notes | Use template above |
| 7 | Submit for review | App + IAP products submit together |

**Critical:** Non-consumable products must be **selected for the app version** in ASC. Products created but not attached to a version won't be reviewed.

---

## 5. Post-Approval Monitoring

### First 48 Hours

| Check | How |
|-------|-----|
| Verify production transactions work | Monitor `Logger.store` output or analytics for successful purchases |
| Confirm environment is `.production` | Log `transaction.environment` for early transactions |
| Check for StoreKit errors | Monitor crash/error reporting for `StoreKitError` or `Product.PurchaseError` |
| Verify pricing displays correctly | Check on multiple storefronts if internationally available |
| Verify entitlements persist | Purchase > force-quit > relaunch > check access |

### Ongoing

| Metric | Source |
|--------|--------|
| Purchase conversion rate | App Store Connect > Sales and Trends |
| Revenue by product | App Store Connect > Financial Reports |
| Refund rate | App Store Connect > Sales and Trends > filter by refunds |
| Error rate in purchase flow | App analytics / logging service |
| `Transaction.currentEntitlements` failures | App logging |

### Handling Production Issues

| Issue | Response |
|-------|----------|
| Product not appearing in app | Verify product status is Approved in ASC; check product ID in code |
| Purchase succeeds but no access | Check `EntitlementService` refresh logic; verify `Transaction.currentEntitlements` processing |
| Incorrect pricing | Update in ASC > In-App Purchases > product > Pricing; takes effect within hours |
| Need to remove a product | Set to "Removed from Sale" in ASC (keeps existing purchasers' access) |

---

## 6. Version Lifecycle

For subsequent app versions that modify IAP:

- **Adding new room products:** Create in ASC > attach to new version > submit together
- **Changing prices:** Update in ASC; no new app binary needed
- **Removing rooms:** Set to "Removed from Sale"; existing owners retain access
- **Subscription changes:** Review Apple's subscription pricing change policies (may require user consent for increases)
