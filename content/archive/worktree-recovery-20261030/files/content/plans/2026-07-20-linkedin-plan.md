# LinkedIn Plan: 20-24 July 2026

- Platform: LinkedIn
- Cadence: Monday, Wednesday, Friday
- Goal: establish a consistent evidence-backed publishing rhythm
- Weekly arc: belief, method, operating evidence
- Planning fields: every candidate has one audience job, an explicit production-effort level, firsthand evidence, and a useful success signal
- Publishing boundary: no post moves to Typefully, gets scheduled, or gets published without Anton's approval

## Announcement Prerequisite: Introducing Atoll — Completed

- Role in the sequence: establish the product and founder context before later posts use Atoll as operating evidence
- Audience job: targeted discovery
- Production effort: medium—founder review and product-context accuracy matter more than custom media
- Evidence: Anton's repeated briefing and dispatch burden plus the current, verified Atoll product model
- Success signal: relevant conversations and qualified profile or Atoll interest, not raw engagement alone
- Working hook: `I was spending too much time telling capable AI agents what to do next.`
- Core point: Anton built Atoll to reduce the repeated work of briefing and dispatching agents. It gives agents doing technical or non-technical business work a shared system of goals, KPIs, initiatives, tasks, identity, permissions, and live heartbeat context.
- Source: [Atoll announcement direction](../sources/2026-07-20-atoll-announcement/analysis.md)
- Concise draft: [Introducing Atoll](../drafts/linkedin/introducing-atoll.md)
- Founder-memo draft: [Introducing Atoll: Founder Memo](../drafts/linkedin/introducing-atoll-founder-memo.md)
- Structural inspiration for the second draft: [Jack Dorsey's Buzz introduction](../sources/2026-07-24-jack-dorsey-buzz-intro/analysis.md)
- Published: 2026-07-27 at 15:51 Asia/Singapore
- Published version: [Introducing Atoll: Founder Memo](../drafts/linkedin/introducing-atoll-founder-memo.md)
- LinkedIn: https://www.linkedin.com/feed/update/urn:li:share:7487414280233828352
- Sequencing decision: completed; later posts can now use Atoll as established operating context

## Monday, 20 July: Agent autonomy follows verification

- Role in the week: belief
- Audience job: expertise
- Production effort: low once the evidence is confirmed; currently medium because the verification-loop evidence still needs tightening
- Success signal: relevant conversations about verification and autonomy, plus qualified profile interest
- Working hook: `Browser-based testing is what made me comfortable letting AI agents deploy to production.`
- Core point: Anton grants agents more autonomy when objective tests can verify the result, detect failures, and support recovery. Production deployments have E2E and browser-use checks before and after release. Human communication still depends on context, tone, and relationship judgment.
- Anton-specific evidence:
  - agents deploy to production through strict E2E verification;
  - Codex uses browser-based tests against the live product after deployment;
  - browser-use testing has reduced bugs but has not eliminated them;
  - agents may draft human communication, but Anton makes significant edits in roughly 90% of cases and sends the final message himself.
- Source: [Founder posting prompts](../sources/2026-07-18-founder-posting-prompts/analysis.md)
- Draft: [Agent Autonomy Follows Verification](../drafts/linkedin/agent-autonomy-follows-verification.md)
- Format: concise point-of-view post built around the production-versus-communication comparison
- Close: stronger verification should precede greater agent autonomy
- Readiness: local draft needs revision around the loop-engineering thesis after confirming the trigger, stopping rule, recovery path, and one concrete browser-use catch
- Timing: later Monday if approved; otherwise roll this topic to the next Monday slot rather than rushing it

## Wednesday, 22 July: Tokens are the wrong unit for agent work

- Role in the week: method
- Audience job: expertise
- Production effort: medium—the post is concise, but the outcome ledger and cost evidence require careful preparation
- Success signal: operators comparing outcome-level metrics or contributing concrete alternatives to token counts
- Working hook: `I can see how many tokens an AI agent used. That number tells me little about whether the work was worth doing.`
- Core point: teams should measure completed and abandoned outcomes, intervention time, verification effort, repeated work, and effective cost per verified outcome.
- Anton-specific evidence needed:
  - two or three outcomes completed during the intensive Codex day;
  - one example of repeated, failed, or low-value work;
  - the basis for the roughly $1,500 API-credit equivalent, clearly separated from the $200 subscription price.
- Source: [Codex cost and Jevons paradox](../sources/2026-07-17-codex-cost-jevons-paradox/analysis.md)
- Existing draft: [Tokens Are the Wrong Unit for Agentic Software](../drafts/linkedin/tokens-are-the-wrong-unit.md)
- Format: practical field note ending with a five-line cost-per-outcome ledger
- Close: invite operators to compare their agent metrics with the outcomes they would pay for
- Readiness: developed draft, parked pending a firsthand evidence brief
- Timing: resume after the evidence is captured and reviewed; publish only after approval

## Friday, 24 July: Two control-loop mistakes broke my Monday automation

- Role in the week: operating evidence
- Audience job: connection
- Production effort: low—a short text incident review using already-verified evidence; no custom media required
- Success signal: relevant questions or examples from builders about scheduler, ownership, and trigger failures
- Working hook: `My content automation missed its first Monday run. Two control-loop mistakes caused it.`
- Core point: the automation stored a 09:00 Singapore schedule, but the scheduler interpreted it as 09:00 UTC and targeted 17:00 locally. Atoll also had a relevant issue, but the issue was unassigned, so the heartbeat rules would have returned a no-op even if the run had started.
- Lesson: recurring agent work depends on correct time semantics, ownership, observable run history, and trigger conditions. Model capability cannot compensate for a control loop that never starts.
- Source: Social Content automation diagnosis on 20 July 2026
- Related inspiration: [Context architecture is the durable part of an agent](../inspiration/x-feed/platform-shortlist.md)
- Format: short incident review: expected behavior, two failure points, fix, operating lesson
- Close: ask builders whether they test the scheduler and ownership path, not just the agent prompt
- Readiness: evidence is verified; Anton needs to confirm the internal incident is public-safe before drafting
- Timing: draft Thursday; review Friday morning

## Production Order

1. Review and approve or edit the agent-autonomy draft.
2. Capture and review the firsthand evidence brief for the tokens post.
3. Confirm whether the automation incident can be discussed publicly.
4. Draft and review each post separately. Do not create Typefully items or posting times until Anton approves the copy and scheduling action.

## Deferred Angles

- `If Codex became 90% cheaper, I would not spend 90% less`: keep deferred until firsthand evidence supports the stronger economic claim.
- `Skills are executable SOPs`: keep as a future method post once one recurring workflow has a clean before-and-after example.
- `A benchmark is not a business`: keep parked until there is a specific operational failure or readiness check Anton can disclose.
