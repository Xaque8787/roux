# Roux rewrite decisions

This log records the restaurant owner's decisions during the rewrite interviews. A confirmed decision supersedes conflicting text in the linked blueprints. An open question or an example is not an implementation requirement.

The interviews follow the 18 sections of the audit of [Roux 1.0.7](https://github.com/Xaque8787/roux/tree/31fee45f92586ab41b3f0cc93e1022d172fe177e) and the [original proposal](https://github.com/Xaque8787/roux/tree/4c869bbfb959856790ecd1c0b084e7f892016ebd/rewrite). For each resolution, record the rule, the restaurant practice behind it, any exceptions, and an example with an expected result that can be tested.

## Confirmed before the interviews

### R01 — Remove automated vendor price synchronization

Automated vendor price collection (F5) is out of scope. Omit vendor website logins, the browser step builder, scheduled price pulls and the bundled Playwright/Chromium runtime. Remove F5 from release planning and from the Raspberry Pi memory budget.

This supersedes F5 in the [backlog](99-feature-backlog.md) and the F5 portions of D7, D10, D16, D17 and the rollout plan in the [overview](00-overview.md). In the [schema](01-database-schema.md), remove F5-only dependencies when revising the design. Vendor items and price history have independent uses for costing and ordering.

**Open.** How staff maintain prices, which remaining job first needs scheduling, and which platforms to support. Dropping F5 does not by itself change the supported architectures or cancel backups or email reports.

### R02 — Embed Iroh in Roux and mobile clients

Plan for Iroh in Roux itself and in Android and iOS client apps. The Android app will be packaged as an APK. This replaces the GitHub Pages and browser WASM approach in [F3](99-feature-backlog.md) and [overview section 6](00-overview.md). The owner is developing an Iroh framework that can inform this design.

**Open.** How the framework integrates with Roux, how devices pair and lose access, what each remote role can do, how clients recover after disconnection, and how mobile releases are distributed. No change to the local web interface or launch timing was requested.

## Interview sequence

| Session | Focus | Status |
|---|---|---|
| 1 | Scope of the restaurant and the first release | Open |
| 2 | How the kitchen uses Roux during a shift | Pending |
| 3 | What to preserve, replace or retire | Pending |
| 4 | Architecture and device requirements | Pending |
| 5 | Nested prep, count timing, corrections and historical records | Pending |
| 6 | Units, conversions, precision and pricing | Pending |
| 7 | Recipes, batches, yields, dishes and labor | Pending |
| 8 | Inventory days, task lifecycle and reports | Pending |
| 9 | Stock, ordering, deliveries and receiving | Pending |
| 10 | Permissions and shared kitchen devices | Pending |
| 11 | Simultaneous work, live updates and reconnects | Pending |
| 12 | Data relationships, identifiers, archiving and deletion | Pending |
| 13 | Raspberry Pi hardware and performance | Pending |
| 14 | Mobile Iroh access, backups and scheduling | Scope updated by R01 and R02 |
| 15 | Release, existing installations and rollback | Pending |
| 16 | Examples and acceptance tests | Pending |
| 17 | Implementation order | Pending |
| 18 | Remaining decisions and schema approval | Pending |
