# Setup (shown for reference; in a real project this happens once)

Fictional data.

## Phase 1: connection check

- Roadmap tool: Linear, connected through MCP. Read test: pulled 3 items successfully.
- Call-recording tool: connected. Read test passed.
- Docs and chat: docs connected, chat not connected. Team inference will use docs only.

If any check had failed, the skill would have stopped here and said exactly what failed (no connection, no access, or an empty read), what to fix, and then retried. It would not have guessed.

## Phase 2: what the skill detected

Shown to the PMM to confirm. The PMM confirmed all three.

- **Statuses, used as they are:** Exploring, Approved, Building, Beta, Live, Parked. Six statuses, no mapping to a standard model.
- **Product and buyers:** Tidewell, a UK money app. Buyer types found in the product docs: freelancers, sole-trader small business owners, and accountants who advise them.
- **Teams briefed:** Sales and CS.

## Phase 2: the seven questions

| # | Question | Answer |
|---|---|---|
| 1 | Which workspace or project? | Linear workspace "Tidewell", project "Product roadmap" |
| 2 | Which items are internal-only? | Anything labelled `internal-only` in Linear |
| 3 | Technical, plain English, or both? | Both, technical first |
| 4 | Status that triggers the full action plan? | Building. The skill added one note: plans started at Building leave about a quarter of lead time, which is workable for Tidewell's two-quarter cycles. |
| 5 | Status that triggers the early check? | Approved |
| 6 | Also draft a client-ready version? | Yes |
| 7 | Where are drafts saved? | `/Drafts/Roadmap briefs/` |

## Saved config

```
pmm-roadmap-planning.config.md

tool: Linear
project: Tidewell / Product roadmap
statuses: Exploring, Approved, Building, Beta, Live, Parked
full_plan_trigger: Building
early_check_trigger: Approved
change_view: both (technical first)
client_version: yes
internal_only_label: internal-only
drafts_location: /Drafts/Roadmap briefs/
briefed_teams: Sales, CS
```

Not asked, by design: tone of voice and jargon (the skill uses Tidewell's own messaging and brand documents), and how often to run (on demand).
