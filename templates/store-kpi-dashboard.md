# E-commerce KPI Dashboard Specification

Always define source, owner, refresh cadence, timezone, date range, and calculation for each metric.

| Area | KPI | Definition / caution |
|---|---|---|
| Sales | Net sales | State treatment of tax, shipping, discounts, refunds |
| Demand | Orders | Exclude or separately show cancelled orders |
| Basket | AOV | Net sales divided by orders; state sales definition |
| Conversion | Store conversion rate | Orders divided by sessions; specify analytics source |
| Margin | Gross margin % | Gross profit divided by net sales |
| Profitability | Contribution profit | Subtract all defined variable costs |
| Acquisition | CAC | Acquisition spend divided by new customers |
| Ads | ROAS | Attributed revenue divided by ad spend; not profit |
| Retention | Repeat purchase rate | Cohort and observation window required |
| Service | Refund/return rate | Define order- or item-based denominator |
| Operations | On-time fulfillment | Define promised and actual dispatch/delivery |

Avoid combining platform-reported metrics with analytics metrics without reconciling attribution and definitions.