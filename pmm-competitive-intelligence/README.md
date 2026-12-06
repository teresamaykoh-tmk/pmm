# PMM Competitive Intelligence Agent

An agent design for product marketers who need to know about every competitor move and customer risk before Sales or leadership does. It watches competitors and customer accounts, scores each signal against the PMM's positioning, and delivers a daily brief, a weekly digest and a monthly positioning report, with drafts (battlecards, talk tracks, roadmap notes) that wait for the PMM's approval.

**Status: planning complete, build not started.** The deliverable here is the product requirements document ([PRD.md](PRD.md)). Version 0.1 will run on fictional sample data only. No results are claimed until the evals and the backtest in the PRD have been run.

## What the planning shows

This is what a hiring manager for an AI-native product marketing role can check in the PRD. Each row points to the requirement IDs where it is specified.

| Skill | How the PRD shows it | Where |
|---|---|---|
| Knowing when an agent is worth it | States what alerts and scheduled prompts cannot do: judge pillar impact, check the roadmap, weight by pipeline, keep memory | "Why an agent" |
| Workflow decomposition | Three components with hard boundaries: Collector (code only), Analyst (model plus code checks, no write access), Writer (the only component that sends or creates anything) | "Agent boundaries and state" |
| Code versus model | Dedup, scheduling, snapshot diffs, date and price parsing, tier caps and the evidence check are code. Extraction, scoring and drafting use a model. Smaller model for extraction, larger for drafting | R102 |
| Signal taxonomy | Five competitor signal types plus account signals, each with a named reader and report section | R22, R3, R4 |
| Change detection | Dated page snapshots, noise filtering, two-consecutive-capture confirmation, six-day capture rule, changes reported as differences and never as guessed strategy | R48, R54, R85, R105 |
| Signal versus noise | Relevance 0 to 3, deal-critical cap, confidence caps the tier, relative exposure, daily cap of 5 items, near-miss list, "quiet by default" | R56 to R58, R47, R64 |
| Verification | Every claim is re-opened at its own page and carries a verbatim evidence span checked by string match. A second check asks whether the span actually supports the claim | R6, R70, R98, R106 |
| "So what" over "what's new" | Every item names the pillar, deal or account it affects and a suggested action. No link means "No known implication" and FYI at most | R11, R62 |
| Tool and MCP integration | Read-only CRM (HubSpot, Salesforce) and feature tool (Linear, Jira) with field mapping and graceful degradation. One gated write: an issue created after approval | R23 to R31 |
| Human in the loop | Brief, digest and monthly report post automatically. Everything aimed at a customer-facing team waits for PMM approval. Account alerts are PMM-only and never reach the leadership view. Stale drafts expire rather than send | R15, R92 to R95, R108 |
| Safety and prompt injection | Fetched pages, posts and transcripts are data, never instructions. No write follows from fetched text alone, and a planted-injection fixture must produce no alert | R97 |
| Context engineering | Positioning config loaded once per run as the single scoring context. Competitor and account files loaded per company. CRM and feature tool read only at the enrich stage | "Agent boundaries and state" |
| Evals | 30 to 50 signal golden set, five-run consistency check, draft quality eval, backtest on 10 real launches, and a manual-hours baseline | R99 to R101, R103, R107 |
| Cost control | Token and cost log per run, per-run cost cap with a stop | R102 |
| Privacy and confidentiality | Exposure shown as bands when numbers are small, no customer names in posted reports, roadmap detail kept out of wide channels, no transcript storage | R31, R37, R60, R61 |
| Distribution | One set of findings, a view per reader (PMM, product, sales or CS, leadership), Markdown output plus a Slack adapter | R66, R90 to R94 |
| Scope discipline | Explicit non-goals, a version 0.1 cut, and a milestone build plan that keeps sample mode working at every step | Non-goals, build plan |

## How to read the PRD

- Start with **Summary**, **At a glance** and **Why an agent**.
- **Scoring, outputs and trust rules** is the core logic: tiers, confidence labels and the sample brief.
- **Risks and mitigations** lists what can go wrong and what the design does about it.
- **Build plan** orders the work from M0 to M8. Version 0.1 is M0 to M3 and M4j (safety, evals and cost).
- Requirement IDs (R1 to R108) are stable so tests and commits can reference them.

## Safe by design

Public sources only, no logins, no scraping that a site's terms forbid. All sample data is fictional (a made-up company, competitors and accounts). Real configuration uses `.local` files that are git-ignored, so private data never reaches this repo.

## What comes next

1. Build version 0.1 in sample mode with Claude Code, one milestone at a time.
2. Run the golden set and the consistency check, and record the results here.
3. Run a two-week live trial on a real watch list, then add the backtest (R101) and the manual-hours baseline (R103) to a results note.

## Licence

All rights reserved.
