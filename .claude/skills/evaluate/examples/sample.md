# Mock A/B Evaluation — @Wendys June 2026

## Random split of 11 June 2026 tweets

| Group | Tweets (likes) | n |
|---|---|---|
| A — mock control | 87, 112, 134, 156, 189, 241 | 6 |
| B — mock test | 71, 98, 119, 162, 208 | 5 |

---

## Key calculations

```
Median A  =  145
Median B  =  119

WEN lift   =  (119 − 145) / 145  =  −17.93%

Competitor benchmark avg lift  =  +2.14%
SE of benchmark                =  27.38 pp

DiD  =  −17.93 − (+2.14)  =  −20.07 pp
t    =  −20.07 / 27.38     =  −0.73
95% CI  =  −20.07 ± 76.02  =  [−96.1, +55.9 pp]
p  ≈  0.51
```

---

## Results

| Metric | Value |
|---|---|
| Median A (control) | 145 |
| Median B (test) | 119 |
| WEN A/B lift | −17.93% |
| Benchmark avg | +2.14% |
| DiD | −20.07 pp |
| SE | 27.38 pp |
| t-stat | −0.73 |
| p-value | 0.51 |
| 95% CI | [−96.1, +55.9 pp] |

---

## Verdict

No significant difference. The CI crosses zero widely — the noise floor from a random 11-tweet split is ±76 pp, making it impossible to distinguish content signal from chance variation. A meaningful test would need at least 30–40 tweets in the period to narrow the noise floor to a detectable range.
