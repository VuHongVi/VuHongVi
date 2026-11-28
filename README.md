# Hi, I'm Vu Hong Vi

**Data Analyst | Game & App Analytics | E-commerce Analytics**

I turn product, player and sales data into decisions: define the metric, build a reproducible pipeline,
test whether the effect is real, and hand over a Power BI report a manager can act on. Every project below
regenerates its README numbers from code and reconciles the dashboard against them.

- Based in Hanoi, Vietnam
- Focus: retention, A/B testing, market sizing, revenue and advertising performance, data quality
- Open to Data Analyst internship and entry-level roles, especially in game and app companies

## Featured: [GA4 e-commerce analytics](https://github.com/VuHongVi/ga4-ecommerce-analytics)

Google Merchandise Store GA4 export on BigQuery (4.3 M events, 360k sessions, 5,357 orders), taken from raw events to
ranked decisions across **five analysis levels** and **five roles**, with the analyst bringing every role's output
into one 10-page Power BI report.

| Role | What I built |
| --- | --- |
| BA | Stakeholder questions per analysis level, KPI definitions, scope (no ROAS without cost data) |
| DE | BigQuery ELT (staging -> intermediate -> marts), dry-run cost guard, 15 data tests (revenue matches an independent re-derivation to the cent) |
| DA | Funnel, channels, holiday-season KPI tree, cohorts - with confidence intervals and significance tests |
| DS | 14-day purchase propensity model (time-based validation, model card), Holt-Winters forecast with backtest, Markov-chain attribution, RFM + k-means, market-basket rules |
| BE | FastAPI service that scores users with the trained model, with input validation and tests |

Key findings: the holiday peak lifted revenue per day by 103%, and 53% of that lift came from conversion rather than
traffic. Three tracking flaws were caught and handled: self-referral took 32% of revenue, 26% of sessions had no
source, and revenue stopped being recorded on 2021-01-26. Contacting the top 20% of propensity scores reaches 89% of
next-fortnight buyers (a hand-written rule reaches 77%).

## Game & app analytics

| Project | Question | What I found | Stack |
| --- | --- | --- | --- |
| [**Flood-It mobile game analytics**](https://github.com/VuHongVi/flood-it-game-analytics) | Why do new players leave, and what should the team test first? | Only 21.5% of new players return on day 1; a single difficulty wall (level 27) stops 45.7% of players who reach it; IAP is negligible (payer rate 0.18%), so retention is the lever | BigQuery (GA4 export), Python, churn model, Power BI (10 pages) |
| [**Cookie Cats A/B test**](https://github.com/VuHongVi/cookie-cats-ab-test) | Should the first gate sit at level 30 or 40? | Keep it at 30: gate 40 lowers day-7 retention by 0.82 pp (Holm p = 0.003), about 820 fewer day-7 players per 100k installs; flagged a sample-ratio mismatch before sign-off | Python (z-test, bootstrap, Bayesian, power), Power BI (4 pages) |
| [**Google Play market analysis**](https://github.com/VuHongVi/google-play-market-analysis) | Where should a small studio build its next title? | Racing, Role Playing and Strategy combine high hit rates with open markets; found that 45% of games are filed under FAMILY, not GAME | Python, review sentiment, Power BI (5 pages) |

## E-commerce analytics

### [E-commerce Analytics Pipeline](https://github.com/VuHongVi/ecommerce-analytics-pipeline)

`Pancake POS + Meta Ads -> Python / n8n -> SQL Server (RAW -> STAGING -> MART) -> Power BI`

API extraction with incremental loading, SQL modelling to analytics-ready marts, revenue / cost / margin /
advertising KPIs, automated data-quality gates, and secure handling of tokens and customer data.

Also: [E-commerce performance dashboard](https://github.com/VuHongVi/ecommerce-performance-dashboard) (Power BI, DAX,
dimensional model) and [dbt retail analytics](https://github.com/VuHongVi/dbt-retail-analytics) (dbt + Snowflake, learning project).

## Technical skills

| Area | Tools and skills |
| --- | --- |
| Data analysis | SQL, Python (pandas, SciPy, statsmodels, scikit-learn), Excel |
| Experimentation | A/B test design, power and sample size, bootstrap, Bayesian checks, SRM checks |
| Product analytics | Cohort retention, funnels, churn and purchase-propensity modelling, forecasting, multi-touch attribution (Markov chain), RFM and clustering, market basket, market sizing |
| Business intelligence | Power BI, DAX, PBIP / TMDL, data visualization |
| Data platforms | BigQuery, SQL Server, Snowflake, dbt, n8n, REST APIs |
| Engineering practice | Git, GitHub Actions CI, unit tests, reproducible pipelines, FastAPI model serving, documentation |

## How I approach data

1. Start with a clear business question and metric definition.
2. Check the data before trusting it (duplicates, sampling, sample-ratio mismatch).
3. Build a traceable, reproducible data flow, so every number can be regenerated.
4. Size the result in units a team plans with, and say what the data cannot tell us.
5. Communicate insights in language decision-makers can use.

## Connect with me

[Phone: (+84) 327 215 983](tel:+84327215983) | [Email](mailto:vuhongvi2211@gmail.com)
