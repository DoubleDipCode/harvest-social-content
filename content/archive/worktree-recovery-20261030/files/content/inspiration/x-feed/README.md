# X Feed Inspiration Database

This directory stores a curated, read-only inspiration layer sourced from Anton's authenticated X home feed through the installed `birdclaw-feed` skill.

## Files

- `posts.jsonl` is the durable database. Each line is one JSON object representing a unique interesting post.
- `platform-shortlist.md` is the working view used when suggesting what Anton could write about on LinkedIn and X.

## Selection Standard

Retain a post only when it creates a useful connection to one or more of Anton's content pillars:

1. running businesses with AI;
2. building agent-native products;
3. making applied AI work inside companies;
4. builder's field notes.

Novelty, popularity, and appearing in the feed are not enough. Prefer material that can provoke an original, experience-backed observation from Anton. Record weak or consequential claims as requiring validation.

## Database Contract

Every line in `posts.jsonl` must be valid standalone JSON with these fields:

- `x_id`: stable X post ID and deduplication key;
- `url`, `author`, `handle`, `posted_at`, and `first_seen_at`;
- `feed_sources`: `for-you`, `following`, or both;
- `summary`: concise source summary, not an unattributed rewrite for publication;
- `tags`: relevant content-pillar and topic tags;
- `why_interesting`: connection to Anton's positioning;
- `claim_status`: `none`, `validate`, or `validated`;
- `linkedin`: object containing `fit` (`low`, `medium`, `high`) and a possible direction;
- `x`: object containing `fit` (`low`, `medium`, `high`) and a possible direction;
- `status`: `candidate`, `developing`, `used`, or `parked`.

Do not store credentials, cookies, private messages, or unrelated personal-feed material. Keep source attribution and do not treat inclusion as Anton's endorsement.

## Daily Workflow

1. Sample both For You and Following feeds.
2. Deduplicate against `x_id` values already stored.
3. Filter out ads, reactions, generic hype, and unrelated items.
4. Save at most ten genuinely useful new posts per day.
5. Update the platform shortlist without drafting complete posts.
6. Promote a new theme into `content/idea-bank.md` only when it is meaningfully distinct from existing entries.
7. Never post, reply, like, repost, follow, DM, schedule, or create Typefully drafts from this workflow.

