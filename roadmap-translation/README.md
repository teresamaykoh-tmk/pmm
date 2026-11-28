# Product Marketing Roadmap Planning Skill

A Claude skill that helps a product marketing manager turn roadmap changes into reviewed, plain-English briefs for sales and CS, and decide which features are worth a full launch plan before any effort is spent on one.

**For PMMs only.** Every output is a draft. The skill never sends anything to anyone.

## In 30 seconds

- **The problem:** roadmaps change constantly, and sales and CS need an accurate, plain-English version. The PMM translates by hand, and either over-promises, runs late, or builds launch plans nobody needed yet.
- **The approach:** a stage-aware workflow with two human checkpoints. It does work only after a yes, borrows the company's own statuses and voice, and never sends anything.
- **What to look at:** [The thinking behind it](#the-thinking-behind-it) and [Decisions I reversed](#decisions-i-reversed-and-why) show the reasoning. [`examples/tidewell/`](examples/tidewell/) shows a full run on a fictional fintech.
- **How far it has been tested:** run end to end against a Linear workspace populated with the fictional sample data. Not tested on a real team's roadmap, and not tested on Jira, Notion or Asana.

---

## The problem

Engineering tracks work in one language. Sales and CS need another. The PMM sits in the middle and translates, usually by hand, on a cycle that never really stops.

What goes wrong in practice:

- Roadmaps move in **scope** as often as in dates. Items get added, dropped or reprioritised, and not every status change means the same thing.
- A feature in "proposed" and a feature "in build" are very different promises, but they can look the same in a status column.
- Sales repeats whatever it last heard. If a date or a capability gets garbled on the way, the PMM finds out from a customer.
- Launch work (positioning, enablement, proof of demand) needs lead time. If the PMM starts when the feature ships, they are already late.
- The opposite failure also happens: every ticket update triggers a pile of work nobody needed yet.

This skill is built around those failure modes.

## What it does

1. **Connects to your roadmap tool** (Linear, Jira, Notion, Asana, or others) through MCP, and checks the connection works before doing anything else.
2. **Detects what changed** since the last run: new items, status moves, dropped items, scope changes, and slow-burn patterns such as an item slipping across several runs.
3. **Sorts every item by stage**, using your tool's own statuses. No imposed framework.
4. **Shows you a summary and asks yes or no** before spending effort: a full launch action plan for items at your trigger status, an optional early check for items at an earlier one. Minor updates like bug fixes get a one-line summary and no question.
5. **Pauses for your review** before anything is drafted for other teams.
6. **Drafts briefs** for sales and CS (and, optionally, a client-ready version) in your organisation's own voice, with a flag list of things worth a second look.
7. **Stops.** You edit and send.

```mermaid
flowchart TD
    A[Setup, once: connect, confirm, ask] --> B[1. Pull updates]
    B --> C[2. Detect changes]
    C --> D[3. Stage check]
    D --> E[4. Summary and ask: yes or no]
    E -->|Yes at early status| F[Early check: demand proof, rivals]
    E -->|Yes at plan status| G[Full action plan: you pick what is drafted]
    E -->|No, or other items| H[Summary only]
    F --> I[5. PMM checkpoint: review and correct]
    G --> I
    H --> I
    I --> J[6. Draft briefs and flag list]
    J --> K[7. PMM checkpoint: edit, then send yourself]
```

## The thinking behind it

This is a PMM workflow turned into a system. Each design decision maps to something that goes wrong in real roadmap communication.

### 1. Stage decides effort

Not every roadmap update deserves the same response. A bug fix needs a line in a summary. A feature that has just entered build needs positioning, enablement and proof of demand, and it needs them *now*, because those take weeks. The skill ties effort to stage, so the PMM gets neither flooded by plans for trivial updates nor caught late on launches that matter.

### 2. The tool's statuses are the source of truth

Every company names its stages differently, and some have three where others have six. A fixed model would be wrong for most of them. The skill reads the statuses that already exist and asks the PMM one thing only they can answer: which of those statuses should trigger a full plan, and which (if any) an early check. The stage framework is theirs, not mine.

### 3. Detect first, ask second

Setup is split into two phases. Phase one verifies the roadmap connection. Phase two reads everything that can be read (statuses, product, buyers, teams) and asks the PMM to confirm. What is left to ask is the short list of things only a human knows. A tool that needs twenty answers to start does not get used.

### 4. A yes is required before expensive work

Full plans and research cost time and tokens. The skill shows a summary and asks a plain yes or no. A "no" is remembered, so the PMM is not asked again unless something major changes, such as an item dropping out of build and coming back. Safe defaults beat automation that nobody asked for.

### 5. Plan first, generate by choice

When a plan is approved, the skill produces the plan, a map of everything the PMM should prepare. It then asks, section by section, whether to draft the content or leave it to the PMM. Some PMMs want a first draft. Others have a template, an agency or a strong view. The skill supports both.

### 6. Human checkpoints before anything leaves the PMM's hands

There are two. The first is after synthesis, before any brief is drafted. The second is after drafting, before anything is sent. The skill is built on the idea that the PMM owns the message. Its job is to remove the legwork, not the judgement.

### 7. The client version is derived, never rewritten

The internal brief is the source. The client-ready version is generated from the approved internal one, with softer timing, benefits first, and no codenames or internal-only items. Because the two share one source, they cannot drift apart.

### 8. A flag list instead of a rulebook

Rather than forcing every team to write "never say" rules, the skill flags things for the PMM to review: a date on an unconfirmed item, a proposed feature described as planned, capability claimed beyond what the product team confirmed, an internal-only item in a client draft, and dropped items that clients may already have heard about. The PMM decides. The skill makes sure they see it.

### 9. It fails loudly, not quietly

If the connection is missing, access is denied, or a read comes back empty, the skill says exactly that, says what to fix, and retries. It never invents statuses, quotes or competitor facts. A confident wrong answer is worse than no answer in this role.

### 10. Borrow the voice, do not ask for it

Organisations already have tone-of-voice and messaging guidelines. The skill uses them if they are available, rather than re-asking in setup and producing something off-brand.

## Decisions I reversed, and why

The first design was simpler and more rigid. These changes came from asking who actually uses the tool and what it costs them.

| First idea | What I changed it to | Why |
|---|---|---|
| A fixed set of six roadmap stages | Use whatever statuses the connected tool has | Every company names and counts stages differently. A fixed model is wrong for most of them. |
| Per-status "never say this" rules for sales | A flag list for the PMM to review | The PMM owns the message. A rulebook makes setup heavier and pretends the tool decides what sales can say. |
| Ask the PMM to type in their statuses | Read them from the tool and ask for a confirmation | Manual setup is where tools like this die. |
| Ask about tone and jargon in setup | Use the organisation's own messaging and tone skills | Those already exist, and re-asking produces off-brand drafts. |
| Ask how often the roadmap changes, and how often to run | Run on demand, with a schedule as an optional add-on | Neither answer changes the workflow. Fewer questions, same result. |
| Build the plan automatically at the trigger status | Ask a yes or no first | A plan nobody needs yet wastes the PMM's attention and tokens. |
| Synthesise every item, then sort by stage | Sort by stage first | Synthesising everything wastes effort on items that only need one line. |
| A single "no" ends the conversation about an item | Record each trigger separately | Declining an early check should not block a later full plan. |

Not changed, because it was right from the start: nothing is sent automatically. This is a PMM tool, and every output is a draft for review.

## What it covers in the full action plan

The plan follows the way a launch is actually prepared:

| Section | What is in it |
|---|---|
| **Strategy and positioning** | Value propositions, talking points, product narrative, positioning and messaging framework, launch brief (plan, rollout timing, channels), internal PMM roadmap, promotional activities and milestones, buyer persona and journey mapping, competitive intelligence (who has the capability, feature and pricing benchmarks, threat analysis) |
| **Customer feedback synthesis** | Themes and direct quotes from roughly the last ten client conversations that mention the feature, drawn from connected call-recording tools, as proof of demand |
| **Sales enablement** | Pitch deck outline, one-pager, objection handling, playbook, demo script |
| **External launch and growth content** | Landing page and web copy, case studies, customer stories, thought leadership, campaigns |

## PMM skills this encodes

- Roadmap translation and cross-functional communication
- Positioning and messaging
- Go-to-market and launch planning, including lead-time awareness
- Sales enablement
- Competitive intelligence and market analysis
- Voice-of-customer and proof-of-demand gathering
- Expectation setting: what to say, and when not to say it

## How I would know it works

These are the measures I would track on a real team. I have not collected any, because the skill has only been run on sample data.

- Time from a roadmap change to sales and CS being briefed.
- Share of launches where enablement material was ready before beta.
- Cases where a date was quoted for an item that was not confirmed.
- How much of each draft the PMM keeps, which shows whether the drafts are useful or just noise.
- Full plans built and never used. This number should fall as the yes or no question does its job.

## Limitations and risks

- **It is only as good as the roadmap data.** Stale statuses or empty notes produce weak briefs. The checkpoints and the flag list exist to catch this, but they do not remove it.
- **Demand evidence is a sample.** Ten conversations show that a need exists, not how large it is. The skill says so in its output.
- **Competitor facts can be out of date.** The skill cites sources and marks confidence, and leaves verification to the PMM.
- **Quotes must be real.** The skill is instructed never to invent or paraphrase a quote as a direct one. If no recording tool is connected, it says so and does not fill the gap.
- **A wrong trigger choice gives wrong timing.** If the PMM picks a late status for full plans, lead-time risk goes up. The skill warns about this, but the choice is theirs.
- **Narrow testing.** Tested against Linear, on fictional data. Other tools and real roadmaps may behave differently.

## Setup

1. Add `SKILL.md` to your Claude skills.
2. Connect your roadmap tool through MCP. If it is not connected, the skill will stop and walk you through it.
3. Optionally connect call recordings (for example Gong or Granola), docs and chat. These feed demand evidence and auto-detection.
4. Run it. It reads your statuses, shows what it found, and asks seven short questions:
   - Which workspace or project to read
   - Which items are internal-only versus client-safe
   - Technical, plain English, or both for the change view
   - Which status triggers the full action plan
   - Which status, if any, triggers the early check
   - Whether to also draft a client-ready version
   - Where drafts are saved for your review

## Repo structure

```
roadmap-translation/
├── SKILL.md              # The skill's instructions
├── README.md             # This file
└── examples/
    └── tidewell/         # A full sample run with a fictional fintech
        ├── README.md     # Scenario and reading order
        ├── inputs/       # Saved state from the last run, and today's roadmap
        └── output/       # Setup, changes, early check, action plan, briefs, flags, new state
```

## See it in action

`examples/tidewell/` walks through one full run for a fictional UK money app: change detection, the stage check, the yes or no questions, an early check, a full action plan, internal and client-ready briefs, the flag list, and the state saved for next time. Start with its README.

## Status

v0.1. The design and instructions are complete. The skill has been tested against a Linear workspace populated with the fictional Tidewell sample data (not a real team's roadmap), and the sample run in `examples/tidewell/` shows the intended output. All sample data in this repo is invented: the company, customers, call quotes, competitors and prices are fictional.

Because Linear's default statuses differ from the sample's, the test used Linear's own: Backlog, Todo, In Progress, In Review, Done and Canceled. The mapping is in `examples/tidewell/inputs/state-after-run-3-linear.md`.

## Possible next steps

- Scheduled runs (for example a morning brief saved for review), by wrapping the skill in an agent
- Sample runs for Linear, Jira and Notion
- A lighter "weekly digest" output for leadership

## About

Built by Teresa Hlaing, a product marketing manager based in London, with Claude Code. I designed the workflow and decision rules. The aim was a tool that respects how PMMs actually work: lots of moving parts, high stakes when messaging goes wrong, and a constant need to translate between teams.

## License

All rights reserved. See the `LICENSE` file in the repo root. If you would like to reuse or adapt this, get in touch through my GitHub profile.
