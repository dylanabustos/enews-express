# E-news Express – A/B Test Analysis

**Type:** A/B Testing & Hypothesis Testing  
**Tools:** Python, SciPy, Pandas, NumPy

## Problem
E-news Express was losing subscribers due to a poorly performing landing page and needed statistical evidence — not gut feel — to justify a full rollout of a redesigned page.

## Approach
Analyzed a randomized A/B test with 100 users split evenly into control (old page) and treatment (new page) groups. Ran a two-proportion z-test on conversion rate and a two-sample t-test on time spent on page. Significance level set at α = 0.05.

## Results
| Metric | Control (Old Page) | Treatment (New Page) |
|--------|-------------------|---------------------|
| Conversion Rate | 42% | 66% |
| Avg Time on Page | 4.53 min | 6.22 min |

- **+57% relative lift** in conversion rate
- Both tests returned p-values below 0.05 — results are statistically significant

## Key Findings
- The new page drove a 24 percentage point improvement in conversions
- Users on the new page spent 37% more time reading — indicating higher engagement, not just better CTAs
- English speakers converted at 65.6% vs. 44.1% for French speakers — localization opportunity
- Converted users averaged 6.62 min on page vs. 3.92 min for non-converted users

## Recommendations
- Roll out the new landing page to all users immediately — statistically validated
- Invest in French and Spanish localized versions to capture lower-performing language segments
- Continue iterating with further A/B tests — the 57% lift suggests more gains are possible

## Files
| File | Description |
|------|-------------|
| `E_news_Express.ipynb` | Full analysis notebook |
| `abtest.csv` | Raw dataset |
