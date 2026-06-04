# Harvest Social Content Skill Pack

Turn real agent work sessions into distribution assets without interrupting the original session.

This repo contains a small skill pack for harvesting Codex/agent sessions into:

- LinkedIn posts
- X threads
- lead magnet ideas and comment-keyword CTAs
- LinkedIn image directions
- Typefully draft workflows

The core idea: execution sessions should stay focused. Harvest useful ideas later in a separate content session.

## Skills Included

| Skill | Purpose |
| --- | --- |
| `harvest-social-content` | Reads a thread/session/transcript as source material and drafts LinkedIn, X, lead magnet, CTA, source notes, and Typefully-ready content. |
| `linkedin-technical-visuals` | Creates three LinkedIn visual directions for technical/agentic posts, loosely following a dark agent-infrastructure editorial style. |

## Recommended Install: Skills CLI

If your agent supports the open Agent Skills ecosystem, install directly from GitHub:

```bash
npx skills add DoubleDipCode/harvest-social-content --skill harvest-social-content linkedin-technical-visuals
```

Use one skill without installing:

```bash
npx skills use DoubleDipCode/harvest-social-content --skill harvest-social-content
```

If this repo is under a different owner, replace `DoubleDipCode/harvest-social-content` with the actual GitHub `owner/repo`.

## Codex

Codex can use skills from its configured skills directories or from a project workspace.

Global install with the Skills CLI:

```bash
npx skills add DoubleDipCode/harvest-social-content --skill harvest-social-content linkedin-technical-visuals -g
```

Manual install:

```bash
mkdir -p ~/.codex/skills
cp -R harvest-social-content ~/.codex/skills/
cp -R linkedin-technical-visuals ~/.codex/skills/
```

Project-local usage: clone this repo into a workspace and tell Codex:

```text
Use the skill at ./harvest-social-content to harvest codex://threads/<thread-id> into a LinkedIn post and X thread.
```

## Claude Code

Install with the Skills CLI if available:

```bash
npx skills add DoubleDipCode/harvest-social-content --skill harvest-social-content linkedin-technical-visuals -g
```

Manual install options:

```bash
# User-level
mkdir -p ~/.claude/skills
cp -R harvest-social-content ~/.claude/skills/
cp -R linkedin-technical-visuals ~/.claude/skills/

# Project-level, if your Claude Code setup loads project skills
mkdir -p .claude/skills
cp -R harvest-social-content .claude/skills/
cp -R linkedin-technical-visuals .claude/skills/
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
linkedin-technical-visuals/
  SKILL.md
  references/
  assets/
  agents/
```

Keep each `SKILL.md` at the top of its skill folder. Do not include secrets, local config, or generated one-off media in the zip.

## ChatGPT

ChatGPT skill support depends on account type and product surface. If your workspace supports Agent Skills, import the skill folders or zip through the Skills interface.

If your ChatGPT workspace does not support Skills yet, use the generic fallback:

1. Open `harvest-social-content/SKILL.md` and paste it into a Project instruction or Custom GPT instruction.
2. Upload or paste the relevant files from `references/` when needed.
3. For LinkedIn image style, paste `linkedin-technical-visuals/SKILL.md` and `references/style-guide.md` into the same Project or Custom GPT context.

This fallback will not automatically provide local filesystem/thread tools, but it preserves the workflow and output structure.

## Generic Agent Fallback

Any agent can use the skills as plain instructions:

1. Read `harvest-social-content/SKILL.md`.
2. Read `references/platform-formats.md` before drafting.
3. Read `references/harvest-lens.md` for long or messy sessions.
4. If creating LinkedIn images, read `linkedin-technical-visuals/SKILL.md` and `references/style-guide.md` before generating image prompts.

## Example Prompt

```text
Harvest this Codex thread into a LinkedIn post, X thread, comment-keyword lead magnet, and three LinkedIn image options:

codex://threads/<thread-id>

The lead magnet should be the skill pack itself. Use HARVEST as the comment keyword.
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
python3 /path/to/skill-creator/scripts/quick_validate.py linkedin-technical-visuals
```

## References

- Skills CLI docs: https://skills.sh/docs/cli
- Skills package docs: https://skills.sh/docs
- ChatGPT Skills docs: https://help.openai.com/en/articles/20001066-skills-in-chatgpt
- Claude Skills docs: https://support.claude.com/en/articles/12512180-use-skills-in-claude
- Claude Code skills docs: https://docs.claude.com/en/docs/claude-code/skills
