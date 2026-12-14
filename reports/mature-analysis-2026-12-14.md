# Mature recommendation analysis — 2026-12-14

This report covers **877 of 1320 recommendations** (66.4%) with a 7-day reading. Unlabelled rows are excluded, not treated as failures.

## Score cohorts

| Score | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 90–100 | 704 | 18.9% | 57.8% |  |
| 80–89 | 169 | 16.6% | 48.6% |  |
| 70–79 | 2 | 0.0% | 15.2% | thin (n<20) |
| 60–69 | 2 | 0.0% | 44.4% | thin (n<20) |
| <60 | 0 | — | — |  |

## Source cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| ai-trending | 43 | 18.6% | 24.7% |  |
| hf-papers | 9 | 33.3% | 79.5% | thin (n<20) |
| hn | 33 | 12.1% | 47.9% |  |
| hn+hf-papers | 2 | 50.0% | 176.2% | thin (n<20) |
| rising | 22 | 36.4% | 135.7% |  |
| search | 475 | 23.6% | 93.6% |  |
| search+ai-trending | 29 | 20.7% | 105.4% |  |
| search+ai-trending+hf-papers | 1 | 0.0% | 77.0% | thin (n<20) |
| search+hf-papers | 4 | 25.0% | 83.8% | thin (n<20) |
| search+hn | 4 | 50.0% | 169.9% | thin (n<20) |
| search+rising | 12 | 41.7% | 123.1% | thin (n<20) |
| trending | 242 | 4.5% | 11.7% |  |
| trending+hn | 1 | 0.0% | 5.2% | thin (n<20) |

## Recommendation-time age cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–2d | 442 | 27.4% | 95.0% |  |
| 3–13d | 169 | 14.8% | 71.4% |  |
| 14–59d | 14 | 14.3% | 60.0% | thin (n<20) |
| 60d+ | 252 | 5.2% | 11.9% |  |

## Recommendation-time star cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–99 | 13 | 23.1% | 82.6% | thin (n<20) |
| 100–999 | 548 | 24.6% | 88.7% |  |
| 1k–9.9k | 153 | 11.8% | 49.9% |  |
| 10k+ | 163 | 3.1% | 6.5% |  |

## Interpretation guardrails

- Mature coverage is **66.4%**; the remaining 443 recommendations are unknown, not negative labels.
- A cohort below 20 mature repos is marked thin and is not a basis for changing weights or adding a source.
- Source cohorts are descriptive associations. Age and starting-star tables reduce obvious confounding but do not establish incremental or causal source value.
