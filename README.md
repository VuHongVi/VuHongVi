# Hi, I'm Vu Hong Vi

**Data Analyst for marketing and sales · Hanoi**

[Portfolio](https://vuhongvi.github.io/en/) · [CV (PDF)](https://vuhongvi.github.io/Vu_Hong_Vi_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/vu-vi-79563b1b4/) · [Email](mailto:vuhongvi2211@gmail.com)

At work I own the marketing and sales data of an education company: 12 live Superset dashboards, a Power BI model for leadership, and proposals that helped cut the cost per lead by 29%. The [portfolio](https://vuhongvi.github.io/en/#exp) has the details.

The projects below use public data. The three main ones go from raw public data to a Power BI report, with tests on the way. Each result says how sure it is and what it depends on.

## Featured projects

### 1. [Where should the next ad dollar go?](https://github.com/VuHongVi/marketing-budget-allocation)

For 90 online shops, moving 3.2% of the ad budget between channels could bring about $46,300 more net sales a week (95% interval $10,000 to $95,800). That is 0.4% of net sales. The figure depends on when a channel counts as switched off. All seven definitions I tried show a gain, from $25,900 to $58,300, but for four of them the interval includes zero.

<p><a href="https://github.com/VuHongVi/marketing-budget-allocation"><picture><source media="(prefers-color-scheme: dark)" srcset="images/budget_dark.svg"><img src="images/budget_light.svg" width="406" align="top" alt="About +$46,300 net sales a week by moving 3.2% of the ad budget. That is 0.4% of net sales. 95% interval: $10,000 to $95,800."></picture></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/VuHongVi/marketing-budget-allocation"><img src="https://raw.githubusercontent.com/VuHongVi/marketing-budget-allocation/main/docs/images/decision.png" width="406" align="top" alt="First page of the Power BI report on the ad budget"></a></p>

### 2. [Why did the holidays sell more, and who buys next?](https://github.com/VuHongVi/ga4-ecommerce-analytics)

In Google's public sample of its merchandise store, revenue per day rose 103% in the holiday peak. 53% of the rise came from conversion and 44% from traffic. Contacting the 20% of active users that a model picks reaches 89% of the buyers of the next two weeks. A simple rule reaches 77%.

<p><a href="https://github.com/VuHongVi/ga4-ecommerce-analytics"><picture><source media="(prefers-color-scheme: dark)" srcset="images/ga4_dark.svg"><img src="images/ga4_light.svg" width="406" align="top" alt="Revenue per day rose 103% in the holiday peak: 53% of the rise came from conversion and 44% from traffic. Contacting 20% of active users reaches 89% of the next buyers with a model and 77% with a simple rule."></picture></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/VuHongVi/ga4-ecommerce-analytics"><img src="https://raw.githubusercontent.com/VuHongVi/ga4-ecommerce-analytics/main/figures/powerbi_01_overview.png" width="406" align="top" alt="First page of the Power BI report on the online shop"></a></p>

### 3. [How much stock is enough?](https://github.com/VuHongVi/clv-driven-inventory)

A new ordering rule saves a gift wholesaler £123,000 a year if every bulk customer accepts a delivery date, and £55,000 if half of them do. Margin, holding cost and lead time are assumptions. The report page shows the first case. Ten customers place 65% of the bulk sales, so the first step is ten phone calls.

<p><a href="https://github.com/VuHongVi/clv-driven-inventory"><picture><source media="(prefers-color-scheme: dark)" srcset="images/stock_dark.svg"><img src="images/stock_light.svg" width="406" align="top" alt="£123,000 saved a year if every bulk customer accepts a delivery date, £55,000 if half do. 95% interval for the first: £104,000 to £142,000."></picture></a>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/VuHongVi/clv-driven-inventory"><img src="https://raw.githubusercontent.com/VuHongVi/clv-driven-inventory/main/docs/images/decision.png" width="406" align="top" alt="First page of the Power BI report on stock, for the case in which every bulk customer accepts"></a></p>

GitHub Actions rebuilds projects 1 and 3 from the raw public file on every change, with 363 dbt and 103 Python tests for project 1, and 333 dbt and 44 Python tests for project 3. Project 2 is rerun from a saved copy of its tables.

## More projects

- [**E-commerce analytics pipeline**](https://github.com/VuHongVi/ecommerce-analytics-pipeline): which ads and products still earn money after all costs? One SQL Server model joins orders, Meta Ads, product cost and shipping, and 26 checks run after every refresh. The data is real, so no figures are published.
- [**E-commerce performance dashboard**](https://github.com/VuHongVi/ecommerce-performance-dashboard): how well does a marketplace sell, deliver and keep its customers? Of 96,211 delivered orders, 6.8% came late and 3.2% were from returning customers.

## Games, my hobby

I love games, so I also practise on their data.

- [**Flood-It**](https://github.com/VuHongVi/flood-it-game-analytics): why do new players leave? Only 21.5% come back the next day, and one level stops 45.7% of the new players who reach it.
- [**Cookie Cats**](https://github.com/VuHongVi/cookie-cats-ab-test): should the first gate move from level 30 to level 40? No. An A/B test shows it would cost about 820 day-7 players per 100,000 installs (95% interval 312 to 1,328). The group sizes differ by more than chance (p = 0.009), so check how players were assigned first.
- [**Google Play market**](https://github.com/VuHongVi/google-play-market-analysis): where should a small studio build next? In 2018 data, racing, role playing and strategy combine high hit rates with open markets.

## Technical skills

| Area | Tools and skills |
| --- | --- |
| SQL and data modelling | dbt, star schemas, data tests, BigQuery, SQL Server, DuckDB |
| Python | pandas, NumPy, SciPy, statsmodels, scikit-learn, FastAPI |
| Marketing analytics | Marketing mix models, budget optimisation, attribution, A/B and geo tests, power and sample size, bootstrap |
| Customer and sales analytics | Customer lifetime value, RFM, cohorts, funnels, churn and purchase propensity, forecasting, market basket, stock rules |
| Business intelligence | Power BI, DAX, PBIP and TMDL, data visualisation |
| Engineering practice | Git, GitHub Actions, unit tests, n8n, REST APIs, documentation |

## Use of AI

I use AI to write code, tests and text, also in the three main projects. The questions, the metric definitions and the conclusions are my responsibility.

## How I approach data

1. Start with a clear business question and metric definition.
2. Check the data before trusting it (duplicates, sampling, sample-ratio mismatch).
3. Build a traceable, reproducible data flow, so every number can be regenerated.
4. Size the result in units a team plans with, and say what the data cannot tell us.
5. Communicate insights in language decision-makers can use.

## Connect with me

[Portfolio](https://vuhongvi.github.io/en/) | [LinkedIn](https://www.linkedin.com/in/vu-vi-79563b1b4/) | [Email](mailto:vuhongvi2211@gmail.com) | [Phone: (+84) 327 215 983](tel:+84327215983)
