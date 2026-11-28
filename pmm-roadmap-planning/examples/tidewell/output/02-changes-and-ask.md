# Steps 2 to 4: detect changes, stage check, summary and ask

Fictional data. Compared against `inputs/state-after-run-3.md`.

## Step 2: changes since run 3 (both views)

### TW-114 Tax pot

- **Technical:** status Approved → Building. Target Q1 → Q2. Scope note changed from "Sole traders and limited companies" to "Sole traders at launch. Limited companies deferred".
- **Plain English:** Engineering has started building Tax pot. It will help sole traders set money aside for tax automatically. It is now expected a quarter later than before, and it will launch for sole traders first. Limited companies come later.

### TW-122 Multi-currency accounts

- **Technical:** status Exploring → Approved. No target.
- **Plain English:** The team has agreed to build multi-currency accounts but has not started and has not committed to a date.

### TW-101 Invoice reminders

- **Technical:** status Building → Beta. Released to first 200 beta users.
- **Plain English:** Invoice reminders are now with a small group of real customers for testing.

### TW-099 Mileage tracking

- **Technical:** status Approved → Parked. Target Q1 removed. Note: "Deprioritised for Tax pot. Revisit Q3".
- **Plain English:** Mileage tracking has been paused. There is no current plan to build it this half.

### Minor updates (no action needed)

- **TW-141 CSV export fix** (new, bug fix): exports were dropping decimal places. Being fixed.
- **TW-087 Receipt scanning:** a bug where scans failed on crumpled receipts has been fixed. Still in Beta.
- **TW-130 Accountant access:** two user interviews were added. Still Exploring. Internal-only.
- **TW-160 Team seats** (new, internal-only): early idea for several users on one account. Still Exploring.

### Patterns noticed

- TW-114's target slipped one quarter in the same update that narrowed its scope. Observation only: the two may be related.

## Step 3: stage check

| Item | Status | Meets | Significance |
|---|---|---|---|
| TW-114 Tax pot | Building | Full-plan trigger. No plan built. | Material |
| TW-122 Multi-currency | Approved | Early-check trigger. Not asked before. | Material |
| TW-101 Invoice reminders | Beta | Neither. Plan already exists. | Material |
| TW-099 Mileage tracking | Parked | Neither. | Material (dropped) |
| TW-141 CSV export fix | Building | Full-plan trigger, but a bug fix. | Minor |
| TW-087 Receipt scanning | Beta | Neither | Minor |
| TW-130 Accountant access | Exploring | Neither | Minor |
| TW-160 Team seats | Exploring | Neither | Material (new), internal-only |

TW-141 is at the trigger status, but bug fixes never trigger a plan, so it gets no question.

TW-114's earlier "no" was for the *early check*. It does not carry over to the full plan, so the skill asks again.

## Step 4: summary and ask (one batched message)

> **Two questions for you this round.**
>
> 1. **Tax pot (TW-114)** has reached your trigger status, Building, and has no plan yet. The target also slipped to Q2 and launch scope narrowed to sole traders. Want the full action plan?
> 2. **Multi-currency accounts (TW-122)** has reached Approved. Want an early check (demand evidence and competitor context)?
>
> Everything else gets a one-line summary and no question. Mileage tracking was paused, so I will flag it for you in the review.

## PMM reply

> Yes to both. For the plan, draft strategy and positioning, the feedback synthesis and sales enablement. I will do the external content myself.

The skill proceeds. The two replies are recorded in the ledger (see `output/06-state-after-run.md`).
