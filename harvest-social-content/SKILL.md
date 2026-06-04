---
name: harvest-social-content
description: Turn Codex sessions, thread IDs, or codex://threads/... deeplinks into social media drafts for personal brand and product promotion. Use when the user asks to harvest, repurpose, or convert a Codex conversation/session/thread into a LinkedIn post, X/Twitter thread, launch narrative, founder story, build-in-public update, or social content without distracting or modifying the original session.
---

# Harvest Social Content

## Goal

Harvest useful ideas from a Codex thread into publishable social drafts while treating the source thread as read-only. The default deliverables are one LinkedIn post and one X thread unless the user asks for a different format.

When the user wants lead capture, also turn the harvested idea into a lightweight lead magnet concept and a "comment keyword" CTA plan.

When the user wants LinkedIn content, generate three distinct image concepts/options with the `imagegen` skill unless they explicitly opt out. Present all three for choice before treating any one image as final.

When the strongest lead magnet is the skill itself, package the skill as a public, inspectable skill pack rather than turning it into a PDF. Treat the GitHub repo/install command as the offer, and use comment-keyword social posts to distribute it.

## Inputs

Accept any of these:

- `codex://threads/<thread-id>`
- A raw Codex thread/session ID
- A pasted transcript or excerpt
- The current thread, when the user explicitly says to use it

If product, audience, or voice context exists in local files, read it before asking questions. Check likely files such as `.claude/product-marketing-context.md`, `product-marketing-context.md`, `personal-brand.md`, `products.md`, `content-guidelines.md`, and `voice.md`.

## Read-Only Thread Handling

When the user gives a Codex deeplink or ID:

1. Extract the thread ID from `codex://threads/<thread-id>` or use the raw ID as provided.
2. Use the Codex thread tools to read the source thread. If the thread tool is not loaded, search for `read_thread` with tool discovery first.
3. Do not send messages to, continue, rename, archive, pin, or otherwise mutate the source thread unless the user explicitly asks for that action.
4. Generate all drafts in the current thread, not in the harvested thread.
5. If the thread cannot be read, ask the user to paste the transcript or provide an accessible deeplink.

## Harvest Workflow

1. Identify the source material:
   - Original idea, problem, or tension
   - Concrete build steps, decisions, tradeoffs, failures, surprises, metrics, and before/after moments
   - Product mentions and the non-promotional reason they matter
   - Any claims that need caveats or verification

2. Select one clear content angle:
   - Build-in-public lesson
   - Founder/operator insight
   - Product strategy or positioning lesson
   - Technical workflow or agentic-process lesson
   - Contrarian take grounded in the session

3. Preserve provenance without over-explaining:
   - Base the drafts only on the session plus known local context.
   - Do not invent metrics, customer quotes, launches, partnerships, or outcomes.
   - Mark uncertain claims as optional or rewrite them as observations.

4. Produce the default package:
   - LinkedIn post
   - X thread
   - Suggested hook variants
   - Optional CTA variants
   - Brief source notes: 3-6 bullets naming what was harvested from the thread

Read [references/platform-formats.md](references/platform-formats.md) before drafting. Read [references/harvest-lens.md](references/harvest-lens.md) when the source thread is long, messy, technical, or contains multiple possible angles.

## Companion Writing Skills

When available, compose this skill with the user's installed writing skills:

- Use `social-content` for platform-specific LinkedIn and X/Twitter patterns, hooks, and engagement strategy.
- Use `lead-magnets` when the user wants a content upgrade, downloadable, free resource, "comment for X" offer, or email-capture asset.
- Use `linkedin-technical-visuals` to shape LinkedIn image concepts/prompts for technical, agentic, skills, CLI/API, automation, and developer-workflow posts.
- Use `imagegen` for LinkedIn visual options. Generate three raster image variants by default.
- Use `copywriting` to sharpen clarity, specificity, benefit framing, and CTA options.
- Use `copy-editing` or `stop-slop` when the draft sounds generic, inflated, or too obviously AI-written.

Apply those skills after harvesting the angle and before returning the final drafts. Do not let companion skills override the read-only handling of the source thread.

## LinkedIn Visual Branch

For LinkedIn posts, create three image options that support the idea without relying on tiny text. Use distinct creative directions such as:

- Conceptual/editorial visual: a clean metaphor for the core insight.
- Workflow/productivity visual: a tasteful diagram-like scene or abstract workspace.
- Social-post visual: a polished image that reinforces the LinkedIn post's main point, such as focused work becoming a public insight.

Rules:

- Use `imagegen` built-in mode by default.
- For technical/agentic posts, load `linkedin-technical-visuals` first and follow its dark technical/editorial guidance.
- The three default LinkedIn image options are for the LinkedIn post, not the lead magnet.
- Generate lead-magnet mockup images only when the user explicitly asks for visuals for the downloadable resource.
- For technical/agentic workflow posts, prefer a dark high-contrast interface aesthetic: large readable headline, terminal/API/skill panels, neon blue/green accents, soft depth, blurred dashboard background, and crisp agent-infrastructure motifs.
- Avoid fake UI details, tiny unreadable text, logos, watermarks, and platform badges unless explicitly provided.
- Prefer professional editorial/productivity imagery over generic stock-photo scenes.
- Make the image suitable for LinkedIn feed preview: clear focal point, strong composition, no dense copy.
- Present the three options for user choice before finalizing a selected image.
- If Typefully is being used, upload/attach all three options only when the user asks or when the platform supports multiple media for the draft. Otherwise attach only the selected image.

## Lead Magnet Branch

When lead capture is requested, add this package after the social drafts:

- Lead magnet recommendation: format, title, target buyer stage, and why it fits the audience.
- Content outline: sections/components and expected scope.
- Comment-keyword CTA: 2-4 keyword options and the exact CTA line for LinkedIn and X.
- Fulfillment copy: short DM/email text for delivering the resource later.
- Capture notes: what should be gated, the minimum form fields, and what not to overpromise.

Prefer low-friction lead magnets for harvested-session content: checklist, cheat sheet, document template, Notion template, spreadsheet template, swipe file, or short implementation guide. Do not imply comment-to-DM automation is already configured unless the user confirms it. If fulfillment is not set up, frame the CTA as manual or "we can wire delivery later."

## Skill Pack Lead Magnet

Use this branch when the giveaway is an agent skill, skill pack, prompt workflow, or installable repo.

Default offer:

- Public GitHub repo containing the skill folder(s), README, and examples.
- Install command for `npx skills add <owner>/<repo> --skill <skill-name>`.
- A short example prompt showing how to use the skill.
- Example output showing LinkedIn, X, lead magnet, image options, and Typefully draft flow.

Best practices:

- Keep the skill public and inspectable. Agent skills can influence local tools, so trust matters more than hiding the file behind a gate.
- Gate the curated delivery, walkthrough, example pack, or update list if lead capture is needed; do not make inspection impossible.
- Keep `SKILL.md` concise and procedural. Put longer guidance in one-level `references/` files.
- Include only reusable skill assets. Exclude generated one-off drafts, secrets, local config, and throwaway media.
- Add a README at the repo root with clear install paths for Codex, Claude Code, Claude apps, ChatGPT-compatible skills, and generic copy/paste usage.
- Validate every skill folder with the skill validator before publishing.

Comment-keyword CTA examples:

- `Comment HARVEST and I’ll send you the skill pack.`
- `Comment SKILL and I’ll send the repo + install command.`
- `Comment CONTENT and I’ll send the Codex skill I’m using for this.`

## Style Rules

- Write in the user's likely first-person voice, not as a company press release.
- Make the product promotion earned by the story. Avoid bolting on a sales pitch.
- Prefer concrete detail from the session over generic lessons.
- Keep LinkedIn skimmable with short paragraphs and a clear turn in the middle.
- Keep X thread posts self-contained enough that each post advances the argument.
- Avoid engagement-bait phrasing, inflated certainty, and fake vulnerability.
- Do not include hashtags unless the user asks for them.

## Output Shape

Use this structure unless the user requests another:

```markdown
**LinkedIn**
<post>

**X Thread**
1. <tweet>
2. <tweet>
...

**Hook Options**
- <option>
- <option>
- <option>

**CTA Options**
- <option>
- <option>

**Lead Magnet**
- Recommendation: <format/title>
- Outline: <sections>
- Comment CTA: <keyword and CTA copy>
- Fulfillment Copy: <DM/email text>
- Capture Notes: <gating and form notes>

**LinkedIn Image Options**
- Option 1: <concept and image>
- Option 2: <concept and image>
- Option 3: <concept and image>

**Source Notes**
- <harvested detail>
- <harvested detail>
```

When the source contains several strong angles, give 2-3 angle choices first and draft the strongest one. Keep the final answer compact enough that the user can quickly edit it.
