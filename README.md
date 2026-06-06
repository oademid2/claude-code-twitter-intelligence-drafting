# claude-code-twitter-intelligence-drafting

A Claude Code-powered pipeline for monitoring competitor tweets on X/Twitter, generating brand-aligned content drafts, reviewing them with a human-in-the-loop workflow, and evaluating engagement with a causal inference noise-floor calibration.

## How It Works

The pipeline runs in four stages:

```
/trend → /generate-drafts → /human-review → /evaluate
```

1. **/trend** — Scrapes high-performing tweets from accounts on your watch list, scores them by engagement, and identifies content patterns.
2. **/generate-drafts** — Reads trending patterns and your brand voice to generate scored, filtered tweet drafts.
3. **/human-review** — Walks you through each draft one at a time for approve / reject / edit / regenerate actions.
4. **/evaluate** — Runs a Mock A/B noise-floor calibration on a brand's tweets using a competitor benchmark to measure whether engagement is signal or random noise.

---

## Prerequisites

- [Claude Code](https://claude.ai/code) CLI installed
- Node.js (for Puppeteer MCP server)

The Puppeteer MCP server is pre-configured in `.claude/settings.json` — no additional setup required.

---

## Project Structure

```
claude-code-twitter-intelligence-drafting/
├── .claude/
│   ├── settings.json          # MCP server config (Puppeteer)
│   └── skills/
│       ├── trend/             # /trend skill
│       ├── generate-drafts/   # /generate-drafts skill
│       ├── human-review/      # /human-review skill
│       └── evaluate/          # /evaluate skill
├── brand_voice.md             # Brand tone, style rules, vocabulary
├── watch_list.md              # @handles to monitor with /trend
├── approved_posts.md          # Persistent log of approved tweets
└── outputs/                   # All generated output files
    ├── YYYY-MM-DD_trending_tweets.md
    ├── YYYY-MM-DD_drafts_for_review.md
    ├── YYYY-MM-DD_approved_tweets.md
    ├── YYYY-MM-DD_{brand}_ab_eval.md
    └── eval_summary.csv
```

---

## Skills

### `/trend`

Scrapes original tweets from all accounts in `watch_list.md`, scores each tweet by engagement, keeps the top 20, and analyzes patterns.

**When to run:** Daily, before generating drafts.

**Output:** `outputs/YYYY-MM-DD_trending_tweets.md`

**Cache behavior:** If today's file already exists, the skill skips the scrape and tells you to proceed to `/generate-drafts`.

---

### `/generate-drafts`

Reads today's trending tweets and `brand_voice.md` to generate 2–3 draft variants per validated content pattern. Scores each draft across five dimensions and filters out any draft scoring below 6.0.

**Scoring dimensions:**

| Dimension | What It Checks |
|-----------|---------------|
| Tone Alignment | Matches tone in `brand_voice.md` |
| Originality | Different from source tweet and prior approved posts |
| Clarity | Core message is clear from the first line |
| Consistency | Avoids off-limits words and topics |
| Repetition | Doesn't repeat patterns already heavy in `approved_posts.md` |

**When to run:** After `/trend`.

**Requires:** `brand_voice.md` (must exist) and a trending tweets file in `outputs/`.

**Output:** `outputs/YYYY-MM-DD_drafts_for_review.md`

---

### `/human-review`

Presents each pending draft one at a time. Accepts five actions per draft:

| Action | What It Does |
|--------|-------------|
| `approve` | Marks draft approved, records timestamp |
| `reject` | Marks rejected, optionally records reason |
| `edit` | Replaces draft text with your version, marks approved |
| `regenerate` | Generates a new variant for the same pattern, re-scores it |
| `defer` | Skips for now, moves to next draft |

**When to run:** After `/generate-drafts`.

**Output:** `outputs/YYYY-MM-DD_approved_tweets.md` — also appends each approved tweet to `approved_posts.md` for repeat-avoidance in future draft runs.

---

### `/evaluate`

Runs a Mock A/B noise-floor calibration on a brand's tweets from a single period. Randomly splits the brand's tweets 50/50, then does the same for each competitor to establish a benchmark. Computes DiD (Difference-in-Differences), t-statistic, 95% confidence interval, and p-value to determine whether the brand's engagement distribution differs from random chance.

**When to run:** Any time you want to measure whether a content strategy is producing signal above noise.

**Inline format:**

```
/evaluate brand=@handle period=YYYY-MM-DD:YYYY-MM-DD comps=@handle1,@handle2,@handle3
```

**Parameters:**

| Parameter | Required | Format | Description |
|-----------|----------|--------|-------------|
| `brand` | Yes | `@handle` | The account being evaluated. Example: `brand=@tacobell` |
| `period` | Yes | `YYYY-MM-DD:YYYY-MM-DD` | The date range of tweets to analyze. Example: `period=2026-05-01:2026-05-31` |
| `comps` | Yes | `@h1,@h2,@h3` | Comma-separated competitor handles for the benchmark pool. Minimum 3 recommended. Example: `comps=@McDonalds,@BurgerKing,@Wendys` |

**How the analysis works:**

1. Loads the brand's tweets for the period (from a cached file in `outputs/` or a live Puppeteer scrape).
2. Loads tweets for each competitor over the same period (same caching logic).
3. For each competitor, does a random 50/50 split and computes a mock A/B lift — this measures what random noise looks like at that sample size.
4. Averages competitor lifts to form a benchmark mean; computes SE from the distribution.
5. Does the same random split on the brand's tweets and computes brand lift.
6. Computes DiD = brand lift − benchmark mean, with t-stat, 95% CI, and p-value.

**Output:** `outputs/YYYY-MM-DD_{brand}_ab_eval.md` + row appended to `eval_summary.csv`

**Interpreting results:**
- **p < 0.05 and CI does not cross zero** → statistically significant engagement signal above noise
- **CI crosses zero** → cannot distinguish brand result from random variation; more tweets needed
- **Noise floor** (±CI half-width in pp) tells you the minimum effect size detectable with this sample

---

## Configuration Files

### `brand_voice.md`

Defines the tone, style rules, vocabulary, and off-limits topics used by `/generate-drafts`. Must exist before running that skill.

Key sections:
- **Tone** — overall personality and register
- **Style Rules** — writing conventions and structural preferences
- **Vocabulary** — preferred and off-limits words/phrases
- **Content Topics** — in-scope and out-of-scope subjects
- **Format Preferences** — length, CTA style, emoji and hashtag usage
- **Examples / Anti-Examples** — concrete reference posts

### `watch_list.md`

One @handle per line. All accounts listed here are scraped by `/trend`. Add or remove handles to change your competitive monitoring pool.

### `approved_posts.md`

Persistent append-only log of all approved tweets. Read by `/generate-drafts` to avoid repeating patterns already in the log. Maintained automatically by `/human-review` — do not edit manually.

---

## Data Caching

Tweet data scraped by `/trend` and `/evaluate` is cached in `outputs/` using this convention:

```
outputs/{handle}_{start}_{end}_tweets.md
```

Example: `outputs/tacobell_2026-05-01_2026-05-31_tweets.md`

If a cached file exists for the requested handle and date range, the skill reads it directly instead of scraping. Delete the file to force a fresh scrape.
