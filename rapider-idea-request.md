<!-- Rapider Official App SOW & Specification | App #129: Customer Loyalty & Rewards (customer-loyalty-and-rewards) | Domain: COM -->

# #129 Customer Loyalty & Rewards (`customer-loyalty-and-rewards`) — Scope of Work (SOW)

- **App Number & Name:** `#129` — Customer Loyalty & Rewards
- **Proposed App Key:** `customer-loyalty-and-rewards`
- **Suite / Domain Key & Model Prefix:** `COM` (`Com*`)
- **Function Category:** 13. E-Commerce & Retail
- **Representative Product (`P1`):** LoyaltyLion
- **Combined Feature Catalog:** [../combined-features/129-customer-loyalty-and-rewards-features.md](../combined-features/129-customer-loyalty-and-rewards-features.md)
- **Target Release Posture:** Omnichannel Points Ledger, Rolling/Calendar VIP Tiers, In-Cart & POS Atomic Redemption, Dual-Sided Referrals & IFRS 15 Liability Governance Microapplication

---

## 1. Executive Outcome & Target Audience

### 1.1 Business Problem Solved
Rising paid customer acquisition costs (CAC) make repeat-purchase retention critical, yet fragmented loyalty plugins create severe operational leaks: shoppers earn and spend points before immediately returning items for full cash refunds, concurrent browser tabs double-redeem balances, online points fail to work at brick-and-mortar POS registers, and finance teams lack IFRS 15 / ASC 606 deferred-revenue liability and breakage accounting. **Rapider Customer Loyalty & Rewards (`customer-loyalty-and-rewards`)** provides an immutable, omnichannel loyalty ledger linked natively to canonical `CrmContact`, `ecommerce`, `pos`, `subscriptions`, `#128` reviews, `#130` returns, and `acc` financial accounting.

### 1.2 Target Personas & Progressive Disclosure
- **SME Fast-Path Defaults (DTC Founders, Retention Marketers):** Launch a points + 3-tier VIP + friend-referral program in 10 minutes (`5 points per \$1`, `100 points = \$5.00` in-cart slider, `14-day` return-window pending holdback, automatic POS phone/QR lookup) with zero custom code.
- **Enterprise Progressive Disclosure (VP Retention, Omnichannel Retail Ops, Corporate Controllers):** Unlock separate Qualifying Tier Points vs. Spendable Points, rolling 12-month vs. calendar-year tier assessments with grace periods, B2B `CrmAccount`-pooled loyalty, household self-referral fraud quarantine, goodwill approval thresholds via Home `WorkItem`s, and automated IFRS 15 / ASC 606 point liability & breakage `FinJournalEntry` postings.

### 1.3 Measurable Business Outcomes
- **20%–35% Increase in Repeat Purchase Rate & LTV:** Seamless in-cart points sliders, subscription renewal bonuses, and VIP tier multipliers drive second- and third-order velocity across web and POS.
- **Zero Return-Gaming & Double-Spend Leakage:** Pending-point holdbacks during return windows, proportional refund clawbacks (`#130`), and atomic TTL checkout reservations eliminate reward fraud.
- **100% Audit-Ready IFRS 15 / ASC 606 Liability Accounting:** Period-end `ComLiabilitySnapshot` valuation tracks deferred revenue, redemptions, and FIFO expiration breakage down to exact `Decimal128` cents.

### 1.4 Benchmark Summary (`P1`–`P6`)
Synthesizes the rolling/calendar VIP tiers, pending holdbacks, in-cart checkout sliders, and subscription perks of **`P1` LoyaltyLion**, multi-wallet status/spendable currencies, challenges, and mobile wallet passes of **`P2` Antavo**, FIFO point-lot sub-ledgers, cart-margin guards, and atomic checkout locks of **`P3` Talon.One**, turnkey earning/nudge velocity of **`P4` Smile.io**, B2C/B2B coalition ledgers and liability analytics of **`P5` Salesforce Loyalty Management**, and unified POS + IFRS 15 GL synchronization of **`P6` Microsoft Dynamics 365 Commerce & Odoo Loyalty**.

---

## 2. In-Scope, Out-of-Scope & Suite Ownership Boundaries

### 2.1 In-Scope Capabilities
1. Program configuration (`ComLoyaltyProgram`) supporting Spendable Points and Qualifying Tier Points, currency valuations (`Decimal128`), and rolling inactivity or fixed FIFO lot expiration policies.
2. Omnichannel earning rules (`ComEarningRule`) spanning online `OpsCustomerOrder`s, `ComPosTransaction`s, `ComSubscriptionOffer` renewals, `#128` star-neutral verified reviews, birthdays, and multi-step challenges—with configurable return-window `pendingPoints` holdbacks.
3. Canonical `CrmContact`-backed member profiles (`ComLoyaltyMember`) and append-only FIFO transaction journals (`ComLoyaltyTransaction`) with proportional refund clawbacks and redeemed-point re-credits (`#130`).
4. Rolling 12-month and calendar-year VIP tier ladders (`ComLoyaltyTier`) with automated multipliers, entry bonuses, downgrade grace periods, and Apple/Google Wallet POS QR pass payloads.
5. Reward catalog (`ComRewardOffer`), atomic TTL checkout/POS point reservations (`ComRewardRedemption`), and fraud-screened dual-sided referrals (`ComReferralInvite`).
6. IFRS 15 / ASC 606 deferred loyalty liability and breakage valuation snapshots (`ComLiabilitySnapshot`) with balanced `FinJournalEntry` postings to `acc`.

### 2.2 Out-of-Scope Capabilities (Delegated to Adjacent Rapider Apps)
- **Master customer/account CRM directory and consent preferences:** Owned by `crm` (`CrmContact`, `CrmAccount`).
- **Shopping cart tax/shipping calculation and payment gateway capture:** Owned by `ecommerce` (`ComCart`), `pos` (`ComPosTransaction`), and `payments` (`FinPaymentIntent`).
- **Storefront review collection and moderation:** Owned by `#128 Product Reviews & Ratings` (`product-reviews-and-ratings`), which emits star-neutral `com.reviews.review_verified_published`.
- **RMA physical inspection and refund payment execution:** Owned by `#130 Returns & Exchanges Management` (`returns-and-exchanges-management`), which emits `com.returns.refund_processed` / `com.returns.exchange_completed`.
- **Email/SMS broadcast campaign execution:** Owned by `campaigns`, `email`, and `sms` (`MktCampaign`, `MktEmailMessage`, `MktSmsMessage`).

### 2.3 Cross-Suite Ownership & Integration Contract

| Domain / App | Owns (Canonical Models) | Integration Contract with `customer-loyalty-and-rewards` |
| :--- | :--- | :--- |
| **`customer-loyalty-and-rewards` (`#129` — This App)** | `ComLoyaltyProgram`, `ComLoyaltyTier`, `ComEarningRule`, `ComLoyaltyMember`, `ComLoyaltyTransaction`, `ComRewardOffer`, `ComRewardRedemption`, `ComReferralInvite`, `ComLiabilitySnapshot` | Governs point issuance, pending holdbacks, VIP tiers, atomic redemptions, referrals, clawbacks, and liability valuation. |
| **`crm` (`CRM` Suite)** | `CrmContact`, `CrmAccount` | `ComLoyaltyMember` links 1-to-1 to `CrmContact.id` (and optionally pools at `CrmAccount.id` for B2B loyalty) without duplicating contact PII. |
| **`ecommerce`, `pos`, `subscriptions` (`COM`)** | `ComCart`, `ComPosTransaction`, `ComSubscriptionOffer`, `ComPriceList` | Provides sub-50ms in-cart/POS point reservation & slider redemption; consumes POS/subscription events for omnichannel point earning. |
| **`ordermanagement` (`OPS` Suite)** | `OpsCustomerOrder` | Credits `pendingPoints` on order capture and promotes to `availablePoints` once delivery + return holdback window elapses. |
| **`product-reviews-and-ratings` (`#128`)** | `ComProductReview` | Consumes `com.reviews.review_verified_published` (`TEXT_ONLY`, `WITH_PHOTO`, `WITH_VIDEO`) to grant FTC-compliant star-neutral bonus points. |
| **`returns-and-exchanges-management` (`#130`)** | `ComReturnRequest` | Consumes refund/exchange events to cancel/claw back earned points on refunded items, restore spent points, and keep points intact on even exchanges. |
| **`campaigns`, `email`, `sms` (`MKT` Suite)** | `MktCampaign`, `MktEmailMessage`, `MktSmsMessage` | Sends tier-upgrade celebrations, referral invites, and `30-day`/`7-day` point expiration nudges; consumes VIP churn/upgrade segments. |
| **`support` (`SUP`) & `acc` (`FIN`)** | `SupTicket`, `FinJournalEntry` | Allows goodwill point grants linked to `SupTicket.id` (guarded by `WorkItem` thresholds); posts monthly `ComLiabilitySnapshot` journals to `FinJournalEntry`. |

---

## 3. Primary Web Pages & Sidebar Navigation Architecture (12 Pages)

Every visible sidebar section strictly enforces Rapider's **Minimum 3 Visible Items Rule** (`Program & Members`: 3 items, `Rules & Referrals`: 3 items, `Finance & Analytics`: 3 items; detail/inspector routes set `displayOnMenu: false`).

| # | Route | Page Title | Sidebar Section | Menu Visible | Key Components & UX |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `dashboard` | Loyalty & Retention Overview | `Program & Members` | `true` (Order 1) | `countSWR`/`findSWR` KPI strip (Active Members, Repeat Purchase Lift %, Points Earned vs. Redeemed, Referral GMV `\$`, Outstanding Liability `\$`), VIP tier distribution, and quick rule launcher. |
| 2 | `members` | Loyalty Members Directory | `Program & Members` | `true` (Order 2) | Searchable `ComLoyaltyMember` table (linked `CrmContact` name/email, `<rapider-phone-input>` lookup, VIP Tier pill, Available / Pending Points), `#activeFilterTagsBar`, goodwill adjustment drawer, clickable Member `#` -> `member-detail`. |
| 3 | `tiers` | VIP Tiers & Perks | `Program & Members` | `true` (Order 3) | Visual `ComLoyaltyTier` ladder & `<rapider-kanban>` member-tier progression/configuration board (`BRONZE`, `SILVER`, `GOLD`, `HIDDEN_VIP`), rolling vs. calendar settings, multipliers, and grace periods. |
| 4 | `earning-rules` | Earning Rules & Campaigns | `Rules & Referrals` | `true` (Order 1) | `ComEarningRule` workbench (Spend per `\$1`, POS Bonus, Subscription Milestones, `#128` Review Media Tiers, Birthday, 2x Campaigns), pending holdback days, and `#activeFilterTagsBar`. |
| 5 | `rewards` | Reward Offers & Checkout Slider | `Rules & Referrals` | `true` (Order 2) | `ComRewardOffer` catalog (`FIXED_DISCOUNT`, `CART_SLIDER`, `PERCENT_OFF`, `FREE_SHIPPING`, `FREE_VARIANT`), min-cart & margin guardrails, and recent `ComRewardRedemption` monitor. |
| 6 | `referrals` | Advocate Referrals & Fraud Queue | `Rules & Referrals` | `true` (Order 3) | `ComReferralInvite` tracker (`INVITED`, `FRIEND_ORDERED_PENDING`, `REWARDED`, `QUARANTINED_SELF_REFERRAL`), conversion funnel, and household/IP fraud triage actions. |
| 7 | `transactions` | Immutable Points Ledger | `Finance & Analytics` | `true` (Order 1) | Audit-grade `ComLoyaltyTransaction` stream (`EARN_PENDING`, `PROMOTE_AVAILABLE`, `RESERVE`, `REDEEM`, `REFUND_CLAWBACK`, `EXPIRE_BREAKAGE`, `GOODWILL`), `#activeFilterTagsBar`, clickable Txn `#` -> `transaction-detail`. |
| 8 | `liability-accounting` | Liability & Breakage (IFRS 15) | `Finance & Analytics` | `true` (Order 2) | `ComLiabilitySnapshot` period ledger showing unredeemed points, SSP per point (`\$`), estimated breakage %, net deferred liability (`\$`), `Post GL Journal` action, and clickable Snapshot `#` -> `liability-detail`. |
| 9 | `retention-analytics` | Cohort ROI & Simulator | `Finance & Analytics` | `true` (Order 3) | Member vs. non-member LTV/AOV cohort charts, near-tier-upgrade segment exporter, legacy CSV balance importer, and grounded AI loyalty economics simulator drawer. |
| 10 | `member-detail` | Member Wallet, Tier & Pass Detail | *(Hidden)* | `false` | Complete `ComLoyaltyMember` 360: available/pending FIFO point lots with expiry dates, VIP tier qualification progress, POS QR pass preview, referral tree, goodwill drawer, and `Back to Members`. |
| 11 | `transaction-detail` | Ledger Entry & Source Inspector | *(Hidden)* | `false` | Immutable `ComLoyaltyTransaction` audit view linking originating `OpsCustomerOrder`, `ComPosTransaction`, `ComProductReview`, or `ComReturnRequest` plus FIFO lot consumption breakdown. |
| 12 | `liability-detail` | IFRS 15 Liability Roll-Forward | *(Hidden)* | `false` | Period roll-forward waterfall (`Opening Liability + Deferrals - Redemptions - Breakage = Closing Liability`), linked `FinJournalEntry`, and `Back to Liability`. |

**UI Standards Compliance:**
- Every page fetches initial state via `findSWR` / `countSWR` with zero manual `isDeleted` filter clauses and defensive client `item.isDeleted !== true` filtering.
- `#activeFilterTagsBar` with escaped chips and `Clear all` renders dynamically whenever search or filter pills are non-default.
- Tables never render a `View` button in `Actions`; Member `#`, Transaction `#`, and Snapshot `#` navigate directly to detail routes; row actions strictly use icon+text `Edit` and icon-only `Delete`.
- Primary/danger buttons enforce `#ffffff !important` white text; `<rapider-phone-input>` powers POS/member mobile lookup; native `window.alert`/`confirm`/`prompt` dialogs are strictly banned.

---

## 4. Canonical Data Models (`Com*` — 8 Models)

All models omit `projectId`, use platform UUIDs (`00000000-xxxx-xxxx-xxxx-xxxxxxxxxxxx` in deterministic seeds), enforce optimistic `version`, and store all monetary valuations, rates, and liabilities as `Decimal128`.

| Model Name | Key Fields & Types | Relationships & External Refs | Invariants & Lifecycle |
| :--- | :--- | :--- | :--- |
| **`ComLoyaltyProgram`** | `id` (UUID), `programCode` (String), `name` (String), `baseCurrencyCode` (String), `pointValuationAmount` (`Decimal128`, e.g., `0.05` per point), `tierWindowMode` (Enum: `ROLLING_12M`, `CALENDAR_YEAR`), `expirationMode` (Enum: `NONE`, `ROLLING_INACTIVITY_MONTHS`, `FIXED_LOT_DAYS`), `expirationPeriodValue` (Int), `defaultPendingHoldDays` (Int), `goodwillApprovalThresholdPts` (Int), `b2bAccountPoolingEnabled` (Boolean), `status` (Enum: `DRAFT`, `ACTIVE`, `PAUSED`), `version` (Int) | Workspace program root | `pointValuationAmount > 0`; `defaultPendingHoldDays >= 0`. |
| **`ComLoyaltyTier`** | `id` (UUID), `programId` (UUID), `tierCode` (String), `name` (String), `rankOrder` (Int), `minQualifyingPoints` (Int), `minQualifyingSpend` (`Decimal128`, nullable), `earnMultiplier` (`Decimal128`, e.g., `1.50`), `entryBonusPoints` (Int), `downgradeGraceDays` (Int), `isHiddenInviteOnly` (Boolean), `perksJson` (JSON: free shipping, `ComPriceList.id`), `version` (Int) | `programId` -> `ComLoyaltyProgram.id`, optional `ComPriceList.id` | Unique `(programId, rankOrder)`; base tier (`rankOrder = 1`) must have `minQualifyingPoints = 0`. |
| **`ComEarningRule`** | `id` (UUID), `programId` (UUID), `ruleCode` (String), `name` (String), `triggerType` (Enum: `ORDER_SPEND`, `POS_PURCHASE`, `SUBSCRIPTION_MILESTONE`, `VERIFIED_REVIEW`, `ACCOUNT_SIGNUP`, `BIRTHDAY`, `CATEGORY_MULTIPLIER`, `CHALLENGE`), `pointsPerCurrencyUnit` (`Decimal128`, nullable), `fixedPointsGrant` (Int, nullable), `grantsQualifyingPoints` (Boolean), `pendingHoldDaysOverride` (Int, nullable), `conditionsJson` (JSON: category, media tier, max frequency), `validFrom` (DateTime), `validTo` (DateTime, nullable), `isActive` (Boolean), `version` (Int) | `programId` -> `ComLoyaltyProgram.id` | `VERIFIED_REVIEW` rules cannot include `starRating` conditions (FTC 16 CFR Part 465 star-neutral invariant). |
| **`ComLoyaltyMember`** | `id` (UUID), `memberNumber` (String), `programId` (UUID), `contactId` (UUID), `pooledAccountId` (UUID, nullable), `currentTierId` (UUID), `posPassBarcode` (String), `mobilePhone` (E.164 String, nullable), `availablePoints` (Int), `reservedPoints` (Int), `pendingPoints` (Int), `qualifyingTierPoints` (Int), `lifetimeEarnedPoints` (Int), `lifetimeRedeemedPoints` (Int), `lastActivityAt` (DateTime), `nextExpirationAt` (DateTime, nullable), `memberStatus` (Enum: `ACTIVE`, `SUSPENDED_FRAUD`, `OPTED_OUT`), `version` (Int) | 1-to-1 `(programId, contactId)` -> `CrmContact.id`; `pooledAccountId` -> `CrmAccount.id`; `currentTierId` -> `ComLoyaltyTier.id` | `availablePoints >= 0` (except explicit negative clawback debt flag when configured), `reservedPoints >= 0`, `pendingPoints >= 0`; spendable balance = `availablePoints` (excluding `reservedPoints`). |
| **`ComLoyaltyTransaction`** | `id` (UUID), `txnNumber` (String), `memberId` (UUID), `txnType` (Enum: `EARN_PENDING`, `PROMOTE_AVAILABLE`, `CANCEL_PENDING`, `RESERVE_LOCK`, `RESERVE_RELEASE`, `REDEEM_COMMIT`, `REFUND_CLAWBACK`, `REDEEM_RESTORE`, `GOODWILL_GRANT`, `EXPIRE_BREAKAGE`, `MIGRATION_OPENING`), `pointsDelta` (Int), `qualifyingPointsDelta` (Int), `remainingLotPoints` (Int, for FIFO earn lots), `unlockAt` (DateTime, nullable), `lotExpiresAt` (DateTime, nullable), `unitPointSspValue` (`Decimal128`), `currencyCode` (String), `sourceEntityType` (String), `sourceEntityId` (UUID), `approvedWorkItemId` (UUID, nullable), `auditReason` (String), `occurredAt` (DateTime), `version` (Int) | `memberId` -> `ComLoyaltyMember.id`; `sourceEntityId` -> `OpsCustomerOrder` / `ComPosTransaction` / `ComProductReview` / `ComReturnRequest` / `SupTicket` | Strictly append-only immutable financial sub-ledger; reversals always append compensating entries rather than mutating historical rows. |
| **`ComRewardOffer`** | `id` (UUID), `programId` (UUID), `rewardCode` (String), `name` (String), `rewardType` (Enum: `FIXED_DISCOUNT`, `CART_SLIDER`, `PERCENTAGE_OFF`, `FREE_SHIPPING`, `FREE_PRODUCT_VARIANT`), `pointsCost` (Int), `sliderPointsPerUnit` (Int, nullable), `discountValue` (`Decimal128`), `maxCartDiscountPct` (`Decimal128`, nullable), `minCartSubtotal` (`Decimal128`), `freeVariantId` (UUID, nullable), `minRequiredTierId` (UUID, nullable), `allowPosRedemption` (Boolean), `isStackableWithPromos` (Boolean), `isActive` (Boolean), `version` (Int) | `programId` -> `ComLoyaltyProgram.id`, `freeVariantId` -> `ComVariant.id`, `minRequiredTierId` -> `ComLoyaltyTier.id` | `pointsCost > 0`; `CART_SLIDER` enforces `maxCartDiscountPct <= 100`. |
| **`ComRewardRedemption`** | `id` (UUID), `redemptionCode` (String), `memberId` (UUID), `rewardOfferId` (UUID), `channel` (Enum: `ECOMMERCE_CART`, `POS_REGISTER`), `cartOrPosSessionId` (UUID), `customerOrderId` (UUID, nullable), `pointsLocked` (Int), `monetaryDiscountGranted` (`Decimal128`), `currencyCode` (String), `reservationExpiresAt` (DateTime), `status` (Enum: `RESERVED`, `COMMITTED`, `EXPIRED_RELEASED`, `RESTORED_ON_RETURN`), `version` (Int) | `memberId` -> `ComLoyaltyMember.id`, `rewardOfferId` -> `ComRewardOffer.id`, `customerOrderId` -> `OpsCustomerOrder.id` | Atomic lock moves `pointsLocked` from `availablePoints` to `reservedPoints`; auto-releases back to `availablePoints` if uncommitted past `reservationExpiresAt`. |
| **`ComReferralInvite`** / **`ComLiabilitySnapshot`** | **`ComReferralInvite`:** `id` (UUID), `advocateMemberId` (UUID), `referralCode` (String), `friendEmailNormalized` (String), `friendContactId` (UUID, nullable), `qualifyingOrderId` (UUID, nullable), `fraudSignalsJson` (JSON), `status` (Enum: `LINK_SHARED`, `FRIEND_CLAIMED`, `ORDER_PENDING_HOLD`, `REWARDED`, `QUARANTINED_FRAUD`), `version` (Int). <br>**`ComLiabilitySnapshot`:** `id` (UUID), `snapshotRef` (String), `programId` (UUID), `periodEndDate` (Date), `unredeemedPointsTotal` (Int), `estimatedBreakagePct` (`Decimal128`), `grossDeferredLiability` (`Decimal128`), `breakageRecognizedAmount` (`Decimal128`), `netClosingLiability` (`Decimal128`), `currencyCode` (String), `journalEntryId` (UUID, nullable), `status` (Enum: `DRAFT`, `POSTED_GL`), `version` (Int). | `advocateMemberId` -> `ComLoyaltyMember.id`, `qualifyingOrderId` -> `OpsCustomerOrder.id`, `journalEntryId` -> `FinJournalEntry.id` | Self-referral (`advocate.contactId == friendContactId` or normalized email/household match) deterministically forces `QUARANTINED_FRAUD`; `ComLiabilitySnapshot` is immutable once `POSTED_GL`. |

---

## 5. Core End-to-End User Journeys (6 Journeys)

### Journey 1: Online Purchase -> Pending Holdback -> Return-Window Unlock -> Tier Upgrade
1. Member `Maya R.` (`Silver` tier, `1.25x` multiplier) places `\$200.00` `OpsCustomerOrder` in `ecommerce`.
2. `ComEarningRule` (`5 pts/\$1 x 1.25`) logs an immutable `EARN_PENDING` `ComLoyaltyTransaction` of `+1,250` points with `unlockAt = deliveredAt + 14 days`.
3. After 14 days with zero `#130` return filings, scheduled workflow appends `PROMOTE_AVAILABLE` (`+1,250 availablePoints`, `+1,250 qualifyingTierPoints`), crossing the `Gold` threshold, upgrading `Maya R.` to `Gold` (`1.5x`), granting `+500` entry bonus points, and triggering a celebratory email via `MKT`.

### Journey 2: Atomic In-Cart Slider & Retail POS QR Redemption (Zero Double-Spend)
1. At brick-and-mortar `pos`, cashier scans Maya's Apple Wallet QR pass (`posPassBarcode`) or searches her mobile number via `<rapider-phone-input>`, displaying `2,400 availablePoints` (`\$120.00` value).
2. Cashier applies `1,000 points` (`\$50.00 off`) on a `\$140.00` `ComPosTransaction`. `ComRewardRedemption` atomically locks `1,000` points (`RESERVED`), preventing simultaneous redemption in an open mobile web tab, and commits `REDEEM_COMMIT` consuming oldest FIFO point lots upon payment capture.

### Journey 3: Partial Return vs. Even Exchange Loyalty Synchronization (`#130` Handoff)
1. Buyer exchanges a `Size M` jacket for `Size L` in `#130 Returns & Exchanges Management` (`com.returns.exchange_completed`): zero points are clawed back, preserving loyalty goodwill.
2. On a separate order where the buyer requests a cash refund on 1 of 2 items (`com.returns.refund_processed`), `#129` proportionally cancels/claws back earned points for the refunded line and restores any redeemed points allocated to that returned item.

### Journey 4: Dual-Sided Referral with Household Self-Referral Fraud Quarantine
1. Advocate shares personal referral link (`REF-MAYA-88`). A new shopper (`CrmContact`) uses it for `\$15 off` a `\$90` first order—receiving the discount immediately while the advocate's `+500` point bonus waits in `ORDER_PENDING_HOLD`.
2. When another user attempts to claim a referral using `maya+test@domain.com` shipping to Maya's exact billing/shipping street address, fraud screening transitions `ComReferralInvite` to `QUARANTINED_FRAUD` and raises a Rapider Home `WorkItem` for review.

### Journey 5: High-Value Support Goodwill Grant via Home `WorkItem`
1. Support Agent handling a VIP shipping mishap (`SupTicket`) opens `#/member-detail` and submits a `6,000-point` (`\$300` value) goodwill grant, exceeding `goodwillApprovalThresholdPts` (`5,000 pts`).
2. System creates a Home `WorkItem` for the Retention Manager; once approved, `GOODWILL_GRANT` posts idempotently to `ComLoyaltyTransaction` citing both `SupTicket.id` and `approvedWorkItemId`.

### Journey 6: Month-End IFRS 15 / ASC 606 Liability & Breakage GL Close
1. Corporate Controller opens `#/liability-accounting`, generates the October `ComLiabilitySnapshot` (`4,820,000` unredeemed points at `\$0.05` SSP = `\$241,000.00` gross, `12.50%` historical breakage = `\$210,875.00` net closing liability, `\$8,420.00` expired lot breakage recognized).
2. Controller inspects `#/liability-detail?id=...` roll-forward waterfall and clicks `Post GL Journal`, creating a balanced `FinJournalEntry` in `acc` and locking the snapshot as `POSTED_GL`.

---

## 6. Consolidated Feature Priorities & Work Packages (`P0`, `P1`, `P2`)

### 6.1 `P0` Foundation Work Packages (Must-Have Launch Core)
- **WP-P0-1 — Program Config, Earning Engine & Pending Holdbacks (`CLR-001`, `CLR-002`, `CLR-003`):** `ComLoyaltyProgram` dual-currency setup, omnichannel `ComEarningRule` triggers (web, POS, subscriptions, `#128` star-neutral reviews, birthday), and return-window pending holdbacks.
- **WP-P0-2 — `CrmContact` Member Profiles, Immutable FIFO Ledger & Clawbacks (`CLR-006`, `CLR-007`, `CLR-008`):** `ComLoyaltyMember` 1-to-1 `CrmContact` binding, append-only `ComLoyaltyTransaction` FIFO lot sub-ledger, and `#130` refund clawback / exchange preservation.
- **WP-P0-3 — VIP Tiers, Reward Catalog, Atomic Reservations & Referrals (`CLR-011`, `CLR-012`, `CLR-014`, `CLR-015`, `CLR-016`):** `ComLoyaltyTier` rolling/calendar engine, `ComRewardOffer` slider/coupons, atomic TTL `ComRewardRedemption` locks across `ComCart` & `pos`, and dual-sided `ComReferralInvite` attribution.

### 6.2 `P1` Scale & Enterprise Governance Work Packages
- **WP-P1-1 — Expiry Nudges, Goodwill Governance, Mobile Passes & B2B Pooling (`CLR-004`, `CLR-009`, `CLR-010`, `CLR-013`, `CLR-018`):** 2x multiplier campaigns, `30d`/`7d` expiry reminders (`MKT`), Home `WorkItem` goodwill thresholds, Apple/Google Wallet POS passes, and B2B `CrmAccount` point pooling.
- **WP-P1-2 — Referral Fraud Quarantine, Storefront Hub, Migration & IFRS 15 GL (`CLR-017`, `CLR-019`, `CLR-020`, `CLR-023`, `CLR-024`):** Household/alias referral fraud detection, `ComLiabilitySnapshot` -> `FinJournalEntry` accounting close, cohort ROI analytics, shopper loyalty hub APIs, and legacy balance migration.

### 6.3 `P2` Adjacent & Grounded AI Work Packages
- **WP-P2-1 — Gamified Quests, VIP Churn Triggers & AI Economics Simulator (`CLR-005`, `CLR-021`, `CLR-022`):** Multi-step streak challenges, near-upgrade/downgrade `MktCampaign` triggers, and grounded liability/margin rule simulation in `projectChannelMessage`.

---

## 7. Roles, Permissions & Field-Level Governance

| Role | Permitted Actions | Restricted / Field-Level Boundaries |
| :--- | :--- | :--- |
| **Retention / Loyalty Marketer** | Configure `ComEarningRule`s, `ComLoyaltyTier` perks, `ComRewardOffer`s, 2x multiplier campaigns, and triage `ComReferralInvite` queues. | Cannot mutate historical `ComLoyaltyTransaction` rows, bypass goodwill approval caps, or post `ComLiabilitySnapshot` GL journals. |
| **Customer Support Agent (`SUP`)** | View member balances/ledger, resend reward codes, and issue goodwill points up to `goodwillApprovalThresholdPts` with mandatory `SupTicket` reference. | Grants above threshold automatically pause pending Manager approval via Home `WorkItem`; cannot edit program valuation rates. |
| **POS Store Associate** | Scan `posPassBarcode` or lookup mobile via `<rapider-phone-input>`, view available rewards, and execute atomic POS redemptions. | Read-only on back-office program rules, referral queues, and financial liability ledgers. |
| **Corporate Controller / Finance** | Generate, audit, and `Post GL Journal` on `ComLiabilitySnapshot`s; configure SSP point valuation and breakage assumptions. | Cannot alter marketing tier graphics or manually grant customer points. |

---

## 8. Technical APIs, Guarded Commands, Events & `requiredWorkflows`

### 8.1 Guarded Domain Commands
All commands enforce `idempotencyKey`, `correlationId`, and `expectedVersion`:
- `com.loyalty.recordPendingOrDirectEarn` — Evaluates `ComEarningRule`s + `ComLoyaltyTier.earnMultiplier` and appends `ComLoyaltyTransaction`.
- `com.loyalty.reserveRedemption` — Atomically moves `pointsLocked` from `availablePoints` to `reservedPoints` with TTL lock (`ComRewardRedemption`).
- `com.loyalty.commitOrReleaseRedemption` — Commits FIFO point lot consumption on order/POS capture or restores `availablePoints` on cart abandonment.
- `com.loyalty.processReturnAdjustment` — Claws back refunded earn points, restores redeemed points, or preserves balances on even `#130` exchanges.
- `com.loyalty.closeLiabilityPeriod` — Computes `Decimal128` IFRS 15 deferred liability & breakage and dispatches `FinJournalEntry` creation.

### 8.2 Domain Events Published & Consumed (Kafka)
- **Published:** `com.loyalty.member_enrolled`, `com.loyalty.points_earned`, `com.loyalty.points_redeemed`, `com.loyalty.tier_upgraded`, `com.loyalty.points_expiring_soon`, `com.loyalty.referral_quarantined`, `com.loyalty.liability_posted`.
- **Consumed:** `ops.order.captured` (`ordermanagement`), `com.shipment.delivered` (`#127`), `com.pos.transaction_completed` (`pos`), `com.subscriptions.renewal_succeeded` (`subscriptions`), `com.reviews.review_verified_published` (`#128`), `com.returns.refund_processed` / `com.returns.exchange_completed` (`#130`).

### 8.3 `requiredWorkflows` (Declared in `app.manifest.json`)
1. `wf-loyalty-pending-unlock-and-tier-eval` — Daily/hourly sweep promoting matured `EARN_PENDING` lots to `availablePoints` and evaluating rolling/calendar `ComLoyaltyTier` upgrades and grace-window downgrades.
2. `wf-loyalty-reservation-ttl-reaper` — Releases expired `RESERVED` `ComRewardRedemption` locks from abandoned carts within 15 minutes.
3. `wf-loyalty-expiry-nudge-and-fifo-breakage` — Dispatches `30d`/`7d` pre-expiry reminders via `MKT` and writes `EXPIRE_BREAKAGE` FIFO ledger entries upon expiry.
4. `wf-loyalty-goodwill-and-referral-governance` — Routes oversized goodwill grants and flagged self-referrals to Rapider Home `WorkItem`s.

### 8.4 Grounded Rapider AI Governance
- AI loyalty economics simulator grounds projections strictly in workspace `OpsCustomerOrder` frequency, gross margins, and `ComLoyaltyTransaction` redemption cohorts—citing exact sample sizes and `ComLiabilitySnapshot` baselines.
- AI never alters point valuations, approves quarantined fraud referrals, grants goodwill points, or posts GL journals without explicit human confirmation.

---

## 9. Security, Privacy, Compliance & Non-Functional Requirements

- **Financial Sub-Ledger Integrity (IFRS 15 / ASC 606 & SOC 2):** `ComLoyaltyTransaction` is strictly append-only immutable; `availablePoints + reservedPoints` must deterministically equal the sum of committed ledger deltas at all times; `ComLiabilitySnapshot` records are retained for 7 years.
- **FTC & Consumer Protection Transparency:** Point expiration terms, tier qualification rules, and star-neutral review earning rules are surfaced transparently; pre-expiration notices fire prior to point forfeiture to comply with regional gift/loyalty consumer statutes.
- **Privacy (GDPR / CCPA):** Member PII remains centralized in `CrmContact`; opt-out / erasure requests close `ComLoyaltyMember` cleanly while de-identifying historical ledger rows needed for statutory financial reconciliation.
- **Performance, Accessibility & Responsive UX:** Checkout/POS `reserveRedemption` APIs execute in `< 50ms` P95; WCAG 2.2 AA accessible sliders, contrast-enforced `#ffffff !important` primary/danger buttons, and responsive views across `390px`, `768px`, and `1440px`.

---

## 10. Deterministic Acceptance Criteria (14 Testable Criteria)

1. **Sidebar Section Threshold:** All 3 visible sidebar sections (`Program & Members`, `Rules & Referrals`, `Finance & Analytics`) contain >= 3 visible items (`3, 3, 3`), while `member-detail`, `transaction-detail`, and `liability-detail` set `displayOnMenu: false`.
2. **SWR & Clean Query Compliance:** Every page mount uses `findSWR` / `countSWR` without redundant `isDeleted` API query clauses and filters `item.isDeleted !== true` defensively in memory.
3. **Active Filter Tags & Clear All:** Searching or filtering on `members`, `earning-rules`, `rewards`, `referrals`, `transactions`, or `liability-accounting` displays `#activeFilterTagsBar` with escaped chips and working `Clear all`.
4. **Table Action & Click-Through Standard:** Zero `View` buttons exist in `Actions`; Member `#`, Transaction `#`, and Snapshot `#` navigate cleanly to detail views and `Back` restores filter state; row actions strictly use icon+text `Edit` and icon-only `Delete`.
5. **Drawer Lifecycle & `finally` Reset:** Saving/cancelling rule, tier, reward, or goodwill drawers auto-closes the container, resets button state in `finally`, invalidates SWR caches, and updates UI views optimistically.
6. **Pending Holdback & Return Clawback Invariant:** Earned purchase points enter `pendingPoints` until `unlockAt`; if `#130` emits a full refund beforehand, `CANCEL_PENDING` zeroes the pending points without inflating `availablePoints`.
7. **Even Exchange Point Preservation:** Receiving `com.returns.exchange_completed` for an even size/color swap claws back `0` earned points.
8. **Atomic Concurrent Reservation Guard:** Two simultaneous `com.loyalty.reserveRedemption` requests for `1,000` points against a member with `1,200 availablePoints` deterministically succeed on the first and reject the second (`INSUFFICIENT_AVAILABLE_POINTS`) via optimistic `expectedVersion`.
9. **FIFO Lot Consumption:** Redeeming `300` points against two earn lots (`Lot A: 200 pts expiring Nov 1`, `Lot B: 500 pts expiring Dec 31`) deterministically consumes `200` from `Lot A` (`remainingLotPoints = 0`) and `100` from `Lot B` (`remainingLotPoints = 400`).
10. **Self-Referral Fraud Quarantine:** A referral where `friendEmailNormalized` or normalized shipping address matches the advocate transitions `ComReferralInvite` to `QUARANTINED_FRAUD` and raises a Home `WorkItem`.
11. **IFRS 15 `Decimal128` Liability Balance:** `ComLiabilitySnapshot` computes exact `Decimal128` `netClosingLiability = grossDeferredLiability * (1 - estimatedBreakagePct / 100)` and becomes immutable once `POSTED_GL`.
12. **Custom Elements & Dialog Ban:** `<rapider-kanban>` powers the VIP tier board, `<rapider-phone-input>` handles POS/member mobile lookup, primary/danger buttons enforce `#ffffff !important` white text, and zero `window.alert`/`confirm`/`prompt` calls exist.
13. **Dark & Light Theme Fidelity:** All 12 pages pass `validate_theme` contrast checks in dark and light modes.
14. **6-Pillar E2E Expectations Coverage:** `e2e/expectations.json` covers all clickable actions, `findSWR`/`countSWR` reads, click-through routes, theme checks, mutation payloads, and zero console/page errors.
