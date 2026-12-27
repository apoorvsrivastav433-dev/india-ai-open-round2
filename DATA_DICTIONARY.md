# Data dictionary

Warehouse: DuckDB. Source CSVs land in `data/`, are cleaned by `models/staging/*.sql`, joined into
`models/marts/*.sql`, tested by `models/schema.yml`, and exported to `data/parquet/*.parquet` for
the app. Rebuild with `python pipeline/run_models.py --export`.

## Staging (raw-ish, cleaned)

| Model | Grain | Rows | Key columns |
|---|---|---|---|
| `stg_orders` | one order attempt | 811,935 | `order_id`, `restaurant_id`, `customer_id`, `city`, `order_ts`, `order_date`, `week_no`, `platform`, `app_version`, `payment_method`, `items_value_inr`, `delivery_fee_inr`, `discount_inr`, `gmv`, `status`, `is_delivered` |
| `stg_clicks` | one Boost click | 804,876 | `click_id`, `restaurant_id`, `customer_id`, `click_ts`, `click_date`, `week_no`, `campaign_id`, `cost_inr`, `platform` |
| `stg_impressions` | campaign x day | 30,821 | `campaign_id`, `date`, `impressions`, `viewable_impressions`, `week_no` |
| `stg_campaigns` | one campaign | 411 | `campaign_id`, `restaurant_id`, `start_date`, `end_date`, `cpc_bid_inr`, `daily_budget_inr`, `objective` |
| `stg_restaurants` | one restaurant | 1,080 | `restaurant_id`, `name`, `city`, `cuisine`, `rating`, `avg_item_price`, `onboarded_at` |
| `stg_sessions` | city x day x platform x app version | 4,920 | `city`, `date`, `week_no`, `platform`, `app_version`, `sessions` |
| `stg_calendar` | city x day | 1,638 | `city`, `date`, `week_no`, `rain_mm`, `is_festival`, `festival_name` |

## Marts

| Model | Grain | Rows | What it is for |
|---|---|---|---|
| `dim_city` | city | 9 | rollout wave (`early` 1 Jun / `late` 27 Jul) and launch date |
| `dim_restaurant` | restaurant | 1,080 | attributes, city, wave, `ever_boosted`, `first_campaign_start` |
| `fct_orders` | order attempt | 811,935 | orders joined to restaurant and city dimensions |
| `fct_clicks` | click | 804,876 | clicks with `is_within_campaign` and objective |
| `fct_attributed_orders` | order | 44,555 | last-click 24h attribution, one click per order |
| `mart_city_week` | city x week | 1,638 | funnel: GMV, orders, sessions, conversion, payment-failure rate, rain, festivals |
| `mart_restaurant_week` | restaurant x week | 28,080 | DiD panel: GMV, orders, spend, clicks, `has_active_campaign` |
| `mart_campaign_day` | campaign x day | 30,821 | impressions, clicks, spend, CTR |
| `mart_app_version_week` | city x week x version x platform | 4,920 | the week-21 drill-down |

## Conventions

- **Timezone**: all timestamps are IST, stored naive.
- **Money**: INR, `DOUBLE`. `gmv` is always items + delivery − discount.
- **Week numbers**: 1 = 6–12 Apr 2026, 26 = 28 Sep–4 Oct 2026, Monday start.
- **Cities**: 9 canonical names; `Bangalore/Bombay/Calcutta/New Delhi` are aliases mapped in staging.
- **Campaign window**: a click counts only if `click_ts::date` is between the campaign's start and end.
- **Statuses**: `delivered`, `cancelled`, `payment_failed`.

## Tests (46, all passing)

`unique` on every primary key; `not_null` on every key and on `gmv`; `relationships` from
`fct_orders.restaurant_id` to `dim_restaurant` and `dim_restaurant.city` to `dim_city`;
`accepted_values` on status, city and wave; plus custom assertions:

- `gmv_reconciles_to_components` — GMV always equals items + delivery − discount.
- `no_city_aliases_left` — no raw alias survives staging.
- `attribution_within_24h` — no attributed order is older than the window.
- `attributed_orders_do_not_exceed_clicks`.
- `one_row_per_city_week`, `one_row_per_restaurant_week`.
- `ad_spend_only_when_campaign_active`.
- `ctr_between_0_and_1`.
- `clicks_outside_campaign_window_are_flagged`.
