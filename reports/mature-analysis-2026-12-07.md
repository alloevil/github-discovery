# Mature recommendation analysis — 2026-12-07

This report covers **824 of 1255 recommendations** (65.7%) with a 7-day reading. Unlabelled rows are excluded, not treated as failures.

## Score cohorts

| Score | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 90–100 | 666 | 19.1% | 56.9% |  |
| 80–89 | 154 | 16.9% | 48.2% |  |
| 70–79 | 2 | 0.0% | 14.6% | thin (n<20) |
| 60–69 | 2 | 0.0% | 44.4% | thin (n<20) |
| <60 | 0 | — | — |  |

## Source cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| ai-trending | 40 | 20.0% | 26.2% |  |
| hf-papers | 9 | 33.3% | 79.5% | thin (n<20) |
| hn | 31 | 12.9% | 43.4% |  |
| hn+hf-papers | 2 | 50.0% | 176.2% | thin (n<20) |
| rising | 22 | 36.4% | 135.7% |  |
| search | 438 | 24.0% | 94.3% |  |
| search+ai-trending | 26 | 23.1% | 119.1% |  |
| search+ai-trending+hf-papers | 1 | 0.0% | 77.0% | thin (n<20) |
| search+hf-papers | 3 | 0.0% | 77.7% | thin (n<20) |
| search+hn | 4 | 50.0% | 169.9% | thin (n<20) |
| search+rising | 11 | 45.5% | 129.0% | thin (n<20) |
| trending | 236 | 4.7% | 11.2% |  |
| trending+hn | 1 | 0.0% | 5.2% | thin (n<20) |

## Recommendation-time age cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–2d | 412 | 27.4% | 96.2% |  |
| 3–13d | 153 | 16.3% | 70.6% |  |
| 14–59d | 13 | 15.4% | 61.7% | thin (n<20) |
| 60d+ | 246 | 5.3% | 11.3% |  |

## Recommendation-time star cohorts

| Cohort | Mature repos | Breakout rate | Median growth | Note |
|---|---:|---:|---:|---|
| 0–99 | 12 | 25.0% | 92.8% | thin (n<20) |
| 100–999 | 510 | 24.9% | 89.0% |  |
| 1k–9.9k | 144 | 12.5% | 51.4% |  |
| 10k+ | 158 | 3.2% | 6.4% |  |

## Interpretation guardrails

- Mature coverage is **65.7%**; the remaining 431 recommendations are unknown, not negative labels.
- A cohort below 20 mature repos is marked thin and is not a basis for changing weights or adding a source.
- Source cohorts are descriptive associations. Age and starting-star tables reduce obvious confounding but do not establish incremental or causal source value.
