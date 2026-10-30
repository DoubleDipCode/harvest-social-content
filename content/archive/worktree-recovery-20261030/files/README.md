# Harvest Social Content Skill Pack

Turn real agent work sessions into distribution assets without interrupting the original session.

This repo contains a small skill pack for harvesting Codex/agent sessions into:

- LinkedIn posts
- X threads
- lead magnet ideas and comment-keyword CTAs
- Typefully draft workflows
- founder messaging skill-stack playbooks

The core idea: execution sessions should stay focused. Harvest useful ideas later in a separate content session.

## Skills Included

| Skill | Purpose |
| --- | --- |
| `harvest-social-content` | Reads a thread/session/transcript as source material and drafts LinkedIn, X, lead magnet, CTA, source notes, and Typefully-ready content. |
| `founder-messaging-skill-stack` | Bundles, credits, and chains `product-marketing-context`, `obviously-awesome`, `storybrand-messaging`, and `made-to-stick` into one best-order founder messaging workflow. |

## Recommended Install: Skills CLI

If your agent supports the open Agent Skills ecosystem, install directly from GitHub:

```bash
npx skills add DoubleDipCode/harvest-social-content --skill harvest-social-content
npx skills add DoubleDipCode/harvest-social-content --skill founder-messaging-skill-stack
```

Use one skill without installing:

```bash
npx skills use DoubleDipCode/harvest-social-content --skill harvest-social-content
npx skills use DoubleDipCode/harvest-social-content --skill founder-messaging-skill-stack
```

If this repo is under a different owner, replace `DoubleDipCode/harvest-social-content` with the actual GitHub `owner/repo`.

## Codex

Codex can use skills from its configured skills directories or from a project workspace.

Global install with the Skills CLI:

```bash
npx skills add DoubleDipCode/harvest-social-content --skill harvest-social-content -g
```

Manual install:

```bash
mkdir -p ~/.codex/skills
cp -R harvest-social-content ~/.codex/skills/
cp -R founder-messaging-skill-stack ~/.codex/skills/
```

Project-local usage: clone this repo into a workspace and tell Codex:

```text
Use the skill at ./harvest-social-content to harvest codex://threads/<thread-id> into a LinkedIn post and X thread.
Use the skill at ./founder-messaging-skill-stack to turn fuzzy founder beliefs into a positioning, narrative, sticky-message, and pitch package.
```

## Claude Code

Install with the Skills CLI if available:

```bash
npx skills add DoubleDipCode/harvest-social-content --skill harvest-social-content -g
```

Manual install options:

```bash
# User-level
mkdir -p ~/.claude/skills
cp -R harvest-social-content ~/.claude/skills/
cp -R founder-messaging-skill-stack ~/.claude/skills/

# Project-level, if your Claude Code setup loads project skills
mkdir -p .claude/skills
cp -R harvest-social-content .claude/skills/
cp -R founder-messaging-skill-stack .claude/skills/
```

Then prompt Claude Code with:

```text
Use the harvest-social-content skill to turn this session into a LinkedIn post, X thread, and comment-keyword lead magnet.
```

## Claude App / Claude Desktop

If your Claude plan and app version support Skills, add the skill folders through the Skills settings surface, or import a zip containing each skill folder.

Suggested zip structure:

```text
harvest-social-content/
  SKILL.md
  references/
  agents/
founder-messaging-skill-stack/
  SKILL.md
  references/
    original-skills/
```

Keep each `SKILL.md` at the top of its skill folder. Do not include secrets, local config, or generated one-off media in the zip.

## ChatGPT

ChatGPT skill support depends on account type and product surface. If your workspace supports Agent Skills, import the skill folders or zip through the Skills interface.

If your ChatGPT workspace does not support Skills yet, use the generic fallback:

1. Open `harvest-social-content/SKILL.md` and paste it into a Project instruction or Custom GPT instruction.
2. Upload or paste the relevant files from `references/` when needed.

This fallback will not automatically provide local filesystem/thread tools, but it preserves the workflow and output structure.

## Generic Agent Fallback

Any agent can use the skills as plain instructions:

1. Read `harvest-social-content/SKILL.md`.
2. Read `references/platform-formats.md` before drafting.
3. Read `references/harvest-lens.md` for long or messy sessions.

For founder messaging:

1. Read `founder-messaging-skill-stack/SKILL.md`.
2. Use the bundled source skills under `references/original-skills/`.
3. Run the workflow in order; do not jump straight to copy.

## Example Prompt

```text
Harvest this Codex thread into a LinkedIn post, X thread, and comment-keyword lead magnet:

codex://threads/<thread-id>

The lead magnet should be the skill pack itself. Use HARVEST as the comment keyword.
```

```text
Use founder-messaging-skill-stack to create a marketing strategy package for this product.

Read the repo, current marketing pages, and docs first. Credit the original four skills and run them in order:
product-marketing-context, obviously-awesome, storybrand-messaging, made-to-stick.
```

## Publishing Notes

The skill pack itself is the lead magnet. Keep the repo public so builders can inspect the skills before installing them.

For lead capture, gate the curated delivery instead of hiding the source:

- walkthrough post
- install instructions
- example output
- update list
- bonus Typefully workflow

Example CTA:

```text
Comment HARVEST and I’ll send you the skill pack I’m using to turn real work sessions into LinkedIn posts, X threads, and lead magnets.
```

## Validation

Validate each skill folder before publishing:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py harvest-social-content
python3 /path/to/skill-creator/scripts/quick_validate.py founder-messaging-skill-stack
```

## References

- Skills CLI docs: https://skills.sh/docs/cli
- Skills package docs: https://skills.sh/docs
- ChatGPT Skills docs: https://help.openai.com/en/articles/20001066-skills-in-chatgpt
- Claude Skills docs: https://support.claude.com/en/articles/12512180-use-skills-in-claude
- Claude Code skills docs: https://docs.claude.com/en/docs/claude-code/skills
