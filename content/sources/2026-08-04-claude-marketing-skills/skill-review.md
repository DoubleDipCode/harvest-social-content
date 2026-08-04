# Skill Review

Reviewed: 2026-08-04

## Scope and Method

This review maps the seven recoverable items in the Reel transcript to current primary sources. It inspects the canonical repository or vendor documentation where an exact match was found, checks local installation state, and separates prompt-only guidance from scripts, paid services, credentials, and external actions.

The Reel promises ten items, but only seven were recoverable from the source. No missing items or capabilities have been inferred.

No skill was installed or executed. No account was connected, no personal contact data was retrieved, and no campaign, message, or spend was created.

## Findings at a Glance

| # | Transcript item | Identity confidence | Local state | Recommendation |
| --- | --- | --- | --- | --- |
| 1 | Head of Content by Brad Automates | High | Not installed | Adapt selected research patterns; do not install wholesale yet |
| 2 | AI SEO | High | Installed and updated to upstream v2.2.0 on 2026-08-04 | Useful; verify time-sensitive claims before relying on them |
| 3 | Brand Guideline | Medium | Anthropic `brand-guidelines` installed | Do not use as Anton's brand system; it applies Anthropic's visual identity |
| 4 | Anthropic marketing plugin | High | Not installed | Useful reference pack; install only if its connector surface is intentionally scoped |
| 5 | Marketing Council | High | Not installed | Useful for structured dissent and idea pressure-testing; never treat simulation as evidence |
| 6 | Lessie | High | Not installed | Potentially useful for creator discovery, but connected-data and outreach risks require a separate approval-gated evaluation |
| 7 | Campaign Launcher OSS | High | Not installed | Do not install for the Social Content workflow; excessive authority for the present need |

## 1. Head of Content by Brad Automates

- Canonical source: [bradautomates/head-of-content](https://github.com/bradautomates/head-of-content)
- Repository snapshot: MIT; 192 stars and 32 forks at review time; last push 2026-01-23.
- What it is: a six-skill bundle for X, Instagram, YouTube, TikTok, video analysis, and cross-platform content planning—not one standalone skill.
- What it actually does: reads configured creator accounts, uses Apify for X/Instagram/TikTok, TubeLab for YouTube, and Gemini for video analysis; writes raw data, outlier calculations, reports, playbooks, and a two-week idea calendar.
- Useful design patterns:
  - explicit creator/account watchlists;
  - raw-data preservation before synthesis;
  - platform-specific outlier scoring;
  - a separate video-analysis stage for hooks and structure;
  - durable run folders rather than ephemeral chat output.
- Concerns:
  - requires three third-party credentials and sends research inputs or media to external providers;
  - the documented engagement formulas are hand-chosen heuristics, not validated measures of content quality;
  - cross-platform topic matching is primarily keyword intersection and can mistake repeated hype for audience relevance;
  - the setup documentation recommends shell-loading `.env` with `export $(cat .env ...)`, which is brittle around spaces and unsafe for untrusted contents;
  - the bundle is designed around Claude-specific orchestration and would need adaptation to this repository's intake, evidence, and approval contracts.
- Verdict: **adapt, do not copy wholesale**. The account watchlist, raw evidence, outlier report, and durable run-folder ideas are strong candidates for our proactive creator feed. Keep our existing source attribution, transcript uncertainty, privacy, and no-publish boundaries.

## 2. AI SEO

- Canonical source: [`ai-seo` in coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/ai-seo)
- Repository snapshot: MIT; 42,920 stars and 6,763 forks at review time; last push 2026-07-29. Skills.sh reported about 98,100 installs for `ai-seo` at review time.
- Local state: updated from 1.0.0 to the inspected canonical upstream 2.2.0 on 2026-08-04. The installed directory was verified byte-for-byte against the isolated download; its frontmatter and JSON evaluation file parse successfully.
- What it actually does: provides an audit and optimization framework for making content discoverable, extractable, and citable in AI-mediated search. It covers visibility checks, source/citation structure, platform differences, topical coverage, and machine-readable site material.
- Correction to the Reel: this is not simply “rewrite content so ChatGPT and Claude rank it.” It is a guidance skill, and it cannot guarantee citations or ranking.
- Strengths:
  - separates traditional SEO from AI citation visibility;
  - current upstream distinguishes Google's official people-first guidance from tactics aimed at other answer engines;
  - asks for current visibility and competitive evidence before recommending changes.
- Concerns:
  - several quantitative claims inside the skill need source-by-source verification before reuse;
  - platform behavior changes quickly;
  - quantitative and platform-specific claims remain time-sensitive even after updating.
- Verdict: **useful, with verification**. Use it for audits and hypotheses, not ranking promises. Recheck primary platform guidance before consequential SEO changes.

## 3. Brand Guideline

- Canonical match reviewed: [`brand-guidelines` in anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/brand-guidelines)
- Repository snapshot: official Anthropic repository; 166,113 stars and 19,776 forks at review time; last push 2026-07-24. Skills.sh reported about 70,500 installs for this skill.
- Local state: installed.
- What it actually does: applies **Anthropic's** colors, Poppins/Lora typography, and visual styling to artifacts.
- Correction to the Reel: the exact canonical skill does not ingest an arbitrary company's colors, fonts, and voice. It is an Anthropic brand styling skill and largely concerns visual presentation, not voice.
- Better match for the claimed job: Anthropic's marketing plugin includes `brand-review`, which can review content against user-supplied voice, terminology, messaging pillars, style rules, and compliance constraints. It still needs an actual brand source; it does not discover truth from nothing.
- Verdict: **keep installed only for Anthropic-styled artifacts**. Do not use it as Anton's brand system. Our product/brand context and voice rules should remain first-party project documents.

## 4. Anthropic Marketing Plugin

- Canonical source: [`marketing` in anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/main/marketing)
- Repository snapshot: official Anthropic repository; Apache-2.0; 23,274 stars and 2,809 forks at review time; last push 2026-08-04. Plugin manifest version: 1.2.0.
- Local state: not installed as a plugin.
- What it actually includes: seven user-facing commands—draft content, campaign plan, brand review, competitive brief, performance report, SEO audit, and email sequence—plus five underlying knowledge skills.
- Correction to the Reel: the current plugin has seven commands, not six. It supports more than the four named services and preconfigures Slack, Canva, Figma, HubSpot, Amplitude, Notion, Ahrefs, Similarweb, Klaviyo, and Supermetrics MCP endpoints. Gmail and Google Calendar placeholders are present but have empty URLs.
- Strengths:
  - coherent marketing workflow templates;
  - brand review flags unsupported claims and compliance issues;
  - campaign planning is planning-oriented and asks for goals, audience, budget, proof points, and metrics.
- Concerns:
  - installing the plugin exposes a broad connector surface; actual permissions depend on which services are authenticated;
  - generic benchmark numbers in planning guidance should not be treated as current facts without verification;
  - drafting and planning are useful, but connected read/write operations need task-specific approval boundaries.
- Verdict: **reference first; install selectively only if needed**. The repository is useful source material, but our current Social Content workflow already covers much of the drafting and review layer with tighter evidence contracts.

## 5. Marketing Council

- Canonical source: [`marketing-council` in coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/marketing-council)
- Repository context: same MIT marketing-skill pack as AI SEO. Skills.sh reported about 9,700 installs for this skill at review time.
- Local state: not installed.
- What it actually does: seats 1, 3–5, or 12 simulated famous marketers, applies documented frameworks, deliberately includes a dissenter, maps disagreements, and recommends what evidence could settle them.
- Strengths:
  - prominently labels the output as simulation;
  - forbids fabricated quotes and invented endorsements;
  - makes disagreement and decision criteria more important than persona theater;
  - loads only selected advisor dossiers and calls for current research when a position may have changed.
- Concerns:
  - persona simulation can still create false confidence or caricature living people;
  - dossier quality determines output quality;
  - it is not a substitute for customers, current channel data, domain specialists, or experiments.
- Verdict: **good optional ideation tool**. Its disagreement-map pattern is more valuable than the celebrity personas. We can adopt that pattern without installing the skill.

## 6. Lessie

- Canonical sources: [LessieAI/lessie-skill](https://github.com/LessieAI/lessie-skill) and [Lessie's product documentation](https://lessie.ai/lessie-skill)
- Repository snapshot: 28 stars and 3 forks at review time; no GitHub license detected; last push 2026-07-01. The public tree contains `people-search` and `lessie-email` skills.
- Local state: not installed.
- What it actually does: connects an agent to Lessie's remote service for people/company search, profile enrichment, email/phone unlocking, company news, job postings, and web search/fetch. A separate email skill can send individual or bulk email and manage connected inboxes.
- Confirmation of the transcript: the vendor claims searches across 100+ sources, creator discovery, and verified contact enrichment. Accuracy, speed, compliance, and reply-rate numbers are vendor claims, not independently verified here.
- High-risk boundaries:
  - requires a Lessie account and remote MCP/service access;
  - handles personal profile data, work emails, and sometimes phone numbers;
  - some enrichment calls consume credits and some handle-based calls are explicitly non-idempotent;
  - the companion email skill can send messages and run bulk campaigns;
  - the repository has low public adoption signals and no detected license.
- Verdict: **do not install casually**. For the custom creator feed, begin with public LinkedIn creator/post data and no contact enrichment. Evaluate Lessie separately only if creator discovery quality is inadequate, with explicit data-source, retention, cost, privacy, and no-outreach controls. No email/phone unlocking is needed for high-value public comments.

## 7. Campaign Launcher OSS

- Canonical source: [`campaign-launcher-oss`](https://github.com/tekliner/improvado-agentic-frameworks-and-skills/tree/master/skills/campaign-launcher-oss)
- Repository snapshot: hosted in `tekliner/improvado-agentic-frameworks-and-skills`; 10 stars and 3 forks at review time; no repository-level GitHub license detected, although the skill README states MIT; last push 2026-06-24.
- Local state: not installed.
- What it actually does: creates campaign plans and assets, then configures Google Ads, Meta Ads, and email outreach. It supports direct API credentials or Improvado MCP. The zero-key path exports Google Ads CSV and manual creative prompts.
- Safety features present in the text:
  - plan review before channel creation;
  - campaigns created paused;
  - a second activation gate;
  - `validateOnly` before Google/Meta mutations;
  - secrets expected in environment variables.
- Material risks:
  - it requests broad `Bash`, write, agent, and web permissions;
  - it can create ad-platform objects, send email, generate paid creative, and activate spend;
  - it defaults a campaign to USD 500 and 14 days if values are absent;
  - words such as “launch,” “go,” “ready,” or “approved” are accepted as the first gate, which is too broad for our action-time approval standard;
  - implementation is instruction/reference driven rather than backed by a visible test suite in the reviewed directory;
  - credential, advertising-account, privacy, deliverability, compliance, and spend failure modes span several external systems.
- Verdict: **do not install for this project**. If ever evaluated, fork it first, disable activation and email sending by default, remove budget defaults, require exact scoped confirmation for every external mutation, and test only against sandbox/test accounts.

## Recommended Next Actions

1. Borrow Head of Content's public creator watchlist, raw-data capture, outlier analysis, and durable run-folder patterns for the custom LinkedIn feed.
2. Use the updated AI SEO v2.2.0 skill for evidence-gathering and audit structure, while independently verifying unstable platform and performance claims.
3. Keep Anton's brand voice and product context in first-party repository documents; do not confuse Anthropic's `brand-guidelines` with a custom brand system.
4. Borrow Marketing Council's disagreement map when ideas need pressure-testing, but ground final decisions in audience evidence and experiments.
5. Keep Lessie enrichment/outreach and Campaign Launcher outside the Social Content trust boundary unless Anton explicitly opens a separate evaluation.

## Review Limits

- Repository popularity and vendor documentation are provenance signals, not proof of output quality or security.
- No credentials, paid calls, scraping runs, contact enrichment, live campaigns, or behavioral benchmarks were tested.
- Lessie performance/compliance claims and Campaign Launcher outcome claims remain first-party assertions.
- Exact local lockfile provenance was not established for the two installed skills; versions were read from their local `SKILL.md` files.
