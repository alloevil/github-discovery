# Mature recommendation analysis — 2026-11-30

This report covers **777 of 1189 recommendations** (65.3%) with a 7-day reading. Unlabelled rows are excluded, not treated as failures.

## Score cohorts

| Score | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 90–100 | 631 | 19.3% | 55.0% |  |
| 80–89 | 142 | 18.3% | 52.0% |  |
| 70–79 | 2 | 0.0% | 13.8% | thin (n<20) |
| 60–69 | 2 | 0.0% | 44.4% | thin (n<20) |
| <60 | 0 | — | — |  |

## Source cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| ai-trending | 30 | 23.3% | 43.2% |  |
| hf-papers | 9 | 33.3% | 79.5% | thin (n<20) |
| hn | 30 | 13.3% | 45.6% |  |
| hn+hf-papers | 2 | 50.0% | 176.2% | thin (n<20) |
| rising | 20 | 40.0% | 158.6% |  |
| search | 407 | 25.3% | 96.2% |  |
| search+ai-trending | 24 | 25.0% | 133.6% |  |
| search+ai-trending+hf-papers | 1 | 0.0% | 77.0% | thin (n<20) |
| search+hf-papers | 3 | 0.0% | 77.7% | thin (n<20) |
| search+hn | 3 | 33.3% | 97.9% | thin (n<20) |
| search+rising | 11 | 45.5% | 129.0% | thin (n<20) |
| trending | 236 | 4.2% | 11.0% |  |
| trending+hn | 1 | 0.0% | 5.2% | thin (n<20) |

## Recommendation-time age cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–2d | 376 | 29.0% | 98.7% |  |
| 3–13d | 143 | 17.5% | 75.3% |  |
| 14–59d | 12 | 16.7% | 68.9% | thin (n<20) |
| 60d+ | 246 | 4.9% | 11.2% |  |

## Recommendation-time star cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–99 | 12 | 25.0% | 92.8% | thin (n<20) |
| 100–999 | 471 | 26.1% | 93.5% |  |
| 1k–9.9k | 136 | 13.2% | 51.4% |  |
| 10k+ | 158 | 2.5% | 6.4% |  |

## Interpretation guardrails

- Mature coverage is **65.3%**; the remaining 412 recommendations are unknown, not negative labels.
- A cohort below 20 mature repos is marked thin and is not a basis for changing weights or adding a source.
- Source cohorts are descriptive associations. Age and starting-star tables reduce obvious confounding but do not establish incremental or causal source value.
