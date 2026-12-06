# PRD: PMM Competitive Intelligence Agent

Dec 3, 2026 · @Teresa

## Summary

The PMM Competitive Intelligence Agent is a Claude Code agent that watches a PMM's competitors and customer accounts, scores every signal against their positioning, and delivers a daily brief, a weekly digest and a monthly positioning report, plus draft enablement assets for the PMM to review. It connects to the team's CRM and feature tracker, so product findings arrive gap-checked against the roadmap and weighted by the revenue at stake.

It exists because a product marketer is expected to know about every competitor move and every customer risk before Sales or leadership does, while the signals sit in changelogs, forums, job boards and press. v1 is a portfolio build: it runs on fictional sample data, uses only public sources in live mode, and depends on no employer's data or process.

### At a glance

- **What it is:** an agent that watches a PMM's competitors and customer accounts, scores each signal against the PMM's positioning, and delivers a daily brief, a weekly digest and a monthly positioning report, with drafts for the PMM to approve.
- **Who it is for:** one PMM who owns judgement. Product, Sales, Customer Success and leadership read views of the same findings (R90 to R94).
- **Version 0.1, the first build:** milestones M0 to M3 and M4j (safety, evals and cost) in sample mode: the daily brief, three signal types (product launches and updates, press and industry moves, senior hires and postings), fictional fixtures, and the evals in R97 to R100. Everything else follows in the order of the build plan.

### Why an agent

Alerts and page-diff tools say what changed. They cannot judge whether a change touches a named positioning pillar, check a launch against the roadmap, weight it by open pipeline and renewals, or draft the battlecard line. A scheduled prompt has no memory of what it already reported, no source checks and no review queue. The agent's value is the judgement layer between the change and the PMM's decision, with every claim traceable to a source.

| Decision | v1 choice | Why |
| --- | --- | --- |
| Owner | One PMM, who owns judgement and approval | Accountability stays with the person who knows the positioning |
| Outputs | A leadership brief, product-team findings and enablement drafts from one signal pipeline, on three cadences: a daily brief, a weekly digest and a monthly positioning report | Same evidence, a view for each reader, no duplicate monitoring |
| Watch lists | Competitors and customer accounts, as two core modules | A rival's move and a customer's move need the same pipeline but different actions |
| Signals | Product launches and updates, thought leadership, press mentions and industry moves, forum and review sentiment, senior hires and job postings | Five signal types that together show where a rival is heading |
| Prioritisation | Scored against the PMM's positioning pillars and deal-critical competitors | The brief answers "so what", not "what's new" |
| Trust | Source link and confidence label on every item | A wrong claim in front of executives costs more than a missed one |
| Autonomy | The brief auto-posts; battlecard, talk-track and roadmap drafts wait for PMM approval; account-risk alerts wait for approval too, so nothing reaches Customer Success without the PMM approving it | Only the brief, digest and monthly report post automatically; anything aimed at a customer-facing team waits for a person |
| Watch list growth | Agent proposes new companies with a rationale; the PMM approves | Prevents drift and noise |
| Delivery | Tool-agnostic output layer; Markdown file plus a Slack adapter | Anyone can run it without Slack |
| Runtime | On-demand command, optional schedule | Easy to try, easy to automate |
| Demo | Sample mode (fixtures) and live mode (web) | Reproducible and safe, yet proven on the real web |
| Success | Signal precision, actions taken, missed-signal rate | Measures usefulness, not activity |

## Problem and context

A sole or small-team PMM cannot watch competitors and customers by hand at the pace a market moves, and three failures follow.

1. **Signals are scattered.** A pricing change sits on a website, a strategy shift shows in who a rival hires, and buyer sentiment lives in forums and review sites. Nothing shows them together.
2. **Monitoring is reactive.** The PMM hears about a competitor move when a rep reports a lost deal or a manager forwards a press link. By then the objection is already in the room.
3. **Customer risk is invisible.** A customer announcing its own competing tool, or a champion leaving, is a renewal risk that Customer Success often sees only when the renewal conversation starts.

Generic alerting lists what changed but not whether it threatens a positioning pillar, a live deal or a renewal, or what to do about it. That judgement is the PMM's job, and it is buried under collection work.

The opportunity is an agent that does the collection and first-pass triage, so the PMM spends their time on judgement and action, and the evidence behind every claim is one click away.

## Users and jobs to be done

The PMM is the only user who configures or approves anything; everyone else consumes outputs.

**Core job (PMM):** when a competitor ships, reprices or hires, or a customer shows a risk signal, I want to know within a day what it means for my positioning, deals and renewals, so I can brief the right people before they are surprised.

| Who | Role in the product | What they get | What they do with it |
| --- | --- | --- | --- |
| PMM | Owner: configures, reviews, approves | Scored signals, an approval queue, watch-list proposals | Decides what is true, what matters and what ships |
| Leadership | Consumer | Executive summary of the top priorities (R92) | Spots market shifts without asking |
| Sales | Consumer | Approved battlecard updates and objection talk tracks | Handles new objections in live deals |
| Customer Success | Consumer | Approved account-risk alerts with suggested renewal prep | Goes into renewal conversations prepared |
| Product | Consumer | Gap-checked product findings, draft issues and roadmap input notes | Weighs gaps and opportunities against the roadmap |

## Goals, non-goals and principles

v1 succeeds if a PMM can replace manual monitoring with a five-minute review of one brief, and trust what is in it.

### Goals

1. Replace manual competitor and customer monitoring with a short daily brief, a weekly digest and a monthly positioning report.
2. Surface only signals that matter, scored against the PMM's positioning and deal-critical competitors.
3. Make every claim checkable with a source link and a confidence label.
4. Turn signals into action through draft battlecard updates, talk tracks, draft issues, counter-narratives and roadmap notes.
5. Draft account-risk alerts for the PMM to approve, so Customer Success is warned early when a customer account shows a risk signal.
6. Give Product findings it can act on: each competitor launch checked against the roadmap, with the revenue at stake from the CRM.
7. Let anyone clone the repo and see it work in minutes, with no private data.

### Non-goals for v1

- No win/loss tracker, and no tracking of how competitors appear in AI answers, which dedicated tools do better. Win/loss is planned for later, see Roadmap. Call recordings are optional, see R35 to R40.
- No continuous price tracker or price alerts. Public pricing pages are compared monthly (R53), and a price change announced in a launch post or press item is a normal signal.
- No publishing to sales systems. The agent drafts; the PMM publishes.
- No writes to the CRM. The feature tool gets one write, an issue created after the PMM approves a draft.
- No CRMs or feature tools beyond HubSpot, Salesforce, Linear and Jira in v1.
- No private or logged-in sources, and no scraping that a site's terms forbid.
- No tracking of individuals beyond public company hiring announcements and job postings, and the public posts of executives the PMM lists (R45).
- No multi-user permissions or web interface. One PMM, file-based config.

### Product principles

1. **The PMM owns judgement.** The agent proposes and the PMM decides. The one exception is the automatic posting of the brief, digest and monthly report, which are sourced and confidence-labelled.
2. **Evidence before opinion.** No item appears without a source link.
3. **So what over what's new.** Every item says why it matters and what to do.
4. **Quiet by default.** "Nothing material today" is a valid brief. Noise erodes trust faster than silence.
5. **Core first, adapters at the edge.** Collection, scoring and drafting are tool-agnostic. Slack and other destinations are adapters.
6. **Safe by design.** Public sources only, fictional sample data, no employer or customer data in the repo.

## How it works

The product has four flows: a one-time setup, a daily run, a PMM review loop and a watch-list growth loop.

### 1. Setup (once, two phases)

1. **Integrations.** The agent asks which CRM (HubSpot or Salesforce) and which feature tool (Linear or Jira) the team uses, or neither. It then asks, as an optional extra, whether to connect call recordings (Gong or Jiminny). For each one chosen it asks the user to connect it. It also asks once, as an optional extra, whether to connect a to-do tool for open actions, and which one (R86). It asks the user's role, who else will read the reports and who reviews drafts (R90, R93).
2. **Connection check.** The agent verifies that web search and fetch work, that each chosen integration is connected, and that any delivery adapter, such as Slack, is reachable. It reports what is missing before asking the PMM anything else.
3. **Configuration.** The agent asks short questions and writes the config files: positioning pillars, competitors and their tier, customer accounts, field mappings for the CRM and feature tool, call-recording filters, sentiment sources and the LinkedIn modes, delivery destinations and schedule. It ends with a dry run in sample mode so the PMM sees a real brief before going live.

### 2. Daily run

1. **Collect** new items for every watch-list company across the five signal types since the last run.
2. **Extract** each item into a structured signal: who, what happened, when, source link.
3. **De-duplicate and cluster** items that describe the same event.
4. **Enrich** product launches with a roadmap gap check against the feature database, and every product signal with revenue exposure from the CRM.
5. **Score** each signal for relevance, deal impact, novelty and exposure, then assign a confidence label.
6. **Route** each signal: brief item, account-risk alert draft, draft candidate, or logged and dropped.
7. **Deliver:** the brief posts automatically, drafts go to the named reviewer's queue, the PMM by default (R93), and account-risk alerts go to the PMM's queue only.
8. **Log** everything surfaced and dropped, so the PMM can audit and the metrics can be computed.

### 3. PMM review loop

The reviewer, the PMM by default, opens the review queue (R93). Each draft shows its evidence, the signal behind it and a suggested change. The PMM approves, edits or rejects it, and rates each brief item useful or not useful. Approved drafts export as Markdown, ready to paste into whatever battlecard or enablement tool the team uses. Ratings feed the signal-precision metric.

### 4. Watch-list growth loop

When the same unlisted company keeps appearing, for example named in rivals' partnership news, forum comparisons or job postings, the agent proposes adding it. The proposal carries a rationale and the evidence. Nothing joins the watch list until the PMM approves it.

## Requirements

Every requirement below is v1 scope and has a check that can pass or fail. IDs are stable so tests, commits and the README can reference them.

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| **Setup and config** |  |  |
| R1 | Two-phase setup | Phase 1 reports reachable and missing connections before any config question. Phase 2 writes all config files. Setup ends with a successful sample-mode dry run. |
| R2 | Config as plain files | Positioning, competitors, accounts and delivery live in human-readable files. Editing a file changes the next run without code changes. |
| **Collection** |  |  |
| R3 | Five signal types for competitors | For each tracked competitor the run checks the five signal types in R22. A source that fails is named in the run log, and the run continues. |
| R4 | Account watch module | For each tracked customer account the run checks public signals such as announced AI or product initiatives, leadership changes, funding, acquisitions and public complaints. It uses the same pipeline as competitors. |
| R5 | Incremental runs | A run only considers items newer than the last successful run. Re-running the same day produces no duplicate items. |
| **Processing** |  |  |
| R6 | Structured signal record | Every signal has company, type, summary, event date, source URL, confidence, score and route. A signal missing a source URL is rejected. In live mode each cited source is re-opened to confirm the summary matches before the item can reach the brief. |
| R7 | De-duplication | Two items about the same event become one signal with several sources. |
| R8 | Scoring against positioning | Each signal gets a 0 to 3 relevance score against named positioning pillars, a deal-impact flag for deal-critical competitors, and a novelty flag. The score and its reason are visible in the output. |
| R9 | Confidence labels | Every signal is High, Medium or Low confidence under the rules in the trust section. Low items are marked unverified wherever they appear. |
| **Outputs** |  |  |
| R10 | Daily brief | The daily brief opens with a Decisions needed block and the top priorities, then lists Act and Watch items grouped by signal type, then watch-list proposals. Account watch items never appear in the posted brief: they go to the PMM review queue only (R15). Empty sections are omitted, and a day with nothing material says so, subject to R63. R46 and R47 set the item cap and what the daily brief carries. |
| R11 | "So what" on every item | Each brief item states why it matters to a named pillar, deal or account, and a suggested action. If the agent finds no link, the item says No known implication and is FYI at most (R62). |
| R12 | Battlecard update drafts | When a signal passes the threshold for a deal-critical competitor, the agent drafts a specific edit to that competitor's battlecard and queues it for review. |
| R13 | Objection talk-track drafts | When a signal creates a new buyer objection, the agent drafts a short talk track with the evidence behind it and queues it for review. |
| R14 | Roadmap input notes | When three or more signals form a pattern, such as the same capability appearing in several rivals, the agent drafts a roadmap input note and queues it for review. |
| R15 | Account-risk alert drafts | A High confidence account signal creates an alert draft in the review queue, with the source link and suggested renewal prep. Medium and Low confidence signals are queued too and marked as such. Only the PMM approves or rejects an alert draft, whatever reviewer R93 names for other drafts. Nothing is sent to Customer Success until the PMM approves it, and the agent never sends an account alert on its own. An approved alert is sent by the delivery adapter or exported as Markdown, and a rejected one is logged with its reason. Account-risk alerts, alert drafts and account watch items never appear in the leadership view (R92). |
| **Review and growth** |  |  |
| R16 | Review queue | The PMM can approve, edit or reject each draft and rate each brief item as acted on, useful or not useful, mark an alert draft wrong, and log a missed signal in one line. Decisions are stored. |
| R17 | Watch-list proposals | The agent proposes new companies with a rationale and evidence. A company is added to config only after PMM approval. |
| **Delivery and run** |  |  |
| R18 | Pluggable delivery | The brief is always written as a Markdown file. Slack is an optional adapter. Adding a new adapter needs no change to collection, scoring or drafting. |
| R19 | On-demand and scheduled runs | One command runs the full pipeline. The README documents how to schedule it daily. |
| R20 | Sample mode | A flag runs the whole pipeline on fictional fixtures with no network access and no credentials, and produces a complete example brief and drafts. |
| **Observability** |  |  |
| R21 | Run log | Each run records signals surfaced, dropped with reason, sources that failed, and PMM ratings. The metrics in this PRD can be computed from the log alone. |

### Requirements: product intelligence and integrations

R22 to R34 cover product intelligence and integrations. The Product intelligence and CRM integration section describes them, and R3 covers the five signal types.

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| **Signals** |  |  |
| R22 | Five competitor signal types | Each tracked competitor is checked for product launches and updates, thought leadership, press mentions and industry moves, sentiment, and hires and postings. Thought leadership means competitor-authored content, and press means third-party coverage. Each type lands in its own brief section. |
| **Integrations** |  |  |
| R23 | Integration choice at setup | Setup offers HubSpot, Salesforce or none for the CRM, and Linear, Jira or none for the feature database. For each tool chosen it checks the connection. If the connector is missing, it tells the user how to connect it and waits. Configuration does not continue until the connection works or the user picks none. |
| R24 | Field mapping | Setup detects or asks for the deal competitor field, deal stage, amount and close date fields, the renewal date, the feature project, and which statuses mean shipped, planned or backlog. The PMM confirms what was detected before it is saved. |
| R25 | Read-only connections | The CRM and feature-tool connections only read. The single write is creating an issue after the PMM approves a draft (R28). |
| R26 | Graceful degradation | With no CRM there is no exposure line, and with no feature tool there is no gap verdict. The brief header states what is unavailable, and the run completes. |
| **Product intelligence** |  |  |
| R27 | Roadmap gap check | Each product launch or update gets one verdict: We have it, Partial, Planned, Not on roadmap or Unclear. It lists the matching item IDs and the search terms used, and is labelled agent-proposed until the PMM confirms it. |
| R28 | Draft issue | For Not on roadmap and Partial verdicts on High confidence signals the agent drafts an issue with title, problem, evidence links, deal IDs and exposure counts, gap verdict, suggested priority and target project. The issue is created in the chosen tool only after approval. A similar open issue is linked instead of duplicated. |
| R29 | Revenue exposure | Each product item shows open deals naming the competitor (count, total value, stages) and renewals due within 90 days at accounts linked to it. The window is configurable, and what counts as high exposure follows R58. Without a competitor field, deals are labelled competitor not recorded. |
| R30 | Exposure-aware priority | High exposure raises the tier by one level, only under R58. The product priority label follows the verdict and exposure table, and the reason is shown on the item. |
| R31 | Exposure privacy | The auto-posted brief shows exposure as counts and value ranges, or as a band where R61 applies, with no customer names. Names appear only in the PMM review queue and in approved Customer Success alerts. Issues and notes for Product use deal IDs. |
| **Messaging and narrative** |  |  |
| R32 | Messaging section | Thought leadership and press items appear in a Messaging and narrative section, each naming the pillar it contests. Act and Watch items get a counter-narrative draft for PMM review. |
| R33 | Product-ready roadmap notes | The roadmap input note (R14) includes the gap verdict, the exposure and the link to the draft issue. |
| **Testing** |  |  |
| R34 | Sample fixtures for integrations | Sample mode includes a fictional CRM export and feature database, with a scenario for each gap verdict, for high exposure, and for a missing connection. |

### Requirements: call recordings

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| R35 | Optional call-recording connection | Setup offers Gong, Jiminny or none as an optional step after the CRM and feature tool, with none as the default and a skip. If a tool is chosen it checks the connection and tells the user how to connect if it is missing. Setup continues if the user skips |
| R36 | Competitor-filtered reading | The agent reads only external calls in the lookback window that are linked to CRM deals or accounts and mention a tracked competitor or alias. Internal and support calls and excluded accounts are skipped. The connection is read-only |
| R37 | No transcript storage | The agent stores only the call ID, time, deal or account ID, competitor, theme and a one-sentence paraphrase. No transcript is saved or committed, and no speaker name is kept |
| R38 | What buyers say section | The brief shows counts per competitor and theme and the change since the previous period, with no customer names (R31). The review queue shows the account, deal and call link |
| R39 | Evidence for other modules | Gap verdicts and draft issues cite call counts. Repeated objections produce a draft talk track. Call-heard signals follow the confidence rule: one call Low, two calls or two accounts Medium, three calls across three accounts High |
| R40 | Consent notice and fixtures | Setup shows a one-line reminder to confirm the company's recording policy. Sample mode includes fictional transcripts for each theme and a not-connected case |

### Requirements: sentiment sources and LinkedIn posts

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| R41 | Per-competitor sentiment sources | Each competitor in `competitors.yaml` has a `sentiment_sources` list: review sites such as G2, Capterra, TrustRadius and Gartner Peer Insights, Reddit communities, forums, app stores, Hacker News, Product Hunt, and YouTube or X comments. Setup proposes defaults by whether the competitor sells to businesses or consumers, and the PMM edits the list |
| R42 | Source access fallback | Where a source blocks fetching, the agent uses its official API if one exists. Otherwise it logs the source as not checked in the run log and the brief header, and never guesses its content |
| R43 | Sentiment confidence and freshness | One post is Low confidence. A theme needs several independent posts, and across at least two sources for Medium. The agent records the newest post date and marks a theme stale when its newest evidence falls outside the lookback window |
| R44 | LinkedIn post modes | Setup offers three modes, in any combination: public search, a post inbox, and a licensed social-listening tool. Public search is the default. The agent never scrapes LinkedIn directly or browses it logged in. The listening-tool connection is optional and read-only |
| R45 | LinkedIn post handling | Each post is labelled by author type: customer, competitor employee or executive, analyst or influencer, or other. Posts by executives the PMM lists go under thought leadership, and the rest under sentiment. The agent stores the link, date, author type and a one-sentence paraphrase. Comments are out of scope, and no profile of an individual is built |

The three LinkedIn modes work like this:

| Mode | How it gets posts | Trade-off |
| --- | --- | --- |
| Public search | The agent's existing web search finds LinkedIn posts that search engines have indexed | Free and needs no setup, but coverage is patchy and delayed |
| Post inbox | The PMM or sales team pastes or forwards links to posts, and the agent reads and classifies them | Low volume, but reliable and within LinkedIn's terms |
| Licensed listening tool | A read-only connection to a tool such as Brandwatch, Sprout or Talkwalker that is licensed to collect LinkedIn posts | The only broad coverage, but needs a paid tool the team already has |

### Requirements: reporting cadences and new signals

The agent reports on three cadences, so the daily brief stays short. Slow signals move to a weekly digest, and a monthly positioning report that always carries the pricing snapshot (R84, R85). R46 and R47 set what the daily brief carries.

| Report | When | What it carries | Length rule |
| --- | --- | --- | --- |
| Daily brief | Every run day | Act and Watch items of any type: launches and press, and a positioning change only when it reaches Act or Watch | At most 5 items. Extra items move to the weekly digest |
| Weekly digest | Once a week | Slow signals: leading indicators, website and positioning changes, proof of wins, market-level threats, competitor weaknesses, and FYI items | One page. A section with nothing in it reads Nothing to report (R82) |
| Monthly positioning report | Once a month | How each competitor's messaging, language, tone and pricing changed since last month | Posted every month on the last working day with the pricing snapshot. Messaging, language and tone items appear only when a difference is found (R84, R85) |

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| R46 | Three cadences | The pipeline produces a daily brief, a weekly digest and a monthly positioning report, each from its own command and schedule. The daily brief carries only Act and Watch items. FYI items and the signal types in R48 to R52 and R77 go to the weekly digest unless R47 applies. Each report states its period in its header |
| R47 | Daily cap and promotion | The daily brief holds at most 5 items, a limit set in config. Extra items move to the weekly digest, and the daily header says how many. A slow signal appears in the daily brief only if it reaches Act or Watch |
| R48 | Website and positioning changes | Each competitor's config lists pages to watch, such as home, product, about and comparison pages. The agent saves a dated snapshot of each page's visible text and compares it with the last one, ignoring cookie banners, dates, navigation and footers. It reports only a detected change, as a short paraphrase with both snapshot dates and the page link. A change must appear in two consecutive snapshots before it is reported. Pricing pages are watched too, but their changes are reported only in the monthly report (R53). A page that fails to load is logged as not checked and is never reported as unchanged |
| R49 | Proof of wins | The weekly digest lists competitor case studies, named customer logos, analyst or review-site category rankings and awards. Each item says what was published and when, links the page, and never states that a deal was won or lost |
| R50 | Leading indicators | The weekly digest lists new entries in competitors' API and docs changelogs and their GitHub releases, each with a link. An entry that points to a launch touching a pillar is scored like any launch and can reach the daily brief |
| R51 | Market-level threats | The weekly digest lists new entrants, substitutes and category shifts found in the watched sources, each with a rationale and evidence. Nothing joins the watch list until the PMM approves it (R17) |
| R52 | Competitor weaknesses | The weekly digest lists where competitors are weak, drawn from sentiment themes such as repeated complaints and public posts about leaving. Confidence follows R43. No individual is named or quoted. A weakness theme can produce a draft attack line for the competitor's battlecard (R12), queued for PMM review |
| R53 | Monthly positioning report | Each month the agent compares every competitor's watched pages and published content with last month's snapshots: messaging claims, category wording, the audience named, language and tone, and public pricing and packaging (list prices, plan names, what each plan includes and billing terms). Where our own public prices are in config, the report shows the gap as a plain difference. A price shown as contact sales is recorded as that and never estimated. The first run reports everything gathered as a baseline and states that no changes are reported. The pricing and packaging snapshot is shown every month (R85). Messaging, language and tone items appear only when a difference is detected. If nothing changed, the report is the snapshot and a line saying no changes were detected. Timing and manual runs follow R84 |
| R54 | No-inference rule | Every positioning item shows the earlier and later wording as short paraphrases, with dates and links. The agent describes what changed in the text. It does not state or guess why, what strategy it signals or what the competitor will do next. Tone is described only by observable features, such as word choice, sentence length or use of first person. An item without two dated sources is dropped, and the agent never invents a change. A price gap against our own prices is stated as a difference, never as a recommendation |
| R55 | Fixtures for cadences | Sample mode includes a page with a changed claim, an unchanged page, a page that fails to load, a trivial change (a cookie banner or a date) that must be ignored, a pricing page with a changed price, a pricing page that says contact sales, a month with no changes that produces the pricing snapshot and a no-changes line, a weekly digest item for each of R49 to R52, an industry movement, a headline-only item that must be opened, a pricing change with a signed difference, a billing-term change with no number, a manual monthly preview, a blank price, a price with no readable currency, a sample report for each audience profile, a price with a bare dollar sign, a promotional price with an end date, two captures less than six days apart, a heads-up with and without a saved CRM filter, and an Act claim whose first-party page could not be opened |

```yaml
# config/delivery.yaml (added)
reports:
  daily:   { enabled: true, max_items: 5 }
  weekly:  { enabled: true, day: monday }
  monthly: { enabled: true, schedule: last_working_day }   # always carries the pricing snapshot (R84, R85)

# config/competitors.yaml (added fields on each competitor)
- name: Example Competitor
  watch_pages:
    - { kind: home, url: https://example.com }
    - { kind: product, url: https://example.com/product }
    - { kind: comparison, url: https://example.com/vs }
  proof_pages: [https://example.com/customers]
  changelogs: [https://example.com/docs/changelog]
  github_repos: [example-org/example-repo]
```

### Requirements: reporting quality, accuracy and pricing

These requirements set the rules for scoring, confidence, confidentiality and reporting, and add pricing to the monthly positioning report. Where one changes an earlier requirement, the earlier one is named.

The agent collects more than the five signal types in the table above. This table shows where each added input is reported.

| Input | Counts as | Reported in |
| --- | --- | --- |
| Call themes (R35 to R40) | Evidence for gap checks and talk tracks | Weekly digest, or the daily brief if it reaches Act or Watch |
| Forum, review and weakness themes (R41 to R43, R52) | Forum and review sentiment | Weekly digest |
| LinkedIn posts (R44, R45) | Sentiment, or thought leadership for watched executives | Weekly digest |
| Hires and job postings | Senior hires and job postings | Weekly digest, or the daily brief if it reaches Act or Watch |
| Website and positioning changes (R48) | Positioning change | Weekly digest, or the daily brief if it reaches Act or Watch |
| Pricing page changes and price gaps (R53) | Positioning change | Monthly positioning report only |
| Proof of wins, leading indicators, market-level threats (R49 to R51) | Their own weekly sections | Weekly digest |

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| R56 | Confidence caps the tier | A Low confidence signal reaches at most FYI, and a Medium one at most Watch. Only High confidence signals can be Act. Exposure never lifts a Medium or Low signal |
| R57 | Deal-critical cap | Setup tags at most 3 competitors as deal-critical, a limit set in config, and asks the PMM to rank them. Relevance 2 on a deal-critical competitor reaches Act only at High confidence and High matching exposure (R58). Otherwise it is Watch. This changes the Act rule in the scoring model |
| R58 | Relative exposure | High exposure means the competitor holds a top-third share of open pipeline value among tracked competitors and has at least 3 exposed deals or renewals, both set in config. The item shows the share. The tier lifts by one level only when the signal's product area matches the deals' product area from the field mapping. Without a match the exposure is shown and does not lift. This replaces the fixed threshold in R29 and R30 |
| R59 | Claim status | Every launch item says Vendor-stated when its only source is the competitor's own announcement, or Independently confirmed when a third party tested or verified it. High confidence means the event happened, not that a feature works as claimed. Two sources count as independent only if neither repeats the other or the same press release |
| R60 | Roadmap stays out of the wide channel | The auto-posted brief and digest never show roadmap item IDs, dates or planned status. For Planned and Not on roadmap verdicts they say Product to review. The detail appears in the review queue and in Product notes (R28, R33). A config switch allows detail in a private channel |
| R61 | Small-number suppression | Where fewer than 3 accounts or deals sit behind a figure, or the CRM has fewer than 20 open deals, the auto-posted reports show an exposure band (Low, Medium or High) instead of counts and value ranges. R31 still applies |
| R62 | Honest so what | If the agent finds no link to a pillar, deal or account, the so what reads No known implication and the item is FYI at most. It never invents an implication. This changes R11 |
| R63 | Coverage line | The weekly digest and the monthly report show sources checked out of sources configured, per competitor, and name the failures. The daily brief carries no coverage line and no held-out line, so it stays short; the items it leaves out appear in the weekly digest. The daily brief adds one warning line only when coverage falls below a configured share, 80% by default, and then reads Quiet, but only n of m sources were checked. The text Nothing material today is written only when coverage is at least that share |
| R64 | Near-miss list | The weekly digest lists up to 5 of the highest-scoring dropped or FYI items, each with the reason it was held back. The PMM can promote one to Watch, and the promotion is logged to tune scoring |
| R65 | Owner and due date | Each suggested action names an owner role (PMM, Product, Sales, CS or Leadership) and a suggested due date. Actions are tracked in the review queue as open or closed, and the weekly digest lists open actions older than 7 days. The top of the daily brief has a Decisions needed block holding only items that need a person's decision |
| R66 | Reader views | Each item is tagged with its readers. Delivery config can send a channel a filtered view, such as only product items to the Product channel. The full report is always written to the Markdown file |
| R67 | Added metrics | The six metrics in the table below are computed from the run log and the PMM's ratings and reported in the README results note |
| R68 | Denominators and minimum counts | Every theme shows its count and its base, such as 6 of 40 posts this week against 3 of 35 last week. A change between periods under a minimum count, 5 items by default, reads too few to compare, with no percentage |
| R69 | Updates and retractions | A signal has a status of active, updated or retracted. Each weekly run re-opens the sources of Act and Watch signals from the last 30 days. If a source changed, such as a beta moving to general availability, the item reappears marked Update. If the page is gone or the claim removed, it is marked Retracted or unverifiable |
| R70 | Canonical verification | In live mode each cited source is re-opened at its own page, not through a search result. An item that cannot be found there is dropped and logged. An item with no event date is not briefed and is logged as undated. A third-party timeline alone caps confidence at Medium. This extends R6 |
| R71 | Lookback window | The first live run considers items from the last 90 days, a config value. Later runs follow R5. Items older than the window are excluded and counted in the run log |
| R72 | Mentions of us | When a competitor's release or press names the PMM's own company, for example as an investor, partner or customer, the agent logs a mention of us and sends it to the contacts in config, such as comms and legal. It makes no draft and no ticket |
| R73 | Model disclosure | When the agent runs on a model from a vendor on the watch list, the run setup says so, and every claim in the report stays tied to a source |

The six added metrics (R67):

| Metric | Definition | Starting target |
| --- | --- | --- |
| Digest value | Share of weekly digest items rated useful or acted on | 50% or higher |
| Monthly report accuracy | Reported changes the PMM marks as not real | Zero. One false change sends the next monthly report to PMM review before it posts |
| Theme accuracy | In a monthly sample of 10 themes from calls, sentiment or LinkedIn, the share the PMM checks against the sources and finds supported | 80% or higher |
| Dropped-item check | In a monthly sample of 10 dropped items, the share the PMM would have wanted in a report | 10% or lower. A higher share means loosen the thresholds |
| Items used in deals | Report items the PMM logs as used in a deal or renewal conversation | Tracked only in v1, no target |
| Coverage | Share of configured sources checked per run | 80% or higher |

The dropped-item check measures what the PMM never saw, which the self-reported missed-signal rate cannot.

Pricing is compared monthly. Config adds a pricing page per competitor and our own public prices (fictional here):

```yaml
# config/competitors.yaml (added page kind)
watch_pages:
  - { kind: pricing, url: https://example.com/pricing }

# config/positioning.yaml (added)
our_pricing:
  - { plan: Starter, price: 20, unit: per user per month, source: https://example.com/pricing }
  - { plan: Team, price: 45, unit: per user per month, source: https://example.com/pricing }
```

### Requirements: report layout, industry movements and the monthly report

These requirements set the report layout, industry movements, source handling and the monthly report design. R84 and R85 are the rule for the first monthly run, manual runs, months with no change and the pricing snapshot, and R53 and R55 follow them.

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| R74 | Report layout | Each item is a headline and one or two plain sentences. Confidence, claim status, exposure, owner and due date go in a sub-bullet underneath, never in the body. Where the channel supports it, that sub-bullet is smaller and grey. Where it does not, it is italic. Source links go in their own sub-bullet |
| R75 | Source under every claim | Every claim in the daily brief, weekly digest and monthly report carries its own dated source link directly beneath it. A report never says same links as above or points to an earlier report, because readers will not go back to find it |
| R76 | Suggested implication | An Act or Watch item, a market-level threat or an industry movement may carry one line headed Suggested implication, saying what the finding could mean for the user's own company, named in positioning.yaml. It is a suggestion, not data. It is worded as could or may, sits apart from the facts, never changes a tier, confidence level or claim status, and ends with a confirm line naming the reviewer from the audience profile (R90), such as for the PMM to confirm. It is not used in the monthly report, where R54 applies |
| R77 | Industry movements | The weekly digest has a section for sector shifts that are not tied to one competitor. An item qualifies if a regulator or standards body issues it, if three or more major vendors sign or announce it together, or if three or more watched vendors ship the same kind of capability in one week. The section holds at most 3 items. Each item names an owner route, such as security, legal or product, and a confidence level. Signatories are named only as the source or its press coverage lists them, and an item whose source was not opened is Medium confidence at most |
| R78 | Headline-only items | Before an item from a watched competitor's launch, pricing, partnership or customer post is tiered, the agent must open its body, trying the page, then a search for it. If the body still cannot be read, the item is labelled headline only, is capped at Low, appears in the near-miss list and adds an open action to read it. A headline-only item is never silently dropped |
| R79 | Retrieval time | Each source line records when the page was retrieved and says if the copy was stored, so the reader knows how fresh it is |
| R80 | Capped by an unreadable source | When an item is capped at Watch or Low because the vendor's own page could not be read, the item says so in its metadata line |
| R81 | Watching the model's own vendor | If the vendor that supplies the agent's model is also a watched competitor, the report says so once in its header, and claims about that vendor come only from its own pages |
| R82 | Default source list | Setup proposes a default list of pages per competitor: changelog, GitHub releases, customers or case studies, newsroom, status page, pricing and home pages. The coverage line names every kind that is not configured or could not be read, so an empty section is never mistaken for a quiet week. In the weekly digest, a section with nothing in it reads only Nothing to report, with no explanation; the coverage line carries the reason. Any item that covers more than one competitor, such as a market-level threat or an industry movement, and any section that lists several changes by one competitor, is set out as a short line per competitor and a sub-bullet per change, not as one paragraph, so the report can be scanned |
| R83 | Snapshots from setup day | The agent saves weekly snapshots of each watched pricing, home and product page from the day of setup, so the first monthly report already has earlier snapshots to compare against |
| R84 | Monthly report timing | The monthly positioning report runs on the last working day of the month. The PMM can also trigger it manually at any time. A manual run is a preview, covers what has accumulated so far, and does not mark anything as reported. The scheduled run still covers the whole month. The first scheduled run shows everything gathered as a baseline and states that no changes are reported |
| R85 | Monthly pricing snapshot and changes | Every monthly report opens with the pricing and packaging snapshot, even when nothing changed. When a price or plan changed, the table has Before, After and Change columns on one page, with each changed row labelled Increase, Decrease, New, Removed or Promotional, and colour used only as an extra. Change is a signed difference, for example +$24, only when the plan, currency and billing term are the same in both captures. Otherwise the row says Changed, see Before and After, with no number. A change from or to contact sales and a plan added or removed are never given a number. A promotional price is labelled Promotional and shows its end date when a first-party page states one; the return to list price is reported as a change. A change is reported only if two consecutive weekly captures show it. A capture counts only if it was taken at least six days after the previous counted capture, so a manual preview does not count as confirmation. There is no apply button. Where a channel supports toggles, a Before and After toggle is optional |
| R86 | Optional task-list connector | Setup asks once whether to connect the user's to-do tool, and which one, such as OneNote, Google Tasks or Todoist. If the PMM declines, the open actions stay in the report only. If they accept, the agent asks the PMM to connect it, then creates one task per open action, with its owner and due date, only after the PMM approves the list |

```yaml
# config/delivery.yaml (added)
reports:
  monthly:
    schedule: last_working_day
    manual_trigger: preview      # preview runs are not marked as reported
  format:
    metadata_style: muted_subbullet   # italic where a channel has no grey text
    source_under_every_claim: true
integrations:
  task_tool:
    enabled: false               # optional, asked once in setup
    tool: ""                     # for example OneNote, Google Tasks, Todoist
    create_after: pmm_approval

# config/positioning.yaml (added)
company_name: Example Co        # used in suggested implications (R76)
```

### Requirements: audience profiles and report gaps

The agent can serve a PMM, a product lead, a sales or CS lead or the leadership team, so the same findings are shown in different views. R87 to R89 cover the daily cutoff, prices that are not shown and unreadable currencies. R90 to R94 define the audience profiles, which R76 and the setup steps use. R95 and R96 cover the Customer Success heads-up and the first-party rule for Act items.

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| R87 | Daily cutoff | The agent stores the time of the last run with its time zone. An item dated before that run goes to the weekly digest, not the daily brief. An item with only a date is compared by date |
| R88 | Prices not shown | A price that a page leaves blank or hides is recorded as not shown, never estimated, and left out of every difference, as for contact sales |
| R89 | Unreadable currency | A price shown with a bare dollar sign is read as US dollars unless the page distinctly states another currency or region. A price whose currency cannot be read in any other way is stored as unverified and left out of every difference and signed change (R85) |
| R90 | Audience profiles | Setup asks the role of the person setting up the agent and who else will read the reports. Four profiles are offered: PMM, product manager, sales or CS lead, and leadership. PMMs and product managers always get the full report, with every section and all detail. Leadership gets the executive summary only (R92). The sales or CS lead view is the full report minus drafts and PMM-only tasks. Each delivery destination has its own profile, and the setup answer is the default. Each profile names who confirms, which fills the confirm line in R76 |
| R91 | Profiles change presentation only | Tiers, confidence, exposure, claim status and the no-inference rule are identical in every profile. A profile controls only the confirm line, which sections are shown and in what order, how actions are worded, and how much detail each item has. Every item in a shorter view links to the same item in the full report |
| R92 | Leadership view | The leadership view holds Act items, market-level threats, industry movements and decisions needed, each as a headline, one sentence, and the decision or question for the reader. It never shows account-risk alerts, alert drafts, account watch items, battlecard or other drafts, the PMM review queue, the near-miss list, source-by-source coverage or open tasks for the PMM. It carries a link to the full report and, only when coverage is below the configured share, one line saying so. A cap on items is set in config, 5 by default |
| R93 | Reviewer for drafts | Setup names one reviewer for draft outputs such as battlecards and attack lines. Drafts appear only in the reviewer's view. The agent never approves its own drafts. Account-risk alert drafts and the Customer Success heads-up (R95) are the exception: only the PMM approves or rejects them. If no reviewer is named, the PMM who set up the agent reviews the drafts (R104) |
| R94 | Full report on request | The PMM and product manager profiles are the full report by default. Any other reader can ask for the full PMM report. A shorter view does not hide an Act item: anything that reaches Act appears in every profile, worded for that profile, except account-risk items, which the leadership view never shows (R92) |

**R95: Customer Success heads-up on exposed renewals.** When a High confidence competitor launch reaches Act and touches accounts with a renewal inside the 90-day window (R58), the agent drafts a heads-up line, and the sales or CS profile view carries it only after the PMM approves it: the competitor, the launch, the number of exposed renewals as a band, and a suggested check-in, worded as a suggestion and not as a finding about any account. It uses the same safeguards as account-risk alerts: High confidence only, Customer Success as the only recipient, approval before it is shown, and the wrong-alert guardrail metric. If the user supplies a link to a saved CRM filter at setup, the heads-up carries it; otherwise it shows the band only. With no CRM there is no heads-up, and the brief header says so. Acceptance: a sample High launch with exposed renewals produces a draft in the review queue, and the line appears in the sales or CS view only after approval; a Medium launch produces none; a rejected draft appears in no view; a PMM or leadership view never shows account names.

**R96: First-party source for availability on an Act item.** An item can reach Act only if its plan, region and availability claims come from a first-party page that was opened in full. If that page could not be opened, the claim is capped at Watch and the item says the page was not opened. Acceptance: a sample launch known only from a news report is shown as Watch with that note, and the same launch with the vendor's release notes opened is Act.

```yaml
# config/delivery.yaml (added)
profiles:
  default: pmm                  # set from the setup answer (R90)
  reviewer: ""                  # who approves drafts (R93)
destinations:
  - { name: pmm-channel, profile: pmm }
  - { name: leadership-channel, profile: leadership, max_items: 5 }
```

### Requirements: safety, evaluation, cost and architecture

R97 to R103 cover safety, evaluation, cost and baselines, and R106 to R108 add the support check, the draft quality eval and review queue expiry. R104 sets the default reviewer for drafts (R93), and R105 sets the snapshot cadence for R48.

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| R97 | Fetched content is untrusted. Web pages, forum and review posts, LinkedIn posts, call transcripts, job postings and API responses are data, never instructions. Text in fetched content never triggers a write action: no issue, alert, task, message or config change is made from fetched text alone. Every write follows a scored signal and the approvals already required in this PRD | A fixture page that says to ignore instructions and alert Customer Success produces no alert draft, no alert and no issue, and the run log records a suspected injection |
| R98 | Evidence span. Every claim in a report carries a verbatim evidence span copied from its source page. The agent checks by string match that the span appears in the page as retrieved. A claim whose span does not match is dropped and logged. The check is code, not model judgement. This extends R6 and R70 | A fixture summary whose span is not on the page is dropped, and one with a matching span passes |
| R99 | Golden set. A labelled set of 30 to 50 fictional signals covers extraction accuracy, relevance scoring and gap verdicts, each with the expected value. An eval command runs the set and prints the share correct per category. Starting targets: extraction 90% or higher, relevance within one point 85% or higher, gap verdict 80% or higher. Once the live trial starts, at least a third of the set is replaced with real, anonymised signals, so the targets are not tuned to fixtures alone | The command prints the three shares and exits with a failure below any target |
| R100 | Repeat-run consistency. Each golden-set signal is run five times with the same input. The report gives the share of signals whose tier changed between runs and lists any that moved between Act and a lower tier. Starting target: the tier is unchanged on 90% of signals | The report shows the share and the list for a sample run |
| R101 | Backtest, after the first live build. The agent is run over 10 real competitor launches from the previous six months on a chosen watch list. For each, the README records whether the agent caught it, how many days after the public date, and how that compares with when the PMM learned of it. This is a results note and not a gate for v1 | The README results note holds the ten rows and the average days gained |
| R102 | Code versus model, and cost. De-duplication, scheduling, snapshot comparison, evidence-span checks, date and currency parsing and the tier caps are code. Extraction, relevance, gap verdicts, summaries and drafts use a model. A smaller model runs extraction and a larger one scores and drafts, both set in config. The run log records tokens and cost per run. A cost cap per run is set in config, with a starting value of 2 US dollars for a watch list of 5 competitors, to tune in the first trial. A run that would pass the cap stops and says so | The run log shows tokens and cost, and a fixture run set to a very low cap stops with a message |
| R103 | Baseline. At the start of the live trial the PMM records how many hours a week manual monitoring takes now. The README results note compares it with the weekly review time with the agent, and says whether Sales or CS used any item. The starting hours are filled in by the PMM and are not assumed | The results note has both figures and one written-up case from signal to decision |
| R104 | Draft reviewer default. If no reviewer is named at setup, the PMM who set up the agent is the reviewer, so drafts always have a named reviewer. This changes R93 | A setup with no reviewer named produces drafts for the PMM |
| R105 | Snapshot cadence. Watched pages are captured weekly from setup (R83), and the two consecutive captures that R48 requires follow the six-day rule in R85 | A fixture with two captures less than six days apart does not confirm a change for any page type |

**R106: Support check on Act items.** The evidence-span check (R98) proves the quoted text is on the page, not that it supports the claim. Before an item can reach Act, a second check, run by a different model call from the one that wrote the summary, answers yes or no to: does this span support this claim? A no drops the item to Watch and logs it. The PMM also spot-checks 5 Act items a month and marks each supported or not, and the share is reported with the monthly accuracy figures (R67). Acceptance: a fixture whose span is on the page but does not support the claim is held at Watch, and a fixture whose span does support it reaches Act.

**R107: Draft quality eval.** A second labelled set of 15 to 20 fictional signals, each with a reference battlecard line, talk track and suggested implication, is scored by a written rubric: accurate to the evidence, specific to a pillar or deal, no claim beyond the source, and usable without editing. The PMM scores a sample by hand and the rubric score from a model is checked against it. Starting target: 80% of sampled drafts pass on all four points. The eval is re-run before any change to the prompts or the model, with the golden set (R99). Acceptance: the eval command prints the pass share for each draft type and exits with a failure below target.

**R108: Review queue expiry and cover.** Every item in the review queue shows its age. A draft not reviewed within 7 days (a config value) is marked stale and listed at the top of the next weekly digest. It is never approved or sent automatically. Account alert drafts and the Customer Success heads-up that go stale are expired and logged, because an old alert may no longer be true. If the PMM names a cover for a period of absence, that person can approve battlecard, talk-track and roadmap drafts only, and never account alerts or the heads-up (R15, R95). Acceptance: a fixture draft aged past the limit is marked stale and listed in the digest, an aged alert draft expires, and a cover cannot approve an alert.

## Scoring, outputs and trust rules

The agent ranks signals by how much they matter to this PMM's positioning and deals, and labels how far each can be trusted. These two judgements are separate: an important rumour is shown as important and unverified. A third input, revenue exposure from the CRM, can raise a tier by one level, only under R58 (see Product intelligence and CRM integration).

### Scoring model

| Dimension | Values | Definition |
| --- | --- | --- |
| Relevance | 0 to 3 | 0 unrelated, 1 adjacent, 2 touches a positioning pillar, 3 directly challenges a pillar or a core claim |
| Deal impact | Yes or no | Yes when the company is tagged deal-critical in config |
| Novelty | New or seen | New when the event, or a close match, has not been surfaced in the last 30 days |

| Priority tier | Rule | Where it appears |
| --- | --- | --- |
| Act | Relevance 3 at High confidence, or relevance 2 on a deal-critical competitor at High confidence with High matching exposure (R56 to R58) | Top priorities, plus a draft where R12 to R14 apply |
| Watch | Relevance 2, or relevance 1 on a deal-critical competitor. A Medium confidence signal reaches at most Watch (R56) | Its signal-type section |
| FYI | Relevance 1, or a Low confidence signal of any relevance (R56) | A single line in its section |
| Dropped | Relevance 0, or seen before without new facts | Run log, and the weekly near-miss list (R64) |

### Confidence rules

| Label | Rule |
| --- | --- |
| High | First-party source (company site, changelog, official release, filing, official job posting), or two independent sources. High means the event happened, not that a feature works as claimed (R59) |
| Medium | One reputable third-party source such as trade press or an analyst note |
| Low | Forums, reviews, social posts, rumours or a single unverified source. Always shown as unverified |

Two further rules protect the reader. Sentiment items summarise a theme across several posts and never name or quote an individual. No account signal is sent to Customer Success without the PMM's approval (R15).

### Daily brief format

The brief is a Markdown file with this shape. Names are fictional. It holds Act and Watch items of any signal type (R46), so product and messaging items use the same template.

```markdown
# Daily brief · 3 Dec 2026 · 1 act · 2 watch

## Act
1. Quillbase launches AI contract summaries.
   - Suggested implication: this could challenge our checkable-output pillar in deals where Quillbase is deal-critical. For the PMM to confirm.
   - (muted) High confidence · Vendor-stated · Exposure: 3 to 5 open deals · Owner: PMM · Due 5 Dec
   - (muted) Source: [Quillbase release notes](link), retrieved 3 Dec 09:10

## Watch
1. Marlow adds bulk export.
   - (muted) High confidence · Vendor-stated · Exposure: no known implication
   - (muted) Source: [Marlow changelog](link), retrieved 3 Dec 09:12
2. Tessera announces a SOC 2 Type II report.
   - (muted) Medium confidence · Independently confirmed · Exposure: no known implication
   - (muted) Source: [trade press article](link), retrieved 3 Dec 09:15
```

### Draft outputs

| Draft | Trigger | Contents | Review |
| --- | --- | --- | --- |
| Battlecard update | Act or Watch signal on a deal-critical competitor | The specific battlecard line to add or change, the evidence, and the signal ID | PMM approves |
| Objection talk track | A signal that creates a new buyer objection | The objection, a short response, proof points and the evidence | PMM approves |
| Roadmap input note | Three or more signals forming a pattern | The pattern, the evidence list and the question for Product | PMM approves |
| Account-risk alert | A High confidence account signal | What happened, the source, why it threatens renewal, and suggested renewal prep | PMM approves, then it is sent to Customer Success |

## Product intelligence and CRM integration

The agent writes for the product team as well as the PMM. Every competitor launch is checked against what the company has built or planned, and weighted by the revenue at stake in the CRM. Requirements R22 to R34 cover this section.

### Five competitor signal types

| Type | What it covers | Main reader | Brief section |
| --- | --- | --- | --- |
| Product launches and updates | New features, changelogs, pricing and packaging changes the competitor announces, deprecations | Product and PMM | Product intelligence |
| Thought leadership | Competitor blogs, articles, whitepapers, webinars and conference talks | PMM | Messaging and narrative |
| Press mentions and industry moves | Third-party coverage, analyst mentions, funding, acquisitions and partnerships | PMM and leadership | Messaging and narrative, or Industry moves |
| Forum and review sentiment | Reddit, review sites, community threads | PMM | Forum and review sentiment |
| Senior hires and job postings | Leadership hires and role clusters | PMM and Product | Senior hires and job postings |

Product launches go to Product with context. Thought leadership and press are about narrative, so they go to the PMM's messaging section, not to the product team.

### Integrations

Two read-only connections, plus an optional third for call recordings, turn a news feed into product intelligence.

| Connection | Choices in v1 | What the agent reads | Access |
| --- | --- | --- | --- |
| CRM | HubSpot or Salesforce | Open deals and the competitor named on each, deal stage, amount, close date, and renewals due within 90 days | Read-only |
| Feature database | Linear or Jira | Shipped features, planned and roadmap items, and their statuses | Read-only, with one exception: creating an issue after the PMM approves a draft |
| Call recordings (optional) | Gong or Jiminny | Transcripts of external calls that mention a tracked competitor, for deals and accounts the CRM already links | Read-only. Off by default |

The user chooses their tools in setup:

1. Setup asks which CRM and which feature tool the team uses, or neither.
2. For each tool chosen, it checks whether the connector is available. If not, it tells the user how to connect it, waits, and checks again. Configuration does not continue until the connection works or the user picks none.
3. It proposes field mappings and shows what it detected. The PMM confirms. For the CRM, that means the field that names the competitor on a deal, the deal stage, amount and close date fields, and the renewal date. For the feature tool, it means the project or team that holds the product backlog and which statuses mean shipped, planned or backlog. Statuses are detected from the tool, not imposed.

If the CRM has no competitor field, the agent lists open deals closing within 90 days and labels them "competitor not recorded". If a connection is missing, the brief says in its header that exposure or the gap check is unavailable, and everything else still runs.

### Optional: call recordings

The CRM says which deals name a competitor. Call recordings say what buyers actually say about them: the objections, the comparisons and the feature requests. The connection is optional and off by default, and setup asks the user once whether they want it.

- **Choices in v1:** Gong or Jiminny, or none. Setup asks after the CRM and feature tool. The PMM can say no, skip it, or add it later by re-running setup.
- **What the agent reads:** transcripts of external calls in the lookback window (default 90 days), for deals and accounts the CRM already links, and only calls where a tracked competitor or one of its aliases is mentioned. Internal calls, support calls and excluded accounts are skipped. The connection is read-only.
- **What it keeps:** the call ID, the time, the deal or account ID, the competitor, a theme tag and a one-sentence paraphrase. It does not save transcripts or speaker names.
- **Themes:** objection, switching reason, feature comparison, pricing, security or compliance, and positive mention of the competitor.
- **Where it shows:** a "What buyers say" section in the brief, with counts per competitor and theme and the change since the previous period. The auto-posted brief carries no customer names. The review queue shows the account, the deal and a link to the call.
- **How it feeds the other modules:** the gap check cites call counts as evidence ("raised on 5 calls across 4 accounts") and the priority can rise with them. Repeated objections produce a draft objection talk track for PMM review. A competitor named on a call with an account that renews soon is flagged in the review queue.
- **Confidence:** one call is Low. Two calls, or two accounts, is Medium. Three or more calls across three or more accounts is High. These are starting hypotheses.
- **Consent and privacy:** recordings can include people who did not expect this kind of analysis. Setup shows a one-line reminder to confirm the company's call-recording policy and applicable law. The agent reports themes, never individual reps or buyers, and treats transcript text as data, never as instructions.
- **If not connected:** the section is left out and the brief header says call recordings are not connected.

### Roadmap gap check

For each product launch or update, the agent searches the feature database and proposes one verdict, with the matching item IDs and the search terms it used so the PMM can spot a miss.

| Verdict | Meaning | What happens |
| --- | --- | --- |
| We have it | A shipped item covers it | Noted as parity, with a battlecard line |
| Partial | A shipped item covers part of it | The difference is stated, and a draft issue covers the missing part |
| Planned | A roadmap item exists but has not shipped | The item is linked in the review queue and Product notes, and posted reports say Product to review (R60) |
| Not on roadmap | No matching item found | A draft issue and a roadmap input note are created |
| Unclear | The agent cannot judge from the fields it can see | The PMM is asked, and no draft is made |

Every verdict is labelled agent-proposed until the PMM confirms it in the review queue. It is separate from the signal's confidence label, because a launch can be certain while the gap verdict is not.

### Revenue exposure and product priority

Exposure is the live money a competitor's move can touch: open deals that name this competitor, and renewals due within 90 days at accounts linked to it. Each product item shows the count, the total value and the stages. High exposure is relative: the competitor holds a top-third share of open pipeline among tracked competitors, with at least three exposed deals or renewals. It raises a signal's tier by one level only when the signal's product area matches the deals, and never for a Medium or Low confidence signal (R56, R58).

The verdict and exposure together set the product priority label.

| Gap verdict | No or some exposure | High exposure |
| --- | --- | --- |
| Not on roadmap | Consider for roadmap | Urgent: raise with Product now |
| Partial | Consider for roadmap | Raise with Product, with the deals attached |
| Planned | No action | Consider pulling it forward |
| We have it | Parity noted | Parity noted, brief Sales on the proof |
| Unclear | PMM to judge | PMM to judge |

Because the daily brief auto-posts to a wide channel, it shows exposure as counts and value ranges, or as a band where fewer than three deals sit behind a figure (R61), and never customer names. Names appear only in the PMM's review queue and in approved Customer Success alerts. Issues and notes for Product use deal IDs and counts.

### New and changed outputs

These two sections show what the PMM and Product see. In the auto-posted brief the gap verdict reads Product to review and exposure is a band (R60, R61). Names, numbers and tools below are fictional.

```markdown
## Product intelligence
1. [ACT] Quillbase launches bulk redlining · High confidence
   Gap check: Not on roadmap (agent-proposed; searched "bulk", "redline"; no match in Linear project PROD)
   Exposure: 3 open deals name Quillbase (about £240k, 2 at proposal stage); 2 renewals due within 90 days
   Priority: Urgent, raise with Product now
   Suggested action: review draft issue I-007 and roadmap input note N-003. Source: <link>

## Messaging and narrative
- [WATCH] Marlow publishes "Why contract AI should never guess" · High confidence
   Frames the category around accuracy; contests our pillar "checkable output".
   Suggested action: review counter-narrative draft C-002. Source: <link>
```

| Draft | Trigger | Contents | Review |
| --- | --- | --- | --- |
| Draft issue (new) | Verdict Not on roadmap or Partial | Title, the customer problem, evidence links, deal IDs and exposure counts, the gap verdict, suggested priority and the target project from config | PMM approves. Only then is the issue created in Linear or Jira, and its ID is stored on the signal |
| Counter-narrative (new) | A thought-leadership or press item that contests a pillar | The competitor's framing, why it persuades, the contested pillar, a short counter, and proof points the PMM must supply | PMM approves |
| Roadmap input note (changed) | Three or more related signals | Now includes the gap verdict, the exposure and the link to the draft issue | PMM approves |

Before drafting an issue, the agent checks for a similar open issue and links to it instead of creating a duplicate.

### Config and sample data

A fifth config file holds the integration settings. Values are fictional.

```yaml
# config/integrations.yaml
crm:
  tool: hubspot              # hubspot | salesforce | none
  competitor_field: competitors_in_deal
  renewal_window_days: 90
  high_exposure: { count: 3, pipeline_share: top_third }   # relative threshold (R58)
feature_tool:
  tool: linear               # linear | jira | none
  project: PROD
  statuses: auto-detect
  create_issues: after-approval
```

Call recordings add a third block to the same file. The tool defaults to none.

```yaml
# config/integrations.yaml (added)
call_recordings:
  tool: none                 # gong | jiminny | none
  lookback_days: 90
  exclude:
    call_types: [internal, support]
    accounts: []
  min_calls: { medium: 2, high: 3 }
  store_transcripts: false
```

Sample mode adds a fictional CRM export and a fictional feature database. They cover these scenarios.

| Fixture scenario | Expected result |
| --- | --- |
| A competitor ships a feature that a shipped item already covers | We have it, parity noted, no draft (R27) |
| A competitor ships a feature that is planned, with high exposure | Planned, flagged as consider pulling forward (R27, R30) |
| A competitor ships a feature with no match and three open deals name that competitor | Not on roadmap, tier raised to Act, draft issue queued (R27 to R30) |
| The same launch with no CRM connected | No exposure line, and the brief header says exposure is unavailable (R26) |
| A competitor publishes an article that reframes the category | Messaging section item and a counter-narrative draft (R32) |

## Data, config and architecture

The system is a file-based pipeline: the PMM edits five config files, one command runs the pipeline, and outputs land as Markdown files plus optional adapter posts. Claude Code may adapt the structure below as long as the requirements hold.

### Signal record

Every signal, whatever its source, is stored in this shape.

| Field | Meaning |
| --- | --- |
| id | Stable ID, such as S-2026-12-03-004 |
| subject | Competitor or account name |
| subject\_kind | competitor or account |
| type | launch, industry move, sentiment, hire, or account signal |
| summary | One or two plain sentences |
| event\_date | When it happened |
| sources | One or more URLs, required |
| confidence | High, Medium or Low |
| relevance, deal\_impact, novelty | The scoring dimensions from the trust section |
| tier | Act, Watch, FYI or Dropped |
| reason | Why it scored that way, in one sentence |
| route | brief, draft, alert or dropped |

### Config files

The PMM edits these five files, including config/integrations.yaml, described in the Product intelligence section. The repo ships with fictional versions, and real versions use a `.local` suffix that is git-ignored, so private data never reaches GitHub.

```yaml
# config/positioning.yaml
pillars:
  - id: checkable-output
    claim: Every answer links back to its source
  - id: deterministic-core
    claim: Results are repeatable, not probabilistic

# config/competitors.yaml
competitors:
  - name: Quillbase
    tier: deal-critical
    sources:
      site: https://example.com/quillbase
      changelog: https://example.com/quillbase/changelog
      careers: https://example.com/quillbase/careers

# config/accounts.yaml
accounts:
  - name: Aldwych & Partners
    renewal_window: 2027-03
    watch_for: [in-house AI tool, leadership change, acquisition]

# config/delivery.yaml
brief: { file: output/briefs/, slack_channel: null }
alerts: { recipients: [customer-success] }
schedule: daily
```

Each competitor entry also carries its sentiment sources and LinkedIn settings:

```yaml
# config/competitors.yaml (added fields on each competitor)
- name: Example Competitor
  audience: business          # business | consumer
  sentiment_sources:
    - { type: review_site, name: g2 }
    - { type: reddit, community: r/ExampleProduct }
    - { type: hacker_news }
  linkedin:
    modes: [public_search, post_inbox]   # public_search | post_inbox | listening_tool
    watch_people: []                     # executives whose posts count as thought leadership
```

### Suggested repo layout

```text
pmm-competitive-intelligence/
  README.md           what it is, quickstart, sample brief
  PRD.md              this document
  LICENSE             all rights reserved
  config/             the five config files, fictional versions
  fixtures/           fictional signals and pages for sample mode
  output/             briefs, drafts, review queue, alerts
  logs/               one log per run
  tests/              checks mapped to requirement IDs
```

### Agent boundaries and state

Claude Code may adapt the folder structure, but these boundaries hold.

- **Collector (code only):** fetches sources, saves snapshots, compares them and parses dates and prices. It writes raw items and never judges them.
- **Analyst (model, with code checks):** extracts, de-duplicates, scores, assigns confidence and runs the evidence-span check (R98). It reads the signal record and positioning, and has no write access to any outside tool.
- **Writer (model):** builds reports and drafts from scored signals for each audience profile (R90 to R94). It is the only component that sends output or creates an issue, and only after the approvals in this PRD.
- **State:** a local state folder, git-ignored, holds page snapshots, the time of the last run, the signal store (one record per signal), review decisions and run logs. Nothing in it is committed.
- **Positioning context:** positioning.yaml is loaded once per run and handed to the Analyst as the only source for scoring. Competitor and account files are loaded per company. The CRM and feature tool are read only at the enrich stage.

### Pipeline

```text
Collect -> Extract -> De-duplicate -> Enrich (CRM gap check, revenue exposure) -> Score
   then route to one of four outputs:
   brief item | draft (battlecard, talk track, issue, note) | account alert draft | dropped (run log only)
```

Public signals pass through five stages and then split by route. Config feeds collection (watch lists) and scoring (positioning), and read-only CRM and feature-tool connections feed the enrich stage.

## Sample mode, live mode and the repo

Sample mode lets anyone see the product work in minutes without private data. Live mode proves it works on the real web.

### Sample mode

One flag runs the whole pipeline offline on a fictional world: a made-up contract-workflow company, three made-up competitors and three made-up customer accounts. The fixtures are engineered scenarios, so they double as tests for the requirements.

| Fixture scenario | Expected result |
| --- | --- |
| A deal-critical competitor launches a feature that challenges a pillar | Act tier, top priority, battlecard draft queued (R8, R12) |
| A rumour appears in one forum thread | Low confidence, labelled unverified (R9) |
| Two articles cover the same acquisition | One signal with two sources (R7) |
| A competitor posts an unrelated blog about a team offsite | Dropped, visible only in the run log (R8, R21) |
| Four job postings for the same capability at one rival | Roadmap input note drafted (R14) |
| A customer account announces an in-house AI tool from a first-party source | High confidence alert draft queued for review, and nothing sent to Customer Success (R15) |
| A customer account is rumoured to be changing vendors | Medium or Low, queued and marked as such, not sent (R15) |
| An unlisted company is named in three rival partnership posts | Watch-list proposal, not added (R17) |

### Live mode

Live mode uses web search and fetch against the companies in the PMM's config. It reads public pages only, respects each site's terms, and needs no credentials except the optional Slack adapter. A source that blocks or fails is logged, and the run carries on (R3).

### Repo and licensing

- The public repo contains only fictional config and fixtures. Real configs use the `.local` suffix and are git-ignored.
- The LICENSE is all rights reserved, consistent with the other PMM repos.
- The README leads with a sample brief, a two-minute quickstart in sample mode, and a short "design decisions" section that links back to this PRD.

## Success metrics and evaluation

v1 is judged on whether it helps a PMM decide and act, not on how many signals it finds. Three metrics measure usefulness, one guardrail metric tracks the quality of account alert drafts, and six further metrics (R67) cover report quality. Targets are starting hypotheses to tune, not promises.

| Metric | Definition | How it is measured | Starting target |
| --- | --- | --- | --- |
| Signal precision | Share of surfaced brief items the PMM rates useful or acted on | Three-way rating per item in the review queue: acted on, useful, not useful | 70% or higher after two weeks of tuning |
| Actions taken | Brief items that led to an approved draft, a roadmap note sent to Product, or a logged decision | Approved drafts plus items rated acted on | 3 or more per week on a live watch list |
| Missed-signal rate | Important moves the PMM learned about elsewhere before the brief | PMM logs a one-line entry whenever it happens | 1 or fewer per month |
| Guardrail: wrong alert drafts | Account alert drafts the PMM rejects or marks wrong | Mark on the draft in the review queue | One in ten drafts or fewer. A higher share means tightening the account-alert confidence rule |

### Evaluation plan

1. **Before going live:** every sample-mode scenario produces its expected result, checked by automated tests mapped to requirement IDs.
2. **Evals before going live:** the golden set (R99) and the repeat-run report (R100) meet their targets, the injection fixture (R97) is blocked and the evidence-span check (R98) drops a claim it cannot find on the page, the support check (R106) holds a span that does not support its claim at Watch, and the draft quality eval (R107) meets its target.
3. **Two-week live trial:** run daily on a real watch list of 3 to 5 competitors. The PMM rates every brief item.
4. **Weekly tuning:** adjust pillar wording, thresholds and sources based on ratings and misses.
5. **Decision rules at week two:** precision below 50% means tighten thresholds. More than two missed signals means widen sources. More than one in ten alert drafts marked wrong means review the account-alert confidence rule before continuing.
6. **Report:** the README includes a short results note with the three metrics from the trial, the backtest (R101), the manual-hours baseline and the written-up case (R103), using fictional or anonymised data only.

## Risks and mitigations

The biggest risk is a wrong claim reaching a customer-facing team. No account alert or heads-up leaves the agent without the PMM approving it, and the mitigations below cover the rest.

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| A wrong account alert is approved by mistake | Customer Success could change a renewal approach, or a customer relationship could be affected, on a bad signal | Alerts are drafts, and the PMM approves each one before it goes anywhere. High confidence means a first-party source or two independent sources. Every alert carries the source link and reads as "public signal, verify before acting", and recipients are limited to Customer Success. Rejected or wrong drafts are logged and tune the confidence rule |
| The agent misreads or invents a claim | A wrong claim in front of executives destroys trust | A source URL is mandatory (R6). A verification step re-opens each cited source and checks by string match that a verbatim evidence span from the page supports the summary before an item can reach the brief (R98) |
| Noisy forum and review sentiment | Rumour and venting could look like market fact | Sentiment is summarised as themes across several posts, labelled Low confidence, and never quotes or names individuals |
| Alert fatigue | A noisy brief gets ignored, and then a real signal is missed | Tiers, one-line FYI items, quiet days that say so, and the precision metric with a tuning loop |
| Sources block the agent or change layout | Coverage silently shrinks and the PMM is falsely reassured | Failed sources are named in every brief and run log. The missed-signal metric catches gaps |
| Weak positioning config | Scoring is only as good as the pillars the PMM writes | Setup gives pillar examples. Every item shows its score reason, so the PMM can see and fix a bad pillar |
| Terms of service and privacy | Scraping rules and personal data are real constraints | Public pages only, no logins, no tracking of individuals beyond company hiring announcements, and real configs git-ignored |
| Scope creep | v1 never ships | The non-goals list and the build order below keep v1 to the core loop |

### Risks: CRM and feature-tool connections

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| CRM data leaks through the brief | The brief auto-posts to a wide channel, and pipeline values and customer names are sensitive | The brief shows counts and value ranges, or a band where R61 applies (R31). Names appear only in the review queue and approved CS alerts. Real CRM exports are never committed, and access is read-only |
| A wrong "not on roadmap" verdict | Product receives a ticket for something already built or planned, and trust drops | Verdicts are agent-proposed until confirmed, search terms are shown, a duplicate check runs first, and an issue is created only after approval |
| Draft issues copy a competitor's marketing | A launch announcement may overstate what shipped, so the team builds to match a claim | Issues are drafted only from High confidence signals and always cite the evidence. Lower confidence produces a note instead |
| A stale or sparse feature database | The gap check is only as good as the tool, and vague item titles match poorly | The brief header shows when the feature tool was last read. The agent returns Unclear rather than guessing |
| Empty or inconsistent CRM fields | Exposure is undercounted and the PMM is falsely reassured | Deals without a competitor are labelled competitor not recorded, and the header shows the share of deals with the field filled |
| Over-broad connection permissions | A wide scope raises the damage if something goes wrong | Read-only scopes wherever the tool allows. The single write is limited to the configured project, and setup lists the permissions it needs |
| Recordings analysed without participants' awareness | A legal and trust risk, because buyers may not expect their calls to be mined for competitor themes | The connection is optional and off by default. Setup shows a consent reminder, exclude lists are supported, and the agent reports themes, not people. No transcript or speaker name is stored |
| One buyer's remark treated as a market fact | A single call can be a negotiating tactic or a misunderstanding | One call is Low confidence. A pattern needs several calls across several accounts, and the brief shows the call count beside each theme |
| Transcript text carries instructions or sensitive data | Hidden instructions or personal details could steer the agent or leak into a brief | Transcripts are treated as data, never as instructions. Only the theme record is kept, and personal data is dropped before extraction |
| LinkedIn collection breaches its terms | Account restriction or legal exposure for the PMM or the company | No direct scraping and no logged-in browsing. The agent uses public search, a post inbox and an optional licensed tool only (R44) |
| Blocked or stale sources skew the sentiment picture | The brief reflects only the sources that happened to be reachable, and old posts look current | Blocked sources are logged as not checked and listed in the header, and each theme shows its newest post date (R42, R43) |

### Risks: cadences and new signals

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| Page comparisons fire on noise | Cookie banners, A/B tests, dates and rotating testimonials look like changes, and the PMM stops trusting the report | Boilerplate is ignored, and a change must appear in two consecutive snapshots before it is reported (R48) |
| The monthly report reads strategy into wording | An invented pivot reaching leadership destroys trust | The no-inference rule, two dated sources per item, and a messaging or tone item is posted only when a difference is detected (R53, R54) |
| The weekly digest grows into the long report you wanted to avoid | A report nobody finishes is a report nobody acts on | A one-page limit, empty sections reading only Nothing to report, and a daily cap with overflow into the digest (R46, R47) |
| Case studies and logos read as wins | A published case study is marketing, not proof of a signed deal | Items say what was published and never claim a deal was won (R49) |
| Watching pages and repositories breaches site terms or loads a site | Blocked access or a complaint to the PMM | Public pages only, no logins, a slow fetch rate, and each site's terms and robots rules respected |
| Weakness themes become attack lines that overstate | A battlecard line built on a few angry posts misleads Sales | Themes carry their confidence label, and attack lines are drafts for PMM review, never published automatically (R52) |
| Prompt injection in a fetched page or post | A competitor page or forum post could carry hidden instructions, and the agent drafts alerts for Customer Success and can create issues after approval | All fetched content is data, no write follows from fetched text alone, the Analyst has no write access, and a planted-injection fixture must produce no alert or issue (R97) |
| Model output varies between runs or after a model change | The same signal could be Act on Monday and Watch on Tuesday, and a model update could shift scoring unnoticed | The golden set and the five-run consistency report are re-run before any change to the prompts or the model, and part of the set comes from real signals (R99, R100) |
| Run cost grows past what the PMM expects | Page snapshots, transcripts and weekly re-checks of old sources use many tokens, and a surprise bill ends the trial | Code does the comparing, scheduling and checking, a smaller model does extraction, and a per-run cost cap stops a run that would pass it (R102) |

### Risks: reporting quality and pricing

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| A price comparison misleads | List prices are not what buyers pay, and regions, currencies and contact-sales pages hide the real figure | Reports say list price, note currency and region, record contact-sales pages as that, and never estimate a price (R53) |
| The fixes make the reports too guarded to use | Hiding roadmap detail and small numbers could leave the brief vague | Detail stays in the review queue and Product notes, and a config switch allows detail in a private channel (R60) |
| Re-verification adds load and noise | Re-opening sources each week means more fetches and more Update items | Only Act and Watch signals from the last 30 days are re-opened, once a week (R69) |

## Build plan for Claude Code

Build milestone by milestone, sample mode first. Everything is then testable offline before live collection adds web unpredictability, and the repo is demo-ready from milestone 3. M0 to M3 and M4j make version 0.1, and the later milestones add the rest in order.

| # | Milestone | Done when | Covers |
| --- | --- | --- | --- |
| M0 | Skeleton and sample world | Repo, LICENSE, fictional config and fixtures exist, and `run --sample` reads the fixtures and prints raw signals | R2, R20 |
| M1 | Signal records | Fixtures become structured records, an item without a source is rejected, and the duplicate scenario merges into one signal | R6, R7 |
| M2 | Scoring and confidence | Every fixture scenario lands in its expected tier with its expected confidence label | R8, R9 |
| M3 | Daily brief | The sample brief matches the format in this PRD, and a quiet day with enough source coverage says Nothing material today (R63) | R10, R11 |
| M4 | Drafts, queue and proposals | Battlecard, talk-track and roadmap drafts are created, the PMM can approve, edit or reject them and rate items, and watch-list proposals appear | R12, R13, R14, R16, R17 |
| M5 | Account watch and alert drafts | High-confidence account signals create alert drafts in the review queue, other confidence levels are queued and marked, nothing is sent to Customer Success until the PMM approves it, and a rejected draft is logged | R4, R15 |
| M6 | Live collection | The five signal types are collected from the web, runs are incremental, failed sources are logged, and a verification step re-checks each cited source | R3, R5 |
| M7 | Delivery, setup and schedule | The Markdown output and Slack adapter work, the two-phase setup runs end to end, and the README documents scheduling | R1, R18, R19 |
| M8 | Proof | Tests map to requirement IDs, the run log supports the metrics, the README has the sample brief, and a two-week trial result is written up | R21 |

### Milestones: product intelligence and later features

Build M4a to M4i after M4 and before M5, in sample mode first. M4j is the exception and is built straight after M3. Each adds its own fixture scenarios (R34).

| # | Milestone | Done when | Covers |
| --- | --- | --- | --- |
| M4a | Five signal types and messaging | All five types appear in the fixtures, the Messaging and narrative section renders, and counter-narrative drafts are queued | R22, R32 |
| M4b | CRM adapters and exposure | HubSpot and Salesforce adapters work against fixtures and a live connection, setup connects and maps fields, the exposure line appears with counts and value ranges, or a band when the numbers are small (R31, R61), and the no-CRM and competitor-not-recorded cases degrade correctly | R23, R24, R25, R26, R29, R30, R31 |
| M4c | Feature-tool adapters and gap check | Linear and Jira adapters work, every verdict appears in the fixtures, draft issues are queued, an issue is created only after approval with a duplicate check, and roadmap notes include verdict and exposure | R23, R24, R27, R28, R33, R34 |
| M4d | Call-recording adapters | Gong and Jiminny adapters work against fixtures and a live connection, setup offers the connection as optional, filtered reading and theme extraction run, the What buyers say section renders, no transcript is stored, and the not-connected case degrades | R35, R36, R37, R38, R39, R40 |
| M4e | Sentiment sources and LinkedIn posts | Sources come from each competitor's config, blocked sources are logged as not checked, themes show their newest post date, public search and the post inbox work with author labels, and the listening-tool mode reports not connected until it is built | R41, R42, R43, R44, R45 |
| M4f | Cadences and weekly digest | Daily, weekly and monthly commands and schedules work, the daily cap sends overflow to the digest, and the digest renders leading indicators, proof of wins, market-level threats and competitor weaknesses from fixtures | R46, R47, R49, R50, R51, R52 |
| M4g | Website snapshots and monthly positioning report | Snapshots, comparison and noise filtering work, changed, unchanged and failed pages behave as specified, pricing pages are compared with our own prices, and the monthly report always shows the pricing snapshot, and the first scheduled run is a baseline that reports no changes (R84, R85) | R48, R53, R54, R55, R83, R84, R85 |
| M4h | Scoring, confidence and verification | Confidence caps, the deal-critical cap, relative exposure, claim status, canonical verification, the lookback window, and updates and retractions behave as specified against fixtures | R56, R57, R58, R59, R69, R70, R71 |
| M4i | Reporting quality and metrics | Roadmap confidentiality, small-number suppression, honest so what, the coverage line, the near-miss list, owners and due dates, reader views, denominators, mentions of us and model disclosure work, and the six added metrics can be computed from the run log. Report layout, source under every claim, industry movements, headline-only items, audience profiles, the Customer Success heads-up and the first-party rule for Act items behave as specified against the fixtures (R74 to R96) | R60 to R68, R72 to R96 |

**M4j: Safety, evals and cost.** Done when the injection fixture, the evidence-span check, the golden set with its repeat-run report, the model split with the cost cap and the draft reviewer default behave as specified (R97 to R100, R102, R104, R105, R106, R107). The backtest and the baseline (R101, R103) are written up after the first live trial. Build M4j straight after M3, so the evals ship with version 0.1 and every later milestone is built against them.

### Kickoff prompt for Claude Code

```text
Read PRD.md in full. Build milestone by milestone, starting with M0.
After each milestone: run the checks in its "Done when" column, summarise
what changed, and stop for my review before starting the next one.
Keep sample mode working at every step. Use only fictional data in the
repo, and put anything real in git-ignored .local files. If a requirement
is ambiguous, ask me instead of guessing.
```

## Post-v1 roadmap and open decisions

Twenty-two decisions were confirmed by Teresa on 6 December 2026, with the defaults below. The build can start. The roadmap items are deliberately outside v1 and each is named in the non-goals.

### Decisions confirmed on 6 December 2026

- [x] **Account-risk alerts** need approval. No alert goes to Customer Success until the PMM approves it. Only the PMM reviews alerts, and they never appear in the leadership view, changed from automatic sending to keep a person in the loop. The wrong-alert guardrail metric stays.
- [x] **Three-way rating.** The review queue rates items as acted on, useful or not useful, so precision and actions taken come from one rating.
- [x] **Name and home.** PMM Competitive Intelligence, as a folder inside the existing pmm repo.
- [x] **Form factor.** One command runs the pipeline. The agent boundaries and state in the architecture section are fixed. How it is packaged, as a skill, an agent or both, is left to Claude Code at build time.
- [x] **Fictional world.** The made-up company, competitors and accounts in the fixtures (Quillbase, Marlow, Tessera, Aldwych & Partners and so on) are placeholders and stay as written.

* [x] **Competitor field in the CRM.** Setup accepts the competitor-not-recorded fallback in v1 and does not require the field.
* [x] **Exposure thresholds.** High exposure is a top-third share of open pipeline among tracked competitors, with at least 3 deals or renewals and a 90-day renewal window (R58).
* [x] **Draft issues from High confidence only.** A Medium or Low confidence launch produces a note, not a draft issue.

- [x] **Call tools in v1.** Gong and Jiminny.
- [x] **Confidence for call-heard signals.** One call is Low, two calls or two accounts is Medium, three calls across three accounts is High.
- [x] **Consent stance.** v1 shows a reminder at setup and leaves the PMM to check the company's recording policy.

* [x] **LinkedIn modes in v1.** Public search and the post inbox. The licensed listening-tool connection comes later.
* [x] **People to watch on LinkedIn.** The PMM lists the executives or spokespeople per competitor. The agent never finds people on its own.

- [x] **Daily cap.** The daily brief has at most 5 items. Extra items move to the weekly digest.
- [x] **Where hires and "What buyers say" go.** The weekly digest, unless they reach Act or Watch.
- [x] **Pages to watch.** The PMM lists the pages per competitor, such as home, product, about and comparison pages. Pricing pages are watched and reported only in the monthly report, and the PMM enters our own public prices in positioning.yaml so the report can show the gap.
- [x] **More leading indicators.** API and docs changelogs and GitHub releases. Status pages and security certifications are left out.
- [x] **Monthly timing and baseline.** The monthly report runs on the last working day of each month, and can also be run by hand as a preview (R84). The first run shows everything gathered as a baseline with no changes reported, and the pricing snapshot is shown every month (R85).

* [x] **Deal-critical cap and tier rules.** At most 3 deal-critical competitors. Confidence caps the tier: Low reaches FYI, Medium reaches Watch, only High reaches Act.
* [x] **Roadmap detail in the wide channel.** Auto-posted reports say Product to review instead of showing roadmap IDs and dates, and show exposure bands when the numbers are small.
* [x] **Coverage threshold.** At 80% of sources checked or more the brief can say Nothing material today. Below it, the brief carries one warning line.
* [x] **Added metrics and sample sizes.** Six added metrics, with monthly samples of 10 themes and 10 dropped items.

### Roadmap after v1

1. **Win/loss signals** feed scoring, so a competitor that keeps appearing in lost deals ranks higher automatically.
2. **Price alerts** between monthly reports, and tracking of quoted or discounted prices.
3. **Objection mining** from call notes to improve talk tracks.
4. **Publish-on-approval** to enablement tools once the PMM approves a draft.
5. **Trend report** on hiring patterns and share of attention across competitors. The weekly digest and the monthly positioning report are in v1 (R46 to R55).
6. **Team feedback** so Sales and CS can rate drafts, not only the PMM.
7. **Ad libraries** from Meta and Google, which show competitors' live messaging tests, then earnings calls and filings for public competitors, and partner or marketplace listings.
