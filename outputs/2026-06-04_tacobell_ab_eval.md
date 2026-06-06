# Mock A/B Evaluation — @tacobell May 2026

## Random split of 13 May tweets

| Group | Tweets (likes) | n |
|---|---|---|
| A — mock control | 93, 118, 145, 163, 193, 214, 265 | 7 |
| B — mock test | 64, 90, 132, 144, 144, 215 | 6 |

---

## Key calculations

```
Median A  =  163
Median B  =  138

TB lift   =  (138 − 163) / 163  =  −15.34%

Competitor benchmark avg lift  =  −6.51%
SE of benchmark                =  30.95 pp

DiD  =  −15.34 − (−6.51)  =  −8.83 pp
t    =  −8.83 / 30.95     =  −0.29
95% CI  =  −8.83 ± 85.94  =  [−94.8, +77.1 pp]
p  ≈  0.79
```

---

## Results

| Metric | Value |
|---|---|
| Median A (control) | 163 |
| Median B (test) | 138 |
| TB A/B lift | −15.34% |
| Benchmark avg | −6.51% |
| DiD | −8.83 pp |
| SE | 30.95 pp |
| t-stat | −0.29 |
| p-value | 0.79 |
| 95% CI | [−94.8, +77.1 pp] |

---

## Verdict

No significant difference. The CI crosses zero widely — the noise floor from a random 13-tweet split is ±86 pp, so any real content test needs to clear that threshold to mean anything.
