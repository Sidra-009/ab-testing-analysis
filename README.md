# User Engagement A/B Testing Analysis

A 14-day A/B test comparing **email reminders** vs **in-app nudges** on 12,000 users to measure impact on active sessions.

## Results

| Metric | Value |
|--------|-------|
| Users | 12,000 (6,000 per group) |
| Duration | 14 days |
| Lift | **+9.2%** active sessions |
| p-value | **0.027** (statistically significant) |
| 95% CI | [2.1%, 16.3%] |
| Recommendation | ✅ Full rollout of in-app nudges |
| Projected impact | ~4,000 additional monthly active users |

## Project Structure

```
ab_testing_project/
├── ab_test_analysis.py   # Main analysis script
├── requirements.txt      # Python dependencies
├── data/
│   ├── user_sessions.csv # Generated user data
│   └── daily_trend.csv   # Daily session trend
└── results/
    ├── ab_test_results.png  # All 4 charts
    ├── stats_summary.csv    # Statistics output
    └── final_report.txt     # Text report
```


## Charts Generated

- **Daily trend** — sessions over 14 days for both groups
- **Bar chart** — average sessions per user comparison
- **Distribution** — session histogram for both groups
- **Confidence interval** — 95% CI of the observed lift

## Skills Used

`Python` `NumPy` `Pandas` `SciPy` `Matplotlib` `Statistical Testing` `Hypothesis Testing`
