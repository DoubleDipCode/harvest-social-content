# Agent Autonomy Follows Verification

- Platform: LinkedIn
- Status: local draft, needs revision after loop-engineering evidence check
- Source: [Founder posting prompts](../../sources/2026-07-18-founder-posting-prompts/analysis.md)
- Weekly plan: [20-24 July 2026](../../plans/2026-07-20-linkedin-plan.md)
- Angle: production autonomy and human communication require different verification systems

## Draft

Browser-based testing is what made me comfortable letting AI agents deploy to production.

The agents could already write and ship code. Before I could let them own the whole deployment, I needed the surrounding system to catch their mistakes consistently.

I built a stricter verification loop around the process. Changes go through E2E tests before release, then Codex opens the production product and tests it as a user would. Bugs have not disappeared, but they have become much less frequent since I introduced browser-use testing.

That experience changed how I think about agent autonomy. A permission such as “may deploy to production” should follow a working control system. I need a clear definition of success, a way to catch failures, and a recovery path when something slips through.

Human communication shows where that system reaches its limit. Agents can draft an email, comment, or LinkedIn post, but every message to another person still comes through me. I rewrite around 90% of those drafts because tone, context, and relationships do not have an E2E test.

When I want an agent to own more work, I follow the same sequence: define success, build the checks, add a recovery path, and then expand its permissions.

## Made to Stick Audit

- Overall: **48/60 (8.0/10)** — strong, with room for one concrete incident or measured result.
- Simple: **9/10** — one core message: verification infrastructure determines how much autonomy an agent can safely own.
- Unexpected: **9/10** — agents may deploy to production while human communication still requires review.
- Concrete: **8/10** — E2E tests, browser-use checks, production testing, and the 90% rewrite rate make the system visible.
- Credible: **8/10** — grounded in Anton's operating practice and candid that bugs still happen; no unsupported metric is claimed.
- Emotional: **6/10** — production risk and relationship risk create stakes, but the draft does not include one vivid failure or caught bug.
- Stories: **8/10** — the post moves from capability, through a verification change, to a new operating rule; a specific incident would strengthen the arc.

### What Would Raise the Score

- Add one real bug that browser-use testing caught before or after deployment.
- Add a defensible before-and-after measure, even a small sample such as bugs found across a fixed number of releases.
- Show the recovery path with one concrete example rather than naming it only as a principle.
