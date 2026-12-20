# Ecommerce Paid Social Unit Economics: ROAS, CPA & CPM

A concise reference for modeling profitability before scaling Meta, TikTok, or Google ad spend.

## 1. Break-Even ROAS

Never benchmark campaign ROAS in a vacuum. Always derive your store's break-even floor from contribution margin per order:

```text
Unit Costs = Product COGS + Shipping & Fulfillment + Payment Processing Fees
Gross Profit per Order = Selling Price (AOV) - Unit Costs
Gross Margin = Gross Profit per Order / Selling Price
Break-Even ROAS = 1 / Gross Margin
Break-Even CPA = Gross Profit per Order
```

### Margin Reference Table

| Gross Margin | Break-Even ROAS | Target ROAS (15% Net Profit) |
| :--- | :--- | :--- |
| 30% | 3.33x | 6.67x |
| 40% | 2.50x | 4.00x |
| 50% | 2.00x | 2.86x |
| 60% | 1.67x | 2.22x |
| 70% | 1.43x | 1.82x |

Run custom store numbers in the [Poiera ROAS & Break-Even ROAS Calculator](https://poiera.com/tools/roas-calculator).

## 2. Direct CPA & Funnel CPA

```text
Direct CPA = Total Ad Spend / Total Conversions
Funnel Forecast CPA = CPC / Landing Page Conversion Rate
```

Example: At a `$1.20` CPC and a `3.0%` (`0.03`) landing-page conversion rate, expected CPA is `$1.20 / 0.03 = $40.00`.

Model both modes in the [Poiera CPA Calculator](https://poiera.com/tools/cpa-calculator).

## 3. CPM, Reach & Implied CPC

```text
CPM = (Ad Spend / Impressions) x 1,000
Ad Spend = (Impressions / 1,000) x CPM
Impressions = (Ad Spend / CPM) x 1,000
Estimated Clicks = Impressions x (CTR% / 100)
Estimated CPC = Ad Spend / Estimated Clicks
```

Model spend, impressions, and CPC interactively in the [Poiera CPM Calculator](https://poiera.com/tools/cpm-calculator).
