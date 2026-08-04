# Review AI Skills Like Permissioned Software

- Status: `draft`
- Platform: LinkedIn
- Voice: grounded founder memo
- Format: escalating capability-and-risk list
- Source: [Claude marketing skills list](../../sources/2026-08-04-claude-marketing-skills/analysis.md)

## Summary

Installing an AI skill says little about whether it deserves trust. Review requirements should increase as a skill moves from generating disposable output to reading sensitive context or taking external action. The post gives founders and operators a practical five-question intake check.

## Draft

I can install an AI skill in one command.

That tells me almost nothing about whether I should trust it.

A writing skill might produce a bad paragraph. I can discard it.

A research skill might read private files or browse logged-in tools.

A connected skill might send a message, change a campaign, or deploy software.

All three can arrive as a small folder containing instructions. They carry very different consequences.

Before I add a skill to an agent workflow, I check five things:

1. Who maintains it, and can I inspect the source?
2. Which data, credentials, and connected accounts can it touch?
3. Does it read, draft, or take action?
4. What evidence will it return after doing the work?
5. Can I stop it or undo the result?

Then I test it on a bounded, non-sensitive task.

As a skill gains authority, I expand the review to permissions, failure behavior, and recovery.

I don't track the number of skills installed. I track which responsibility I am prepared to give each one, and how I will know it completed the work correctly.

## Source and Evidence Notes

- The source Reel supplied the escalating skill-list structure, but its named tools and capability claims were not verified and do not appear in the draft.
- Anton's repository uses skills across writing, research, browser control, and connected workflows, which supports the authority-level distinction.
- No claim is made that a specific skill caused a business outcome.
- If the source structure remains recognizable in publication notes, credit Joshua Stevenson (`@nocode.joshua`) as the stimulus and credit any underlying skill maintainer separately.
