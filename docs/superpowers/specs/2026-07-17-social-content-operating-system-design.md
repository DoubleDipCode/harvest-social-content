# Social Content Operating System Design

Date: 2026-07-17

## Purpose

Build Anton's LinkedIn presence around one long-term idea: building and running businesses where AI performs increasing amounts of the day-to-day operating work.

The system should:

- grow qualified awareness and followers among technical founders and product-minded AI operators;
- create qualified interest in Atoll and COIL without turning Anton's account into a product feed;
- turn Anton's real work, shared sources, and Codex tasks into practical content;
- preserve Anton's firsthand perspective rather than generating generic AI commentary;
- establish a consistent Monday, Wednesday, and Friday publishing habit;
- support selective lead magnets and manual comment-to-DM delivery;
- learn from public LinkedIn engagement using Typefully metadata and Apify snapshots.

## Positioning

### Core identity

Anton builds and studies businesses where AI handles increasing amounts of the operating work.

### Primary audience

Technical founders and product-minded operators building B2B SaaS with AI, especially people trying to move AI from a chat tool into a working part of their company.

### Proof

- Head of Applied AI at VMG Digital, responsible for AI rollout and associated change management.
- Builder of Atoll and COIL, agent-native SaaS products with strong CLI and agent experiences.
- Former co-founder of an ad-tech company that was acquired.

The acquisition remains a brief credibility marker. Detailed founder stories are out of scope unless Anton explicitly opens a specific story.

### Voice

Practical and instructional first, supported by thoughtful analysis, direct opinions, and selective personal reflection.

The writing should be concrete, useful, and recognizably Anton's. It should avoid engagement bait, inflated certainty, formulaic AI prose, excessive emojis, and trend commentary without firsthand evidence.

## Content Pillars

### 1. Running businesses with AI — 35%

Systems where AI takes responsibility for recurring operating work: planning, execution, coordination, outbound, analytics, and feedback loops.

### 2. Building agent-native products — 25%

What changes when agents become product users: CLI design, APIs, authentication, permissions, context, observability, reliability, and human approval boundaries. Atoll and COIL are natural evidence.

### 3. Making applied AI work inside companies — 25%

Generalized lessons about adoption, workflow redesign, change management, governance, training, resistance, and measuring value. Do not disclose VMG client information or private company details.

### 4. Builder's field notes — 15%

Lessons from running SaaS and B2C experiments: product judgment, automation, distribution, failures, and unexpected behavior. B2C projects supply evidence without becoming promoted products.

Atoll and COIL do not need a separate promotional pillar. They should appear when they genuinely clarify or prove the lesson.

## Weekly Publishing Rhythm

### Monday: Point of view

A grounded observation about autonomous businesses, AI operations, agent-native software, or applied AI. Its job is to build authority and give the audience a reason to follow.

### Wednesday: Practical system

A framework, workflow, checklist, or implementation lesson the reader can use. This is the most instructional post of the week.

### Friday: Builder's field note

A real thing Anton built, tested, changed, or learned. Atoll or COIL may appear naturally. Comment-keyword lead magnets should usually attach to this format.

The weekly arc is belief, method, evidence.

Maintain a two-week review buffer in Typefully once drafting begins. Every draft remains unscheduled until Anton approves the specific post and time.

## Source Intake

Accepted sources include:

- Instagram clips and posts;
- external blog posts and articles;
- X posts and threads;
- Codex task IDs and `codex://threads/...` links;
- pasted transcripts or excerpts;
- voice notes and weekly interviews;
- rough observations or ideas.

Every source is intentional input, but sharing does not imply endorsement.

For each source:

1. Capture the URL, creator, platform, date received, and extraction status.
2. Preserve the faithful transcript or source text when available.
3. Note relevant visuals, examples, and on-screen text.
4. Infer why Anton shared it and label that inference.
5. Extract beliefs, systems, prompts, hooks, formats, claims, and possible connections to Anton's work.
6. Separate private operating improvements from public content opportunities.
7. Record provenance and required attribution.
8. Flag claims requiring verification.

Downloaded media stays outside Git unless Anton requests otherwise.

## Creator Research Integration

The repository's `creator-research` skill is the canonical workflow for a bounded public creator watchlist and recurring source discovery. It adapts useful research patterns from multi-platform “head of content” systems without importing their credential stack, automatic content generation, or engagement-equals-quality assumptions.

### Role in the system

Creator research sits upstream of source intake:

```text
creator watchlist
  → read-only collection
  → timestamped run evidence
  → relevance and evidence qualification
  → original-post inspection
  → normal source package
  → idea bank / systems / post formats
  → M/W/F heartbeat suggestion
  → draft only when authorized
```

The discovery run is not itself a content brief. A source package under `content/sources/` remains the canonical artifact whenever a creator post is promoted for later content decisions.

### Watchlist

- `content/inspiration/linkedin-creators.md` is the canonical LinkedIn watchlist.
- Keep no more than 30 active creators unless a larger list has a specific operational benefit.
- Every creator needs a direct audience/pillar rationale and a statement of the firsthand perspective Anton could add.
- Popularity alone is not a selection criterion.
- Review the list periodically and remove generic news aggregators, engagement-bait accounts, political material, and persistent low-fit sources.

### Run contract

- Durable public-safe artifacts live under `content/inspiration/linkedin-feed/runs/<run-id>/`.
- Raw payloads and downloaded media live under `.local/creator-research/<run-id>/` and stay outside Git.
- Record method, time window, attempted and represented creators, item count, visible fields, failures, cost, and sampling limits.
- Never store credentials, private feed URLs, contact details, private analytics, authenticated media URLs, or individual interaction histories.

### Qualification

Qualify audience fit, operator specificity, Anton's additive authority, evidence access, and freshness before considering visible engagement. Relative performance may be recorded only against at least five comparable posts from the same creator and time window. Visible metrics remain directional and never imply reach, audience quality, truth, or causal effectiveness.

Inspect the original post and relevant visuals before promotion. Record creator claims separately from observations and repository inference. Do not draft from a high-performing post unless Anton has relevant firsthand evidence or explicitly wants attributed source commentary.

### Automation handoff

The one-time Helium creator-feed setup establishes the initial watchlist and most reliable saved feed. Later read-only runs use the creator-research contract. The recurring M/W/F heartbeat may consume qualified candidates, but it must include the source, pillar, weekly role, format, reader consequence, available evidence, missing evidence, and next step. When firsthand interpretation is missing, it asks Anton one focused question rather than producing filler.

## Thread Harvesting Integration

The repository's `harvest-social-content` skill is the canonical workflow for Codex threads and long implementation sessions.

### Read-only contract

- Read the source task without sending messages, continuing it, renaming it, archiving it, or otherwise mutating it.
- Produce all notes and drafts in the social-content task and repository.
- Preserve what was actually built, decided, tested, corrected, or blocked.
- Never imply a draft shipped, a branch merged, or an outcome occurred when the source only discussed it.

### Harvest sequence

1. Identify the starting problem or belief.
2. Find the moment the approach changed.
3. Extract constraints, tradeoffs, failures, corrections, and surprises.
4. Identify the most concrete artifact or decision.
5. Select one clear angle that serves a content pillar.
6. Ask Anton one focused question if the task lacks his personal interpretation.
7. Draft LinkedIn first only after Anton authorizes content creation.
8. Add X and Instagram adaptations only after a LinkedIn direction is selected.
9. Run finished prose through `stop-slop`.

The local skill's existing output shape remains available, but the repository operating default overrides its multi-platform default: LinkedIn comes first, and other platform versions are opt-in or downstream adaptations.

## Strategic Content Decision Pressure Test

Use `creator-research/references/decision-pressure-test.md` when a consequential editorial decision has a real trade-off. This is a lens-based adaptation of a marketing council: it preserves structured disagreement and the requirement to name evidence that would settle it, without simulating celebrity marketers.

Select three to five relevant lenses and always include the skeptical/base-rate challenge. Available lenses cover audience and positioning, reader usefulness, firsthand evidence, distribution, distinctive memory, product fit, and base rates. Map the underlying disagreement—such as reach versus resonance or timeliness versus durability—then make a recommendation fitted to current evidence, state the strongest objection, and define a tripwire.

Do not run the pressure test for routine wording or format choices. Save a durable decision under `content/decisions/` only when it affects more than one post or changes the operating system.

## Lead Magnet Integration

Use the installed `lead-magnets` skill together with the lead-magnet branch already present in `harvest-social-content`.

### Selection criteria

A lead magnet must:

- solve one specific problem;
- be useful in less than 30 minutes and preferably less than 10;
- come from something Anton actually uses, built, or can defend;
- match the reader's stage and connect naturally to Atoll, COIL, or Anton's authority;
- work as one coherent format rather than a bundle of unrelated assets.

Preferred formats are checklists, cheat sheets, templates, workflow maps, prompt packs, short implementation guides, and public skill packs. Avoid broad ebooks and generic AI guides.

### Frequency

Use one or two comment-keyword posts per month. Do not add a giveaway to every instructional post.

### Candidate families

- An autonomous-workflow brief or operating map.
- An agent-ready SaaS checklist aligned with Atoll.
- An AI outbound job specification or workflow aligned with COIL.
- A reusable skill, prompt, checklist, or implementation map harvested from real work.

### Manual fulfillment v1

1. The reader comments a specific keyword.
2. They connect with Anton if LinkedIn requires it for DM delivery.
3. Anton manually sends the resource link with short fulfillment copy.
4. Typefully scratchpad stores the resource, keyword, source, and aggregate delivery count.
5. Do not claim automated delivery is configured.
6. Do not store recipient names or other personal information in this repository.

For public agent skills, keep the skill inspectable. If lead capture matters, gate the curated walkthrough, example pack, or update list rather than hiding the executable instructions.

## Content Production Flow

1. **Discover:** when useful, run bounded creator research and qualify sources without social interaction.
2. **Capture:** ingest the selected source and store provenance.
3. **Harvest:** extract the idea, system, tension, and evidence.
4. **Connect:** map the source to one content pillar and weekly slot.
5. **Pressure-test:** for a consequential choice, map genuine disagreements and evidence that would settle them.
6. **Interview:** ask one focused question when Anton-specific evidence is missing.
7. **Outline:** use AI to organize Anton's thinking, not impersonate him.
8. **Draft:** write the LinkedIn version after content creation is authorized.
9. **Quality gate:** verify claims, enforce boundaries, preserve attribution, and run `stop-slop`.
10. **Review:** create a Typefully LinkedIn draft tagged `Needs Review`, with private source notes in the scratchpad.
11. **Approve:** Anton approves the exact text before any scheduling action.
12. **Publish and learn:** record the published URL and review public performance through Apify.

## Typefully Integration

Typefully is the review and scheduling system of record.

- Use social set `310603` unless Anton changes the default.
- Create LinkedIn drafts only after Anton authorizes drafting.
- Use existing tags: `Idea`, `Drafting`, `Needs Review`, and `Approved`.
- Put provenance, caveats, lead-magnet details, and private editorial notes in the scratchpad.
- Never publish or schedule without explicit approval of the specific content and action.
- The intended cadence is Monday, Wednesday, and Friday, but the queue time remains unset until Anton approves it.

## Analytics v1

Analytics v1 intentionally excludes LinkedIn's private analytics exports and Atoll/COIL product attribution.

### Typefully ledger

For each post, preserve:

- Typefully draft ID;
- publication date and URL;
- content pillar and weekly slot;
- format and media type;
- product connection, if any;
- CTA type and lead-magnet keyword;
- source references.

### Apify public snapshots

Use `harvestapi/linkedin-profile-posts` through the authenticated Apify CLI.

The baseline run on 2026-07-17 retrieved 25 posts for $0.05005. It returned public reactions, comments, shares, dates, post text, URLs, and media metadata without LinkedIn cookies.

Operating policy:

- Apify actions costing less than $1 are pre-approved.
- Keep each run below $1 through explicit post limits and disabled reaction/comment-detail expansion unless needed.
- Default recurring snapshot: scrape the latest 25 posts without individual reactor or commenter records.
- Report expected and actual cost.
- Store aggregate performance and post-level metrics, not personal information about reactors or commenters.

### Metrics

Use public metrics as directional signals, not a complete performance model.

- reactions;
- comments;
- shares/reposts;
- public engagement total;
- performance by pillar, format, CTA type, and lead-magnet use;
- change between recurring snapshots when available.

Do not infer impressions, reach, follower growth, saves, sends, profile visits, link clicks, or signups from public data.

### Historical baseline

The 25-post sample covered 2025-01-09 through 2026-06-02. Median public performance was five reactions, one comment, and six total visible engagements.

Two comment-keyword posts were major outliers:

- Instagram research agent: 163 reactions, 498 comments, one share.
- Automated meeting preparation: 102 reactions, 148 comments, one share.

The useful pattern is a real problem, a focused agent Anton built, a concrete workflow, and a directly relevant resource. Comment volume is partly produced by the fulfillment mechanism, so it must not be treated as pure editorial quality.

A grounded contrarian post about exaggerated AI automation also performed above the median without a giveaway. Broad AI news and model commentary generally produced weaker public engagement in this small sample.

Use this history as context, not as a constraint. The new strategy starts from the approved positioning and pillars.

## Boundaries

Do not publish:

- VMG client names, client work, internal data, private strategy, or identifiable implementation details;
- stories about colleagues without permission;
- political content;
- family, relationship, health, or personal-finance details;
- sensitive business or revenue metrics;
- defensible details of unfinished product ideas;
- invented personal experiences, results, customer quotes, or traction.

Publicly observable product features and generalized operational lessons are normally safe. Flag ambiguous material for Anton before drafting.

## Repository Responsibilities

- `content/sources/` stores source notes, transcripts, and analysis.
- `content/inspiration/linkedin-creators.md` stores the bounded public LinkedIn creator watchlist.
- `content/inspiration/linkedin-feed/runs/` stores public-safe creator-research manifests, qualified candidates, and run summaries.
- `content/idea-bank.md` stores reusable ideas and evidence gaps.
- `content/systems.md` stores repeatable workflows and frameworks.
- `content/decisions/` stores only strategic content decisions that affect more than one post or alter the operating system.
- `content/voice.md` stores durable audience, voice, goal, and boundary decisions.
- `content/drafts/linkedin/` stores local LinkedIn drafts.
- `content/drafts/x/` and `content/drafts/instagram/` store downstream adaptations.
- `content/published.md` stores confirmed published posts and performance notes.
- A lead-magnet library will store reusable assets, source provenance, fulfillment copy, and product alignment.

The `AGENTS.md`, README, local `harvest-social-content` and `creator-research` skills, Typefully workflow, and analytics instructions should all point to this specification after implementation.

## Failure Handling

- If a source cannot be transcribed or downloaded, preserve available metadata and clearly mark the missing evidence.
- If creator collection is incomplete, preserve the coverage manifest and state the sampling limitation rather than claiming a complete feed.
- If no creator candidate meets the qualification threshold, record an honest empty run and do not manufacture ideas.
- If creator research requires a new paid provider, social interaction, contact enrichment, or credential disclosure, stop and request explicit authorization.
- If a Codex task cannot be read, ask for an accessible task link or pasted transcript.
- If a claim is unstable or consequential, verify it before public use.
- If a source would produce generic content without Anton's input, ask one focused question rather than drafting filler.
- If Typefully is unavailable, retain the approved local draft and do not silently schedule elsewhere.
- If an Apify actor fails, use the approved fallback only when the expected run remains below $1; report the failure and cost status.
- If a lead magnet is not ready for fulfillment, do not publish its comment-keyword CTA.

## Acceptance Criteria

The implemented repository system is complete when:

1. `AGENTS.md` routes Instagram, external-source, Codex-thread, lead-magnet, Typefully, and analytics work through one consistent workflow.
2. The local harvest skill defaults to LinkedIn-first behavior in this repository while preserving read-only source-task handling.
3. Lead-magnet planning produces recommendation, audience stage, format, outline, keyword CTA, fulfillment copy, and measurement notes.
4. Manual fulfillment is represented honestly and never described as automated.
5. Typefully drafts preserve source context in the scratchpad and remain unscheduled until approval.
6. Apify can collect a capped public snapshot and the repository can summarize results without storing reactor or commenter personal data.
7. The four content pillars and Monday/Wednesday/Friday rhythm are documented consistently.
8. No workflow step weakens the privacy, attribution, claim-verification, or publishing-approval boundaries.
9. Creator research can preserve a bounded watchlist, timestamped coverage evidence, qualified candidates, and a source-intake handoff without social interaction or personal contact data.
10. Strategic content choices can be pressure-tested through competing lenses, an explicit disagreement map, and evidence-based tripwires without presenting simulations as real expert review.

## Deferred Scope

- LinkedIn native analytics exports.
- Atoll and COIL UTM attribution and signup tracking.
- Automated comment-to-DM delivery.
- Email capture, newsletter nurture, and CRM integration.
- X and Instagram publishing cadence.
- Automated publishing without per-post approval.
