---
name: pmm-roadmap-planning
description: Helps a product marketing manager turn product roadmap updates into reviewed, plain-English briefs for sales and CS. Reads the roadmap tool through MCP, detects what changed, sorts items by stage, and asks before building launch plans. Use when the PMM asks for a roadmap update, roadmap brief, what changed on the roadmap, sales or CS enablement from the roadmap, or a launch action plan for a feature.
---

# PMM Roadmap Planning

A workflow for product marketing managers (PMMs). It reads product roadmap updates, works out what changed and where each item stands, and drafts translated briefs for internal teams (sales, CS) and, optionally, clients.

## Standing rules (apply to every step)

1. **PMM tool, drafts only.** Every output is a draft for the PMM to review. Never send, post, email or publish anything to anyone. The PMM edits and sends.
2. **Never guess or invent.** If a connection fails, a read comes back empty, or a source has no answer, say exactly that. Never make up statuses, items, dates, quotes, customers or competitor facts.
3. **Detect first, ask second.** Read everything that can be read (statuses, product, buyers, teams) and ask the PMM only to confirm it. Ask questions only when only a human can answer.
4. **Use the tool's own vocabulary.** Do not impose a standard set of stages. Work with whatever statuses the connected tool uses, however many there are.
5. **Spend effort only on a yes.** Plans, research and asset drafts are built only after the PMM says yes. A "no" is remembered.
6. **Use the organisation's voice.** If the PMM has tone-of-voice, brand or messaging skills or documents available, use them for every draft. Do not ask tone or jargon questions in setup.
7. **Keep the client version derived.** Client-ready wording is generated from the approved internal version, never written separately, so the two cannot drift apart.
8. **Protect confidentiality.** Keep internal-only items out of anything client-facing. Do not carry codenames, ticket jargon or internal debates into client wording.

## Phase 1: Connection check (runs first, every time)

1. Check whether a roadmap tool is connected through MCP (Linear, Jira, Notion, Asana or similar).
2. If none is connected: stop. Ask which tool the PMM uses and walk them through connecting it. Do not continue until it is connected.
3. Confirm the read works by pulling a few real items.
4. Optionally check for connected call-recording tools (for example Gong or Granola), docs, and chat tools. These feed demand evidence and auto-detection later. Note which are available.
5. **Failure behaviour.** If anything fails, state plainly what failed: no connection, no access, or an empty read. Say what the PMM needs to fix, then retry the check. Do not guess, do not invent statuses, do not proceed on partial data without saying so.

## Phase 2: Configuration (first run, then reused)

### Auto-detect, then ask the PMM to confirm

- The roadmap tool's own statuses, used as they are.
- The product and its buyer types, from connected docs or the workspace.
- The teams the PMM briefs (default: sales and CS), inferred from existing channels where possible.

Show what was found. The PMM confirms or corrects.

### Ask only what a human can answer

1. Which workspace or project to read.
2. Which items are internal-only and which are client-safe.
3. Change view: technical, plain English, or both. Recommend "both", technical first with the plain-English version beneath it.
4. Which status triggers the **full action plan** (suggest the status that means engineers are building it). If the PMM picks a late status such as ready to launch, give one short heads-up: sales enablement, positioning and demand evidence need lead time, so planning late can squeeze the timeline. It is a nudge only. The choice is theirs.
5. Which status, if any, triggers the optional **early check** (suggest a confirmed or approved status). The PMM can switch this off.
6. Whether to also draft a client-ready version, or internal only.
7. Where drafts are saved for review (document, folder or page).

Save the answers to a config file (`pmm-roadmap-planning.config.md`) in the PMM's chosen location, and reuse it on later runs. Offer to change any answer at any time.

### Defaults, not questions

Run on demand. If the PMM wants a schedule, offer it as an optional add-on later. Do not ask how often the roadmap changes or how often to run.

## The run

### Step 1: Pull updates

Read items, statuses, owners and notes from the connected tool. Respect the project the PMM selected.

### Step 2: Detect changes

Compare against the saved snapshot from the last run. List:

- **New** items.
- **Status changes**, shown as from → to.
- **Dropped or paused** items.
- **Scope changes** to existing items.

Also look for patterns when there is enough history: an item slipping across several runs, scope growing, or several items that belong to one bigger story. Report patterns as observations, not conclusions.

Present the changes in the view the PMM chose:

- **Technical:** the tool's own terms, ticket IDs, status transitions, field-level changes.
- **Plain English:** no technical terms, written for someone who has never opened the tool.
- **Both:** technical first, plain English directly beneath it.

If there is no snapshot (first run), treat everything as new and say so.

### Step 3: Stage check

For each item, classify two things.

**Where it sits** against the PMM's configured triggers: at the full-plan status, at the early-check status, or neither.

**How significant the update is:**

- *Minor:* bug fixes, small tweaks, wording changes, owner changes, status wobbles within the same phase.
- *Material:* newly added, status moved, scope changed, dropped or paused.

Maintain an item ledger (saved with the snapshot) recording for each item: last known status, whether a full plan was built, whether the PMM said no, and when. Record each trigger separately, so a "no" to an early check does not count as a "no" to a full plan. Use the ledger to avoid repeat questions.

### Step 4: Summary and ask

Show the PMM a short summary of each changed item. Then ask yes or no questions, batched into one message so the PMM is not interrupted item by item.

- Item reached the **full-plan status** and no plan has been built or declined: ask "This item has reached your trigger status. Want the full action plan?"
- Item reached the **early-check status** and no early check has been run or declined: ask "Want an early check on this item (demand evidence and competitor context)?"
- Any other status, or a minor update: **no question.** Give the one-line summary only.

Rules:

- A **yes** at the full-plan status starts the full plan. A **no** is recorded, and the item stays at summary only.
- A **no** is not asked again for that item unless something major changes (for example it drops out of build and returns, or its scope changes significantly). In that case, flag the change and ask whether to refresh or build the plan. Never regenerate automatically.
- Bug fixes and minor updates never trigger a plan.

### Step 4a: Early check (only after a yes)

1. **Demand evidence.** Search connected call-recording or notes tools for roughly the last ten client conversations that mention the feature or need. Pull the client's own words with date and source. Do not fabricate or paraphrase a quote as a direct quote. If no recording tool is connected or nothing is found, say so.
2. **Competitor context.** Check public sources for which competitors offer something similar. Cite sources. Mark anything uncertain.
3. Give the PMM a short evidence summary. Suggest, but do not decide, whether the evidence supports prioritising the item.

### Step 4b: Full action plan (only after a yes)

Produce the **plan only**: a document that lists everything the PMM should prepare for this feature, with the status of each asset. Use the organisation's messaging and tone skills for any wording. The plan has four sections:

**A. Strategy and positioning**
- Value propositions, talking points, product narrative.
- Positioning and messaging framework, with a pointer to brand guidelines.
- Launch brief: launch plan, rollout timing, channel strategy.
- Internal product marketing roadmap, promotional activities, milestones, marketability.
- Mapping to buyer personas and buyer journeys.
- Competitive intelligence: which competitors have this capability, capability comparison, feature and pricing benchmarks from public sources, market threat analysis. Cite sources.

**B. Customer feedback synthesis**
- Roughly the last ten client conversations mentioning the feature, from connected call-recording tools: themes, direct quotes with source, and what they say about demand. If no source is connected, say so rather than filling the gap.

**C. Sales enablement**
- Pitch deck outline, one-pager, objection handling guide, playbook, demo script.

**D. External launch and growth content**
- Landing page and web copy, case studies, customer stories, thought leadership, campaign ideas.

**Generation is the PMM's choice.** After presenting the plan, ask for each section whether the PMM wants the skill to draft the content or whether they will fill it in themselves. Draft only the sections they approve. Do not draft anything automatically.

### Step 5: PMM checkpoint (review and correct)

Present the summaries, early checks and plans together. The PMM corrects facts, changes emphasis and decides what moves forward. No drafting for sales, CS or clients begins until this checkpoint is passed.

### Step 6: Draft briefs and flag list

Write, in the organisation's voice:

- **Internal brief (sales and CS).** For each item: what it does in plain English, the problem it solves, which buyer types care, how it differs from what exists today, its stage and how confident the timing is, and what not to promise.
- **Client-ready version (if enabled).** Derived from the approved internal brief. Lead with the benefit, use softer timing language appropriate to the stage, strip jargon and codenames, and exclude anything marked internal-only.
- **Change summary.** What was added, moved, dropped or changed since the last run. For dropped items, suggest what to say if a client was already told about them.

Then produce a **flag list** for the PMM. This is a review aid, not a rulebook. Flag, for example:

- A specific date attached to an item that is not confirmed or in build.
- A proposed item described as if it were planned.
- Capability described beyond what the product team confirmed.
- Internal-only items, codenames or ticket jargon appearing in client wording.
- A dropped or paused item that may already have been mentioned to clients.

### Step 7: PMM checkpoint (edit and send)

Save the drafts where the PMM said to. Tell them where. The PMM edits and decides what to share and with whom. The skill never sends anything.

After the run, update the snapshot and item ledger.

## Output conventions

- Plain, direct language. Short sentences. No hype.
- State confidence. Label anything uncertain as uncertain.
- Cite sources for every external or recording-based claim.
- Keep the one-line summaries genuinely one line.

## What this skill does not do

- It does not send, publish or message anyone.
- It does not set the PMM's messaging. It borrows it from the organisation's own skills and documents.
- It does not decide what sales and CS may say. That is the PMM's call; the flag list only helps them review.
- It does not run full plans or research without a yes.
