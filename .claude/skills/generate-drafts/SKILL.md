You are running the `/generate-drafts` skill for TweetIntelligence.

**Goal:** Read today's trending tweets and brand voice, generate brand-aligned draft variants, score them, filter out weak drafts, and write a dated drafts file for human review.

---

## Step 1 — Load Inputs

Get today's date in YYYY-MM-DD format.

**Find the trending tweets file:**
- Look for `outputs/YYYY-MM-DD_trending_tweets.md` (today's file first)
- If today's file doesn't exist, find the most recently dated file in `outputs/` matching `*_trending_tweets.md`
- If no trending tweets file exists at all, tell the user: "No trending tweets file found in outputs/. Run /trend first." Then stop.
- Note which date's file you are using.

**Read these files:**
- The trending tweets file found above
- `brand_voice.md` — if missing, tell the user: "brand_voice.md is missing. Create it before running /generate-drafts." Then stop.
- `approved_posts.md` — if missing or empty, note it and continue (no repeat-avoidance needed yet)

---

## Step 2 — Extract Patterns

From the trending tweets file, identify the distinct pattern tags that appear across the top-performing tweets. Group tweets by their primary pattern tag.

For each unique pattern tag with 2 or more tweets behind it, flag it as a "validated pattern" — enough signal to draft against.

Limit yourself to the top 5 validated patterns to keep the drafts file focused.

---

## Step 3 — Generate Draft Variants

For each validated pattern, generate 2–3 draft tweet variants adapted to the brand voice defined in `brand_voice.md`.

For each draft:
- Apply the structural pattern from the source tweet (hook type, format, CTA style)
- Use the brand's tone, vocabulary, and style — not the source account's voice
- Ensure the content topic is relevant to the brand's subject matter
- Do NOT copy source tweet language directly — the draft must be original
- Keep tweet length appropriate: under 280 characters for single tweets, or clearly formatted as a thread if longer

**Repeat-avoidance:** Before finalizing each draft, check `approved_posts.md`. If the draft is substantially similar to any previously approved post (same hook structure + same core message), regenerate it.

---

## Step 4 — Brand Voice Scoring

Score each draft on a scale of 1–10 across five dimensions:

| Dimension | What to Check |
|-----------|--------------|
| Tone Alignment | Does it match the tone described in brand_voice.md? |
| Originality | Is it meaningfully different from source tweet and approved_posts.md? |
| Clarity | Is the core message immediately clear in the first line? |
| Consistency | Does it avoid vocabulary, phrases, or topics flagged as off-limits in brand_voice.md? |
| Repetition | Does it avoid repeating patterns already heavy in approved_posts.md? |

**Final Brand Voice Score** = average of the five dimensions, rounded to one decimal.

**Filter threshold:** Drop any draft with a final score below 6.0. Do not include it in the output file.

---

## Step 5 — Write Output File

Write `outputs/YYYY-MM-DD_drafts_for_review.md` using exactly this format:

```
# Drafts for Review — YYYY-MM-DD

## Draft 1
**Status:** pending
**Inspired By:** @handle — "[first 60 chars of source tweet]..."
**Pattern:** [primary pattern tag]
**Brand Voice Score:** N.N/10
  - Tone Alignment: N/10
  - Originality: N/10
  - Clarity: N/10
  - Consistency: N/10
  - Repetition: N/10

> [draft tweet text]

---

## Draft 2
...
```

Number drafts sequentially from 1. If a draft was filtered out (score < 6.0), do not include it — but do tell the user how many were filtered and why at the end.

---

## Step 6 — Summary

After writing the file, tell the user:

- How many drafts were generated before filtering
- How many drafts were filtered (score < 6.0) and the reason for each
- How many drafts are in the output file
- The output file path
- Score distribution: min, max, average brand voice score across included drafts
- Next step: "Run /human-review to approve, reject, or edit these drafts."
