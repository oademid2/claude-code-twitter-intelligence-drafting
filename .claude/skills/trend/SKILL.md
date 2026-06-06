You are running the `/trend` skill for TweetIntelligence.

**Goal:** Scrape high-performing tweets from accounts on the watch list, analyze engagement patterns, and write a dated output file.

---

## Step 1 — Cache Check

Get today's date in YYYY-MM-DD format.

Check whether `outputs/YYYY-MM-DD_trending_tweets.md` already exists for today.

- If it exists: tell the user "Today's trending tweets file already exists at outputs/YYYY-MM-DD_trending_tweets.md. Skipping scrape. Run /generate-drafts to continue." Then stop.
- If it does not exist: continue to Step 2.

---

## Step 2 — Read Watch List

Read `watch_list.md`. Extract all Twitter/X account handles listed (lines starting with `@` or account handles in any list format).

If the file is empty or missing, tell the user: "watch_list.md is empty or missing. Add at least one @handle and re-run /trend." Then stop.

---

## Step 3 — Scrape Each Account

For each account handle in the watch list, use the Puppeteer MCP to:

1. Navigate to `https://x.com/{handle}` (without the `@`)
2. Wait for the tweet feed to load
3. Collect the first 10–15 visible tweets
4. For each tweet, extract:
   - Tweet text (full text, not truncated)
   - Like count
   - Retweet count
   - Reply count
   - View count (if visible)
   - Post date/time
   - Tweet URL (format: `https://x.com/{handle}/status/{tweet_id}` — extract tweet_id from the link element within the tweet card)
   - Multimedia: detect whether the tweet contains an image, video, or GIF (`true` / `false`, and type if present — `image`, `video`, or `gif`)

If a tweet is a retweet or reply (starts with "RT @" or "Replying to"), skip it — collect original posts only.

If Puppeteer MCP is unavailable or an account fails to load, note the error inline and continue with remaining accounts.

---

## Step 4 — Score and Rank

For each collected tweet, compute an engagement score:

```
engagement_score = likes + (retweets × 3) + (replies × 2)
```

Rank all tweets across all accounts by engagement score, descending. Keep the top 20.

---

## Step 5 — Pattern Analysis

For the top 20 tweets, identify patterns. For each tweet, assign:

**Pattern Tags** (pick all that apply):
- Hook types: `question-hook`, `stat-hook`, `bold-claim-hook`, `story-hook`, `list-hook`
- Format: `thread`, `single-tweet`, `image-tweet`, `numbered-list`
- CTA style: `cta-follow`, `cta-share`, `cta-reply`, `cta-link`, `no-cta`
- Emotional tone: `inspirational`, `contrarian`, `tactical`, `humorous`, `data-driven`

**Why It Works:** Write one concise paragraph per tweet explaining what made it perform well — consider the hook, the structure, the emotional appeal, the timing, or any other factors.

---

## Step 6 — Write Output File

Write the file `outputs/YYYY-MM-DD_trending_tweets.md` using exactly this format:

```
# Trending Tweets — YYYY-MM-DD

## Account: @handle

### Tweet
> [full tweet text]

- Likes: N
- Retweets: N
- Replies: N
- Views: N (or "N/A" if not available)
- Engagement Score: N
- Multimedia: image | video | gif | none
- URL: https://x.com/{handle}/status/{tweet_id}
- Pattern Tags: [tag1, tag2, tag3]
- Why It Works: [one-paragraph analysis]

---
```

Repeat the `### Tweet` block for every top tweet. Group by account with `## Account: @handle` headers.

---

## Step 7 — Summary

After writing the file, tell the user:

- How many accounts were scraped
- How many tweets were collected and ranked
- The top 3 tweets by engagement score (handle, first 60 chars of text, score)
- The most common pattern tags across the top 20
- The output file path
- Next step: "Run /generate-drafts to create brand-aligned drafts from these trends."
