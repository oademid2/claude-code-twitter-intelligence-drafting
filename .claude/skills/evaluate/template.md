# Mock A/B Evaluation — @{{brand}} {{Month YYYY}}

## Random split of {{n}} {{Month YYYY}} tweets

| Group | Tweets (likes) | n |
|---|---|---|
| A — mock control | {{comma-separated likes, sorted ascending}} | {{n_A}} |
| B — mock test | {{comma-separated likes, sorted ascending}} | {{n_B}} |

---

## Key calculations

```
Median A  =  {{value}}
Median B  =  {{value}}

{{ABBREV}} lift   =  ({{median_B}} − {{median_A}}) / {{median_A}}  =  {{lift}}%

Competitor benchmark avg lift  =  {{benchmark_mean}}%
SE of benchmark                =  {{benchmark_SE}} pp

DiD  =  {{lift}} − ({{benchmark_mean}})  =  {{DiD}} pp
t    =  {{DiD}} / {{benchmark_SE}}       =  {{t_stat}}
95% CI  =  {{DiD}} ± {{t_crit × SE}}  =  [{{CI_low}}, {{CI_hi}} pp]
p  ≈  {{p_value}}
```

---

## Results

| Metric | Value |
|---|---|
| Median A (control) | {{value}} |
| Median B (test) | {{value}} |
| {{ABBREV}} A/B lift | {{value}}% |
| Benchmark avg | {{value}}% |
| DiD | {{value}} pp |
| SE | {{value}} pp |
| t-stat | {{value}} |
| p-value | {{value}} |
| 95% CI | [{{low}}, {{hi}} pp] |

---

## Verdict

{{2–3 sentences: state p-value significance, whether CI crosses zero, noise floor in ±pp, and causal interpretation.}}
