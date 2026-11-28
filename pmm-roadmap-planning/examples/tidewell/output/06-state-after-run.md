# State saved after run 4 (28 Nov 2026)

Fictional data. Saved at the end of the run so the next run can compare against it.

## Snapshot

| ID | Item | Status | Target | Label | Scope note |
|---|---|---|---|---|---|
| TW-101 | Invoice reminders | Beta | Q4 | client-safe | Automatic chasers for late invoices |
| TW-114 | Tax pot | Building | Q2 | client-safe | Sole traders at launch. Limited companies deferred |
| TW-122 | Multi-currency accounts | Approved | none | client-safe | GBP, EUR, USD |
| TW-130 | Accountant access | Exploring | none | internal-only | Read-only sharing with an accountant |
| TW-087 | Receipt scanning | Beta | Q4 | client-safe | Photo to expense |
| TW-099 | Mileage tracking | Parked | none | client-safe | Automatic trip logging |
| TW-141 | CSV export fix | Building | Q4 | client-safe | Fix: export drops decimals |
| TW-160 | Team seats | Exploring | none | internal-only | Multiple users on one account |

## Item ledger

| ID | Full plan | Early check | Notes |
|---|---|---|---|
| TW-101 | Built in run 2, accepted | n/a | Moved to Beta. No refresh needed |
| TW-114 | **Built in run 4, accepted** | Declined in run 3 | Sections A, B, C drafted. D left to PMM |
| TW-122 | Not asked yet | **Run in run 4** | Full plan will be offered if it reaches Building |
| TW-130 | Not asked yet | Not asked yet | Internal-only |
| TW-087 | Not asked yet | Not asked yet | |
| TW-099 | Not asked yet | Run in run 2 | **Parked in run 4.** If it returns to Approved or Building, the skill flags it and asks whether to refresh rather than assuming |
| TW-141 | Not asked | n/a | Bug fix. Never triggers a plan |
| TW-160 | Not asked yet | Not asked yet | Internal-only |

## What the ledger prevents

- Asking about the full plan for TW-114 again next run. It is built.
- Treating the run-3 "no" on TW-114's early check as a "no" to the full plan. Each trigger is recorded separately.
- Regenerating a plan for TW-101 because it changed status. Minor and non-trigger moves never regenerate plans.
