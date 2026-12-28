# Mature recommendation analysis — 2026-12-28

This report covers **1004 of 1447 recommendations** (69.4%) with a 7-day reading. Unlabelled rows are excluded, not treated as failures.

## Score cohorts

| Score | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 90–100 | 809 | 18.7% | 58.6% |  |
| 80–89 | 191 | 15.2% | 49.0% |  |
| 70–79 | 2 | 0.0% | 15.2% | thin (n<20) |
| 60–69 | 2 | 0.0% | 44.4% | thin (n<20) |
| <60 | 0 | — | — |  |

## Source cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| ai-trending | 46 | 17.4% | 23.2% |  |
| hf-papers | 9 | 33.3% | 79.5% | thin (n<20) |
| hn | 37 | 10.8% | 51.2% |  |
| hn+hf-papers | 2 | 50.0% | 176.2% | thin (n<20) |
| rising | 26 | 34.6% | 110.9% |  |
| search | 544 | 23.5% | 94.8% |  |
| search+ai-trending | 34 | 17.6% | 104.4% |  |
| search+ai-trending+hf-papers | 1 | 0.0% | 77.0% | thin (n<20) |
| search+hf-papers | 4 | 25.0% | 83.8% | thin (n<20) |
| search+hn | 5 | 60.0% | 241.9% | thin (n<20) |
| search+rising | 15 | 40.0% | 123.1% | thin (n<20) |
| trending | 280 | 3.9% | 11.9% |  |
| trending+hn | 1 | 0.0% | 5.2% | thin (n<20) |

## Recommendation-time age cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–2d | 506 | 27.1% | 97.6% |  |
| 3–13d | 191 | 14.7% | 73.7% |  |
| 14–59d | 17 | 11.8% | 58.6% | thin (n<20) |
| 60d+ | 290 | 4.5% | 11.9% |  |

## Recommendation-time star cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–99 | 15 | 20.0% | 79.5% | thin (n<20) |
| 100–999 | 621 | 24.5% | 90.0% |  |
| 1k–9.9k | 182 | 11.0% | 53.1% |  |
| 10k+ | 186 | 2.7% | 6.6% |  |

## Interpretation guardrails

- Mature coverage is **69.4%**; the remaining 443 recommendations are unknown, not negative labels.
- A cohort below 20 mature repos is marked thin and is not a basis for changing weights or adding a source.
- Source cohorts are descriptive associations. Age and starting-star tables reduce obvious confounding but do not establish incremental or causal source value.
