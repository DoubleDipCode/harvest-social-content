---
name: linkedin-technical-visuals
description: Create LinkedIn image concepts and image-generation prompts for technical, AI-agent, developer-tool, infrastructure, API, CLI, workflow, automation, and skills-related posts. Use when the user wants LinkedIn visuals, image options, hero graphics, carousel cover directions, or social images in a dark high-contrast technical/editorial style similar to agent infrastructure launch graphics, while allowing looser adaptation when the post calls for another visual treatment.
---

# LinkedIn Technical Visuals

## Goal

Create three LinkedIn image options that make technical posts feel concrete, premium, and scannable. Default to a dark agent-infrastructure aesthetic for AI-agent, skills, CLI/API, automation, and developer-workflow topics, but adapt the style to the post instead of forcing it every time.

Use the `imagegen` skill to generate raster images after shaping prompts.

## Inputs

Use the post draft, content angle, CTA, and any product context. If the user provides a reference image, treat it as style direction, not something to copy exactly.

Reference style asset:

- `assets/agent-infrastructure-reference.png` shows the preferred dark technical/editorial direction: bold headline, blurred dashboard, terminal/API panel, blue/green neon accents, and clear visual hierarchy.

Read [references/style-guide.md](references/style-guide.md) before generating prompts.

## Workflow

1. Identify the post's visual job:
   - Explain a technical concept
   - Sell a reusable skill/package
   - Promote a lead magnet
   - Announce a product/workflow
   - Make a contrarian point memorable

2. Pick three distinct directions:
   - **Headline hero**: bold readable premise with interface panels.
   - **System diagram**: technical architecture or flow without dense labels.
   - **Artifact/product shot**: skill pack, terminal card, repo board, or workflow module as the central object.

3. Generate with `imagegen`:
   - Default count: three images.
   - Default aspect: `16:9` for LinkedIn hero-style posts unless the user asks for portrait/carousel.
   - Use actual short headline text only when the visual depends on it.
   - Keep labels short and high contrast.

4. Present options with:
   - Option name
   - One-sentence rationale
   - Rendered image
   - Saved path

5. If Typefully is in use:
   - Upload only the chosen image unless the user asks to attach all options.
   - If attaching multiple options for review, make clear they are draft options, not final post media.

## Rules

- Do not use generic desk/productivity stock scenes when the post is about technical infrastructure, skills, agents, APIs, or workflows.
- Do not use real brand logos or platform icons unless the user provides them and asks for them.
- Avoid dense fake UI, tiny unreadable labels, and pseudo-code walls.
- Prioritize a clear headline or single focal object over decorative complexity.
- Make text large enough for LinkedIn feed preview.
- Use dark graphite/black backgrounds, cream headline text, blue/green neon accents, glassy panels, terminal cards, API cards, skill modules, data streams, and subtle dashboard depth for the default technical style.
- When the post is not technical, loosen the style while preserving premium clarity and strong hierarchy.

## Output Shape

```markdown
**LinkedIn Image Options**

**Option 1: <name>**
<rationale>
![Option 1](<absolute path>)

**Option 2: <name>**
<rationale>
![Option 2](<absolute path>)

**Option 3: <name>**
<rationale>
![Option 3](<absolute path>)
```
