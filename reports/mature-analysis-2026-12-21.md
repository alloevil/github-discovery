# Mature recommendation analysis — 2026-12-21

This report covers **940 of 1384 recommendations** (67.9%) with a 7-day reading. Unlabelled rows are excluded, not treated as failures.

## Score cohorts

| Score | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 90–100 | 756 | 18.5% | 57.8% |  |
| 80–89 | 180 | 16.1% | 48.8% |  |
| 70–79 | 2 | 0.0% | 15.2% | thin (n<20) |
| 60–69 | 2 | 0.0% | 44.4% | thin (n<20) |
| <60 | 0 | — | — |  |

## Source cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| ai-trending | 44 | 18.2% | 26.2% |  |
| hf-papers | 9 | 33.3% | 79.5% | thin (n<20) |
| hn | 34 | 11.8% | 45.6% |  |
| hn+hf-papers | 2 | 50.0% | 176.2% | thin (n<20) |
| rising | 25 | 32.0% | 103.3% |  |
| search | 507 | 23.7% | 94.6% |  |
| search+ai-trending | 32 | 18.8% | 105.6% |  |
| search+ai-trending+hf-papers | 1 | 0.0% | 77.0% | thin (n<20) |
| search+hf-papers | 4 | 25.0% | 83.8% | thin (n<20) |
| search+hn | 4 | 50.0% | 169.9% | thin (n<20) |
| search+rising | 14 | 35.7% | 120.2% | thin (n<20) |
| trending | 263 | 4.2% | 11.9% |  |
| trending+hn | 1 | 0.0% | 5.2% | thin (n<20) |

## Recommendation-time age cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–2d | 473 | 27.1% | 96.2% |  |
| 3–13d | 179 | 14.5% | 71.4% |  |
| 14–59d | 15 | 13.3% | 58.4% | thin (n<20) |
| 60d+ | 273 | 4.8% | 11.9% |  |

## Recommendation-time star cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–99 | 13 | 23.1% | 82.6% | thin (n<20) |
| 100–999 | 584 | 24.3% | 89.2% |  |
| 1k–9.9k | 167 | 11.4% | 49.9% |  |
| 10k+ | 176 | 2.8% | 6.8% |  |

## Interpretation guardrails

- Mature coverage is **67.9%**; the remaining 444 recommendations are unknown, not negative labels.
- A cohort below 20 mature repos is marked thin and is not a basis for changing weights or adding a source.
- Source cohorts are descriptive associations. Age and starting-star tables reduce obvious confounding but do not establish incremental or causal source value.
