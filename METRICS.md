# Metric definitions, and how we resolved the spec

The ads team's spec (v0.3) leaves four things open: which revenue, which attribution window, which
impressions, and which orders count. Those four choices are what make the 3x ROAS appear or vanish,
so each one is written down here with the reason and the sensitivity.

## The metrics we ship

| Metric | Definition in this warehouse | Notes |
|---|---|---|
| **GMV** | `sum(items_value_inr + delivery_fee_inr - discount_inr)` over `status = 'delivered'` | The spec says "the value of orders". We count delivered only: a cancelled or failed-payment order produces no revenue, and including it would overstate GMV by 5.54%. The alternative (all attempts) is in `fct_orders.gmv` with `is_delivered = false`. |
| **Ad spend** | `sum(cost_inr)` over clicks whose timestamp falls inside the campaign's `start_date..end_date` | 368 clicks are dated before their campaign started; they are in the data but excluded from spend and attribution. |
| **CTR** | `clicks / impressions` using total impressions | The spec does not say viewable. Total is the conservative choice (lower CTR). Viewable-only CTR is 3.52% against 2.29% on total, because viewable impressions are a subset. |
| **Conversion rate** | attributed orders / valid clicks | The spec says "orders divided by clicks" but does not say which orders. We use attributed orders, otherwise the ratio mixes paid clicks with organic orders. |
| **ROAS** | attributed GMV / ad spend, **24h last-click**, same customer, same restaurant | See below. |
| **Incremental ROAS** | DiD incremental GMV / ad spend | See `reports/incrementality.json` and the report. |
| **Attributed order** | last click by the same customer at the same restaurant within 24h before the order, click inside the campaign flight | One order is credited to at most one click. |
| **Active campaign** | `start_date <= date <= end_date` | At week grain a campaign counts as active in a week if its flight overlaps that week at all. |
| **Week** | week 1 = Mon 6 Apr 2026 to Sun 12 Apr; week 26 = 28 Sep to 4 Oct | Monday-start, IST. |

## The four ambiguities, resolved

**1. Which revenue?** Delivered order value, with delivery fee in and discount out. Reasons: (a) the
brief's complaint is about orders restaurants would have got anyway, which only makes sense for
orders that completed; (b) cancelled and failed orders are 5.5% of attempts and are not uniform across
cities, so including them would move city comparisons.

**2. Which attribution window?** 24 hours. This is not an arbitrary pick: 24h last-click is the only
window that reproduces the sales team's 3x. The full sensitivity curve:

| Window | Attributed GMV | ROAS |
|---|---|---|
| 1h | ₹1.00M | 0.13x |
| 6h | ₹6.00M | 0.77x |
| 12h | ₹12.02M | 1.55x |
| **24h** | **₹24.09M** | **3.10x** |
| 48h | ₹26.32M | 3.39x |
| 7d | ₹29.11M | 3.75x |
| 30d | ₹31.67M | 4.08x |

So "3x" is a statement about a window, not about incrementality. We report 3.10x as the sales number
and 0.5-0.8x as the causal number.

**3. Which impressions?** Total, not viewable. Viewable is a subset the platform self-reports and is
missing on some campaign-days.

**4. Which orders count?** Delivered only, and only orders from the same restaurant as the click.
Cross-restaurant attribution would credit a click for a purchase the customer was going to make
somewhere else.

## Data quality findings

The dataset README warns "check it before you trust it". What we found, and what we did:

| Issue | Rows | Treatment |
|---|---|---|
| City aliases: Bangalore, Bombay, Calcutta, New Delhi | 369 rows, 13 raw values for 9 cities | Mapped to canonical cities in staging. Small in volume (0.1%) but they break the grain: left unmapped, every city-level query has 13 groups, the four phantom cities rank bottom on GMV, and any `join` on city silently drops those orders. |
| Exact duplicate order rows | 1,197 | Dropped, keeping the first row per `order_id`. |
| `order_id` reused with a different payload | 3 | Kept the earliest row; flagged in `stg_orders` by dedupe order. |
| Null `customer_id` | 400 | Kept for order counts, excluded from attribution and distinct-customer counts. |
| Clicks before their campaign start | 368 | Excluded from spend, CTR and attribution. |
| Sessions feed grain | city x day x platform | Joined to orders at city-week; it is the denominator of conversion in the root-cause analysis. |

All of these are enforced by tests in `models/schema.yml` (46 tests, all passing).
