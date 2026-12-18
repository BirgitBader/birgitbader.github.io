# Blog post conventions

## Frontmatter

```yaml
---
title: "Title Case-ish, sentence style is fine"
date: YYYY-MM-DD
description: "One to two sentences."
tags: ["existing-tag"]
draft: true
slug: "slug-here"
---
```

- `description`: not a summary — a contrast/hook sentence (concrete premise → broader takeaway), roughly 150–200 characters. Look at existing posts for tone before writing one.
- `tags`: exactly one tag from the existing curated set — `documentation`, `career`, `craft`, `API docs`, `knowledge management`. Don't invent a new tag ad hoc; the set stays small and recurring on purpose (see root `CLAUDE.md`). If a post doesn't fit an existing tag, propose a new one explicitly rather than silently expanding the set.
- `slug`: kebab-case.
  - If the title is a single clause, slug the full title (e.g. "The space between how we work and how we document" → `the-space-between-how-we-work-and-how-we-document`).
  - If the title has a colon (hook + subtitle), slug only the hook half (e.g. "Vibing with pride: what rebuilding my website taught me" → `vibing-with-pride`). Keeps URLs short and shareable.
- Filename pattern: `NNN_slug.md` (underscore), `NNN` zero-padded to 3 digits, matching the numeric order of posts. (Post 008 was published with a hyphen, `008-what-rebuilding-my-website-taught-me.md` — a one-off; underscore is the standard going forward.)
- Leave `draft: true` until the post is meant to go live. `draft: false` with a date of today or earlier goes live on the next push (a future date waits for the daily cron build).
- Don't give a new post the same `date` as the previous one (013 and 014 collided once).
- Slug exception: 014 uses the full title slug (`mislabeled-when-products-are-sold-as-projects`) at the author's choice, despite the colon. Ask rather than assume when it's unclear.

## Structure and tone

- **Headings are `###` only.** No `##`, no `####`, no nesting — post 013 once used `##` and was corrected. If a section needs sub-parts, flatten them into sibling `###` sections instead of nesting.
- **No bold lead-ins as pseudo-headings** (e.g. `**Knowledge loss.**`). Use a `###` heading or plain prose. Bold inside list items is fine.
- **Italic lead line**: one line in the pattern "About…", "On…", "Why…" (see 011–013). Uses curly quotes like the body.
- **No closing question or call to action** by default. Exception: 016 deliberately ends on a question that mirrors its question-title, at the author's choice. Ask rather than strip a closing question when it echoes the title.
- **Tone is personal and reflective, not accusatory.** A post that reads as a list of what others do wrong, or as settling a score, is a defect (the husband-proofreader flagged 014 for exactly this). Lead with what worked or what was learned, state the problem second, and avoid blaming words like "nobody", "always", "red flag", "cynicism". Give the other side a fair hearing ("to be fair…", "I get why this happens").
- **Keep employers unrecognizable.** The author still works at the company in many stories. Don't name specific products, teams or timelines (e.g. "portal", "API team", "years"); describe the pattern generically. When unsure, ask whether a colleague would recognize the story.
- **Only claim what the author has verified.** Don't characterize books or people she hasn't read or checked (e.g. a book may be named as "one well-known reference", not summarized). Mentioning someone is fine; don't tag or imply endorsement without being asked.
- **Audience matters.** Ask who the post is for (writers vs. managers/deciders) before restructuring; managers respond to cost and ownership, not documentation jargon. Don't invent numbers — ask, or phrase it qualitatively.

## Local preview

- `hugo server` hides drafts and future-dated posts. To preview an unpublished post: `hugo server -D -F`.
- A local `public/` can contain stale files from old builds and make `tests/check_feed.py` fail with a post-count mismatch; verify with `rm -rf public && hugo && python3 tests/check_feed.py public`.

## Proofreading pass (before publishing)

Do a proofread as an American English native / professional proofreader — grammar, typos, punctuation — and apply fixes directly rather than just listing them:

- **No heading before the first body paragraph** (required — fail the review if violated): the post starts with the optional italic lead line, then straight into a normal paragraph. The first `###` comes only after that paragraph. A heading right after the lead reads as a redundant title and it also breaks the teaser on `/blog/`, `/tags/<slug>/` and in the RSS fallback description, which are built from the text start. If you find one, delete it rather than moving it.
- **Americanize spellings**: realised→realized, colour(s)→color(s), recognise→recognize, learnt→learned, favour→favor, organise→organize, etc.
- **Americanize constructions**: "couldn't have got" → "couldn't have gotten".
- **Em dashes**: use `—` (spaced: ` — `) for asides, not a bare hyphen `-`.
- **Quote/apostrophe style**: this repo uses curly/typographic quotes and apostrophes (`'`, `"`, and `„"` for German-style scare quotes) throughout body text, not straight ones. Normalize any stragglers to match.
- Watch for made-up/misspelled words (e.g. "pixeled" → "pixelated").
- Don't touch intentional voice choices — sentence fragments, starting sentences with "And"/"But", missing Oxford commas — these are consistent stylistic choices across posts, not errors.
