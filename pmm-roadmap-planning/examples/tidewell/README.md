# Sample run: Tidewell (fictional)

This folder shows one full run of the PMM Roadmap Planning skill, start to finish, so you can see what it produces without installing anything.

**Everything here is invented.** Tidewell, its roadmap, its customers, its call recordings, its competitors, its prices and its quotes are all made up. Nothing is taken from a real company. The competitor facts and customer quotes in particular are illustrations of the *format* the skill produces, not evidence about any real market.

## The scenario

Tidewell is a fictional UK money app for freelancers and small business owners. The PMM briefs two internal teams, sales and CS, every two weeks. This is the fourth run, so a snapshot and item ledger from run three already exist.

The roadmap lives in Linear. Tidewell's own statuses are:

`Exploring → Approved → Building → Beta → Live`, plus `Parked`.

The PMM's setup choices (see `output/01-setup.md`):

- Full action plan triggers at **Building**.
- Early check triggers at **Approved**.
- Change view: **both** (technical, then plain English).
- Client-ready version: **yes**, derived from the internal brief.

## What happens in this run

| Item | Move | What the skill does |
|---|---|---|
| Tax pot | Approved → Building | Asks about a full action plan. PMM says yes. |
| Multi-currency accounts | Exploring → Approved | Asks about an early check. PMM says yes. |
| Invoice reminders | Building → Beta | Summary only. A plan already exists from an earlier run. |
| Mileage tracking | Approved → Parked | Summary, plus a flag: it may already have been mentioned to clients. |
| CSV export fix | New, Building | One-line summary. A bug fix never triggers a plan. |
| Receipt scanning, Accountant access | Notes only | One-line summaries. |
| Team seats | New, Exploring, internal-only | One-line summary. Kept out of the client version. |

## Testing it yourself in Linear

The roadmap in `inputs/roadmap-today.md` can be recreated in a Linear workspace. Linear's default statuses differ from Tidewell's, so `inputs/state-after-run-3-linear.md` gives the mapping, the saved state from the previous run, the setup answers to use, and the result to expect.

## Read in this order

1. `inputs/state-after-run-3.md`: what the skill remembers from last time.
2. `inputs/roadmap-today.md`: what the roadmap tool shows now.
3. `output/01-setup.md`: connection check, auto-detection, the seven questions.
4. `output/02-changes-and-ask.md`: change detection, stage check, and the yes or no questions.
5. `output/03-early-check.md`: demand evidence and competitor context for one item.
6. `output/04-action-plan.md`: the full action plan for another item.
7. `output/05-briefs-and-flags.md`: internal brief, client-ready version and the flag list.
8. `output/06-state-after-run.md`: what the skill saves for next time.
