# Analysis: Loop Engineering

## What the Term Currently Means

`Loop engineering` is an emerging name for designing the outer system that keeps an agent working without a person writing every next prompt. The recurring elements across the stronger sources are:

1. a trigger that starts the work;
2. a goal or success condition;
3. a verification mechanism that checks the result;
4. a stopping rule or terminal state;
5. persistent memory or state;
6. recovery behavior when verification fails or progress stalls.

The distinction between nearby terms is useful:

- Prompt engineering shapes one instruction.
- Context engineering shapes what the model can see.
- Harness engineering supplies tools, routing, retries, permissions, and evaluators around a run.
- Loop engineering decides when runs start, what feedback sends the agent back to work, when the system stops, and what persists between attempts.

These layers overlap. The new term does not make prompt or harness engineering obsolete.

## How Anton's Production Workflow Fits

Anton's setup contains the verification core of an engineering loop:

- agents can deploy code to production;
- changes pass E2E checks before deployment;
- Codex tests the live product after deployment through browser-use workflows;
- browser-based verification has reduced bugs substantially without eliminating them.

Calling the complete workflow `loop engineering` is accurate if failed checks feed back into another implementation-and-test attempt until a defined stopping condition is met, with state and recovery preserved across attempts. If a human starts each run and the agent performs one build-and-test pass, `closed-loop coding` or `a verification harness` is more precise.

This is an inference from the current description. Before publishing, confirm the actual trigger, stopping rule, retry behavior, recovery path, and state mechanism.

## Andrew Ng's Three-Loop Model

Andrew Ng separates product building into three loops operating at different speeds:

- Agentic coding loop: the agent writes, tests, and revises over minutes.
- Developer-feedback loop: the developer reviews the product and changes the specification over tens of minutes or hours.
- External-feedback loop: users, experiments, and production evidence reshape the product over hours, days, or weeks.

Anton's E2E and browser-use system strengthens the first loop and adds production evidence to it. Anton still owns the higher-level judgment loop, particularly where he has more context than the agent.

Human communication illustrates that boundary. An agent can draft an accurate message, but tone, relationship context, and reputational consequences do not yet have a dependable evaluator. Anton therefore reviews and sends every message himself, significantly rewriting roughly 90% of drafts.

## Strong Claims and Hype to Reject

- `Prompt engineering is dead`: unsupported. Loops still contain prompts, instructions, and context.
- `Self-correction makes agents reliable`: incomplete. Reliability depends on an external or independent verifier, not only the model grading its own work.
- `A loop removes the human`: misleading. Humans still design the objective, checks, permissions, budgets, and escalation path.
- `More autonomy means a more advanced loop`: wrong framing. The right loop depends on whether the work is exploratory, measurable, recurring, or event-driven.
- `Passing tests proves the product is correct`: false. Tests cover defined behavior; comprehension debt, untested paths, and product-judgment errors remain.

The Macedo preprint reports that verification and named terminal states appear more often than automated triggering and durable memory in its hand-coded sample of 50 public loops. That finding is descriptive and early, but it supports a useful caution: many examples marketed as autonomous loops remain manually started or weakly stateful.

## Connection to the Current LinkedIn Post

The prior post focused on an interesting policy contrast: agents may deploy code but cannot communicate with humans. The loop-engineering research gives the post a stronger reason to exist.

Recommended thesis:

> Browser-use testing closed the feedback loop that made production deployment delegable.

The useful lesson for readers is that expanding agent autonomy begins with feedback infrastructure. A team should define success, build an independent check, decide what happens after failure, name the stopping condition, and preserve enough state for the next attempt. Permission comes after that system works.

Human communication remains a short counterexample because the verifier is weak, not the main subject of the post.

## Evidence Still Needed

- one real bug that browser-use testing caught;
- whether the check ran before or after deployment;
- what the agent did after the failure;
- the stopping or escalation condition;
- how state survived between attempts;
- any defensible before-and-after indication of bug frequency.

## Recommended Next Move

Confirm the six evidence points above, then rewrite the LinkedIn draft as Anton's practical field note on closing the agent loop. Use `loop engineering` as emerging terminology, credit the term's current discussion when useful, and lead with Anton's operating evidence rather than the buzzword.
