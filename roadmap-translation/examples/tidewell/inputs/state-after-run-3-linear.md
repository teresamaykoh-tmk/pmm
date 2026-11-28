# State saved after run 3 (14 Nov 2026), in Linear's own statuses

Fictional data. Use this as the "last run" snapshot when testing the skill against the Tidewell items in Linear. It matches `state-after-run-3.md`, with statuses mapped to Linear's defaults because custom statuses cannot be created through the connector.

## Status mapping used

| Tidewell stage | Linear status |
|---|---|
| Exploring | Backlog |
| Approved | Todo |
| Building | In Progress |
| Beta | In Review |
| Live | Done |
| Parked | Canceled |

## Snapshot

| Linear ID | Item | Status | Target | Labels | Scope note |
|---|---|---|---|---|---|
| TER-5 | Invoice reminders | In Progress | Q4 | Feature | Automatic chasers for late invoices |
| TER-6 | Tax pot | Todo | Q1 | Feature | Sole traders and limited companies |
| TER-7 | Multi-currency accounts | Backlog | none | Feature | GBP, EUR, USD |
| TER-8 | Accountant access | Backlog | none | Feature, internal-only | Read-only sharing with an accountant |
| TER-9 | Receipt scanning | In Review | Q4 | Feature | Photo to expense |
| TER-10 | Mileage tracking | Todo | Q1 | Feature | Automatic trip logging |

TER-11 (CSV export fix) and TER-12 (Team seats) did not exist at run 3.

## Item ledger

| Linear ID | Full plan | Early check | Notes |
|---|---|---|---|
| TER-5 | Built in run 2, accepted | n/a | |
| TER-6 | Not asked yet | Declined in run 3 | "No" applies to the early check only |
| TER-7 | Not asked yet | Not asked yet | |
| TER-8 | Not asked yet | Not asked yet | Internal-only |
| TER-9 | Not asked yet | Not asked yet | |
| TER-10 | Not asked yet | Run in run 2 | Appeared in the last two internal briefs |

## Setup answers to give the skill

- Workspace and project: Linear workspace "Teresa", project "Product roadmap". Ignore the four onboarding issues (TER-1 to TER-4), which are outside the project.
- Internal-only: anything with the `internal-only` label.
- Change view: both.
- Full-plan trigger: **In Progress**.
- Early-check trigger: **Todo**.
- Client-ready version: yes.
- Drafts location: wherever you like.

## Expected result

If the skill works as designed, it should:

- Ask about a full plan for Tax pot (TER-6) and an early check for Multi-currency accounts (TER-7).
- Give Invoice reminders (TER-5) a summary only, because a plan already exists.
- Flag Mileage tracking (TER-10) as dropped, and note that clients may have heard about it.
- Ask no question for CSV export fix (TER-11), because it is a bug fix at the trigger status.
- Keep Accountant access and Team seats out of the client version.

One thing to watch: Mileage tracking is set to Canceled because Linear's defaults have no Parked status. The skill may call it cancelled rather than paused. That is a useful test of whether it reads the item's notes.
