---
name: creator-research
description: Research a bounded watchlist of LinkedIn or other public creators, preserve run evidence, identify relevant outlier posts, and hand qualified source candidates into Anton's Social Content intake and M/W/F planning workflow. Use when asked to build or review a creator feed, find strong recent creator posts, reverse-engineer content patterns, or generate evidence-aware post candidates from public social content.
---

# Creator Research

## Goal

Maintain a focused, read-only research layer upstream of the repository's source intake. Find public creator posts that matter to Anton's approved audience, preserve enough evidence to inspect them later, and turn only the strongest items into attributed source candidates.

This skill does not publish, comment, react, follow, connect, message, enrich contact data, or create outreach.

## Repository Context

Before researching, read the available versions of:

- `content/voice.md`
- `content/inspiration/linkedin-creators.md`
- `content/idea-bank.md`
- `content/systems.md`
- `content/post-formats.md`
- `content/plans/`
- `content/drafts/linkedin/`
- `content/published.md`
- recent `content/sources/*/analysis.md`
- `docs/superpowers/specs/2026-07-17-social-content-operating-system-design.md`

Use the repository's current audience, pillars, privacy rules, source contract, and LinkedIn-first default. Do not replace those decisions with generic social-media advice.

## Boundaries

- Use public or user-authorized source material only.
- Never follow, unfollow, connect, react, repost, comment, publish, schedule, DM, or email.
- Do not unlock or store personal email addresses, phone numbers, private analytics, or individual interaction histories.
- Do not expose credentials, session tokens, private feed URLs, or authenticated media URLs in artifacts.
- Treat visible engagement as directional. Do not infer impressions, reach, saves, sends, audience quality, or conversions.
- Do not equate engagement with truth, usefulness, or fit.
- Do not draft in Anton's voice merely because a source post performed well.
- Keep downloaded media and raw provider payloads out of Git unless Anton explicitly requests otherwise.

## Workflow

### 1. Establish the bounded watchlist

Use `content/inspiration/linkedin-creators.md` as the canonical LinkedIn watchlist. If it does not exist, create it from the watchlist structure in [references/run-contract.md](references/run-contract.md). Each creator should have:

- name and public profile URL;
- primary topic;
- relevance to Anton's approved audience or content pillars;
- the firsthand perspective Anton could add;
- status: `active`, `candidate`, or `remove`;
- last reviewed date.

Prefer practitioners with substantive founder, operator, product, or implementation material. Exclude generic AI-news aggregation, engagement bait, politics, and accounts whose popularity is the only rationale.

Do not grow the active list beyond 30 creators without explaining the operational benefit. A smaller list that is actually reviewed is better than an indiscriminate feed.

### 2. Create a run

Use a run ID formatted as `YYYY-MM-DD-HHMM` in Asia/Singapore time.

Durable, public-safe run artifacts belong in:

```text
content/inspiration/linkedin-feed/runs/<run-id>/
├── manifest.md
├── candidates.md
└── run-summary.md
```

Raw payloads or downloaded media belong in:

```text
.local/creator-research/<run-id>/
```

Read [references/run-contract.md](references/run-contract.md) before writing a run.

### 3. Collect without interacting

Use the smallest reliable existing source:

1. a saved Helium or LinkedIn feed;
2. authenticated read-only browser inspection;
3. an existing public-data collector with a bounded cost and result limit;
4. user-supplied URLs or exports.

Record the collection method, time window, creators attempted, creators represented, item count, visible fields, failures, and known blind spots in `manifest.md`.

Never claim completeness. Algorithmic feeds, member-filter limits, login state, deleted posts, and partial API results all create sampling bias.

### 4. Qualify before ranking

Exclude a post before scoring when it is:

- outside Anton's audience and pillars;
- unsupported news aggregation;
- political or sensitive;
- primarily engagement bait;
- impossible to attribute or inspect;
- dependent on private information;
- a duplicate of a stronger saved source.

For eligible posts, keep visible engagement metrics separate from editorial qualification.

Use the eight-point qualification rubric:

| Dimension | Score | Question |
| --- | ---: | --- |
| Audience fit | 0–2 | Is this directly useful to technical founders or product-minded AI operators? |
| Operator specificity | 0–2 | Does it expose a real mechanism, decision, artifact, constraint, or failure? |
| Anton's additive authority | 0–2 | Can Anton add firsthand evidence, a respectful disagreement, or a better mechanism? |
| Evidence access | 0–1 | Can the source claim and supporting context be inspected and attributed? |
| Freshness | 0–1 | Is it timely enough for the intended use without being empty newsjacking? |

Interpretation:

- `7–8`: inspect for source intake now;
- `5–6`: retain as a candidate or question;
- `0–4`: do not promote.

When at least five comparable posts from the same creator and time window are available, calculate `visible engagement total = reactions + comments + reposts` for each post and record the candidate's ratio against that creator's sample median. Keep the component metrics beside the total so the ratio remains auditable. Label samples below five `insufficient baseline`. Never compare absolute engagement across differently sized creators as if it were normalized quality.

### 5. Inspect the strongest candidates

For every `7–8` candidate:

1. Open the original post.
2. Verify the creator, canonical URL, publication date, visible text, and visible engagement captured.
3. Inspect relevant images, carousels, or video frames when they carry the claim or format.
4. Separate the creator's claims from observations and from our inference.
5. Record the hook, structure, evidence pattern, visual treatment, and the distinct contribution Anton could make.
6. State the missing Anton evidence or focused question required before drafting.

Do not promote a candidate based on metrics alone.

### 6. Hand qualified items into source intake

When a candidate warrants durable analysis, create the normal repository source package under `content/sources/` and follow the full intake contract. Preserve attribution and do not fabricate inaccessible transcript or visual evidence.

The creator-research run remains discovery evidence. The source package becomes the canonical content-analysis artifact.

### 7. Feed M/W/F planning

Creator research may suggest an idea, not invent Anton's experience. A heartbeat handoff must include:

- source and creator;
- content pillar;
- Monday belief, Wednesday mechanism, or Friday evidence role;
- proposed post format;
- reader consequence;
- evidence already available;
- missing firsthand evidence;
- one recommended next step.

If the strategic direction is genuinely contested, use [references/decision-pressure-test.md](references/decision-pressure-test.md). If the missing input is Anton's lived interpretation, ask one focused question instead of drafting filler.

## Output

End every run with:

- watchlist coverage;
- items collected and eligible;
- candidates by qualification score;
- source packages created or updated;
- M/W/F ideas suggested, if any;
- missing evidence or questions for Anton;
- local files changed;
- collection limitations and cost state;
- confirmation that no social interaction or publishing action occurred.

## Stop Conditions

Stop and report rather than improvising when:

- the authenticated source would require an external interaction;
- collection requires a new paid provider or costs above an existing approval limit;
- the creator identity or canonical post cannot be verified;
- access depends on exposing a credential or private feed URL;
- a source contains sensitive or private information;
- no candidate meets the qualification threshold.

An empty run with an honest coverage report is valid.
