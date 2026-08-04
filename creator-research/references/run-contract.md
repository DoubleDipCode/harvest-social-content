# Creator Research Run Contract

Use these structures for durable, public-safe creator-research artifacts. Keep raw provider payloads and downloaded media under `.local/creator-research/`, not in these files.

## Watchlist Row

```markdown
| Creator | Profile | Primary topic | Relevance | Anton's additive perspective | Status | Last reviewed |
| --- | --- | --- | --- | --- | --- | --- |
| Name | https://www.linkedin.com/in/... | Agent-native products | Direct audience overlap | Firsthand CLI and approval design evidence | active | YYYY-MM-DD |
```

The additive-perspective field is mandatory. A creator is not useful merely because they are large.

## `manifest.md`

```markdown
# Creator Research Manifest

- Run ID: YYYY-MM-DD-HHMM
- Started: ISO-8601 timestamp with timezone
- Collection method: Helium saved feed / authenticated read-only browser / bounded public collector / supplied URLs
- Time window requested:
- Creators attempted:
- Creators represented:
- Items collected:
- Visible fields captured:
- Raw local path: `.local/creator-research/<run-id>/`
- Cost expected:
- Cost actual:

## Sampling Limits

- Feed or filter limitations:
- Missing creators or fields:
- Authentication limitations:
- Other selection bias:
```

Never put credentials, session tokens, private feed URLs, or authenticated media URLs in the manifest.

## Candidate Card

```markdown
## Creator — concise post label

- Canonical URL:
- Published:
- Captured:
- Visible metrics: reactions N; comments N; reposts N; other fields unavailable
- Creator baseline: candidate visible-engagement total / creator sample median = ratio, or `insufficient baseline`
- Qualification: N/8
  - Audience fit: N/2
  - Operator specificity: N/2
  - Anton's additive authority: N/2
  - Evidence access: N/1
  - Freshness: N/1
- Source claim:
- Hook and structure:
- Evidence or artifact shown:
- Visual inspection:
- Anton-specific contribution:
- Missing evidence or focused question:
- Suggested pillar:
- Suggested M/W/F role:
- Suggested post format:
- Disposition: `source-intake-now` / `retain-candidate` / `do-not-promote`
```

Visible metrics are a snapshot, not a claim about reach or causal effectiveness.

## `run-summary.md`

```markdown
# Creator Research Run Summary

## Coverage

- Active watchlist:
- Creators represented:
- Posts collected:
- Eligible after qualification:

## Strongest Candidates

| Candidate | Score | Relative visible performance | Anton contribution | Disposition |
| --- | ---: | ---: | --- | --- |

## Source Intake

- Packages created or updated:
- Candidates awaiting inspection:

## Planning Handoff

| Source | Pillar | M/W/F role | Format | Reader consequence | Evidence available | Missing evidence | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |

## Limits and Cost

- Sampling limits:
- Failed collection:
- Expected / actual cost:

## Safety Confirmation

No follow, connection, reaction, repost, comment, publication, schedule, DM, email, or contact-enrichment action occurred.
```
