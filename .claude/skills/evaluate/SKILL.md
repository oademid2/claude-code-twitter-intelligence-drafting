You are running the `/evaluate` skill for TweetIntelligence.

**Goal:** Run a Mock A/B noise-floor calibration on a brand's tweets for a given period. Randomly split the brand's tweets 50/50, then do the same for each competitor to build a benchmark. Compute DiD, t-stat, 95% CI, and p-value. Write a dated markdown output file matching the Mock A/B Evaluation format.

---

## Step 0 — Get Parameters

Ask the user for the following if not provided:

1. **Brand handle:** the @handle being evaluated
2. **Period:** start and end date as `YYYY-MM-DD:YYYY-MM-DD`
3. **Competitor handles:** comma-separated list of @handles for the benchmark pool (minimum 3 recommended)

Inline format: `/evaluate brand=@tacobell period=2026-05-01:2026-05-31 comps=@McDonalds,@BurgerKing,@Wendys`

---

## Step 1 — Load Tweet Data

For the brand and each competitor, collect all original tweets (no RTs or replies) posted during the period with their like counts.

**Named file lookup (do this first):**

For each handle, look for a file at:
```
outputs/{handle}_{start}_{end}_tweets.md
```
Strip the `@` from the handle, use `YYYY-MM-DD` for dates — e.g. `outputs/tacobell_2026-05-01_2026-05-31_tweets.md`.

If the file exists, read it. Expected format:

```markdown
# Tweets — @handle (YYYY-MM-DD to YYYY-MM-DD)

| Datetime | Tweet | Likes |
|---|---|---|
| 2026-05-15T14:32:00 | First 60 chars of tweet... | 2600 |
```

Parse K/M suffixes in like counts (e.g. "2.6K" → 2600, "1.2M" → 1200000). Note source as "file".

**Fallback — Puppeteer MCP scrape (only if no cached file exists):**

- Navigate to `https://x.com/{handle}`, scroll using step-scroll (800px increments, 700ms delay, deduplication by datetime+text key).
- Extract: datetime, tweet text (first 60 chars), like count.
- Skip retweets (socialContext indicator present).
- Filter to tweets whose datetime falls within the requested period.
- Parse K/M suffixes.
- Write results to `outputs/{handle}_{start}_{end}_tweets.md` using the format above.
- Note source as "scraped".

Flag any handle where n < 3 as unreliable; exclude it from the benchmark computation.

---

## Step 2 — Competitor Mock A/B Benchmark

For each reliable competitor (n ≥ 3), randomly split their tweets approximately 50/50 using alternating assignment by index order (index 0 → A, index 1 → B, index 2 → A, ...).

Compute:
```
median_A   = median of Group A likes
median_B   = median of Group B likes
comp_lift  = (median_B − median_A) / median_A × 100
```

Median: sort ascending; take middle value (odd n) or average of two middle values (even n).

Then compute benchmark pool stats across all reliable competitors:

```
benchmark_mean = mean of competitor lifts
benchmark_SD   = standard deviation of competitor lifts
benchmark_SE   = benchmark_SD / √(n_comps)
benchmark_df   = n_comps − 1
t_crit         = t-critical value at α=0.05, two-tailed, df=benchmark_df
```

---

## Step 3 — Brand Mock A/B

Randomly split brand tweets approximately 50/50 using the same alternating assignment by index order.

Compute:
```
median_A   = median of Group A likes
median_B   = median of Group B likes
brand_lift = (median_B − median_A) / median_A × 100
```

---

## Step 4 — DiD Calculation

```
DiD    = brand_lift − benchmark_mean
t_stat = DiD / benchmark_SE
CI_low = DiD − (t_crit × benchmark_SE)
CI_hi  = DiD + (t_crit × benchmark_SE)
```

Compute p-value from t-distribution with df = benchmark_df.

---

## Step 5 — Write Output Markdown

Derive before writing:
- `{brand_abbrev}` — uppercase short abbreviation of the handle (e.g. `@tacobell` → `TB`, `@McDonalds` → `MCD`, `@BurgerKing` → `BK`, `@Wendys` → `WEN`)
- `{month_label}` — period formatted as "Month YYYY" (e.g. `2026-05-01:2026-05-31` → `May 2026`)
- `{month}` — just the month name (e.g. `May`) for use in the section header

Write `outputs/YYYY-MM-DD_{brand_handle}_ab_eval.md` (strip the `@`, use today's date for the run date prefix). Use exactly this structure:

```markdown
# Mock A/B Evaluation — @{brand} {month_label}

## Random split of {n} {month_label} tweets

| Group | Tweets (likes) | n |
|---|---|---|
| A — mock control | {comma-separated likes, sorted ascending} | {n_A} |
| B — mock test | {comma-separated likes, sorted ascending} | {n_B} |

---

## Key calculations

\```
Median A  =  {median_A}
Median B  =  {median_B}

{brand_abbrev} lift   =  ({median_B} − {median_A}) / {median_A}  =  {brand_lift}%

Competitor benchmark avg lift  =  {benchmark_mean}%
SE of benchmark                =  {benchmark_SE} pp

DiD  =  {brand_lift} − ({benchmark_mean})  =  {DiD} pp
t    =  {DiD} / {benchmark_SE}              =  {t_stat}
95% CI  =  {DiD} ± {t_crit × benchmark_SE}  =  [{CI_low}, {CI_hi} pp]
p  ≈  {p_value}
\```

---

## Results

| Metric | Value |
|---|---|
| Median A (control) | {median_A} |
| Median B (test) | {median_B} |
| {brand_abbrev} A/B lift | {brand_lift}% |
| Benchmark avg | {benchmark_mean}% |
| DiD | {DiD} pp |
| SE | {benchmark_SE} pp |
| t-stat | {t_stat} |
| p-value | {p_value} |
| 95% CI | [{CI_low}, {CI_hi} pp] |

---

## Verdict

{2–3 sentences. State whether p < 0.05 and whether the CI crosses zero. State the noise floor (±half-width of the CI in pp). State what this means for interpreting the brand's engagement as signal or noise.}
```

---

## Step 6 — Append to eval_summary.csv

Append one row to `eval_summary.csv`. Create with header if it does not exist:

```
run_date,brand,period_start,period_end,n_brand,n_A,n_B,median_A,median_B,brand_lift_pct,benchmark_mean_pct,benchmark_se,did,did_t,did_p,did_ci_low,did_ci_hi,verdict
```

All dates YYYY-MM-DD. Numerics rounded to 2 decimal places. verdict field in double quotes.

---

## Step 7 — Confirmation

Tell the user:
- Output file written: `outputs/YYYY-MM-DD_{brand}_ab_eval.md`
- Brand lift: {brand_lift}%, Benchmark avg: {benchmark_mean}%
- DiD: {DiD} pp, p={p_value}, {significant / not significant}
- Noise floor: ±{half_width} pp (the ±half-width of the 95% CI)
- eval_summary.csv updated
- Data sources: brand={cached/scraped}, competitors={list with cached/scraped per handle}
