# Name the Workflow After It Survives

- Status: `draft`
- Platform: LinkedIn
- Voice: grounded founder memo
- Format: evidence-backed named mechanism
- Source: [Unique mechanism method](../../sources/2026-08-04-unique-mechanism-method/analysis.md)

## Summary

A name helps people remember and reuse a workflow only after real execution has exposed its stable steps and failure modes. The post explains Anton's evidence-before-name sequence and applies it to agent operating systems.

## Draft

Most frameworks get named too early.

A clean label can make a half-tested idea feel finished. I name a workflow after testing it against real work.

When I turn agent work into a repeatable operating system, I use this order:

1. Run the workflow against real work.
2. Record the trigger, current state, and allowed actions.
3. Capture where it fails or needs human judgment.
4. Change the process.
5. Run it again.
6. Name it when the label helps someone else understand or use it.

I use “Agent Work Surface” as shorthand for a real set of requirements: work needs an ingress path, persistent state, scoped authority, verification, recovery, and a route back to a person.

I test the name against failure cases. Can someone hear it and predict what should happen when the agent gets stuck, loses context, or reaches an approval boundary?

If the name only describes the happy path, the workflow needs more work.

Run the process enough times to find the awkward parts. Document the corrections. Then choose a name that helps the team carry the mechanism into the next implementation.

## Source and Evidence Notes

- Christian Di Bratto's Reel supplied the stimulus: document a process in detail, name it, and connect it to an outcome.
- This draft changes the order by requiring repeated use, failure evidence, and corrections before naming.
- Agent Work Surface is already documented in Anton's source system with concrete ingress, queue, authority, verification, and escalation examples.
- The post makes no reach, authority-growth, or causal performance claim.
- Credit Christian Di Bratto (`@dibratto`) if the “unique mechanism” framing is discussed directly in accompanying notes or comments.
