# Tomato Ads: is restaurant advertising actually incremental?

India AI Open, Round 2, Data Analyst (Gen AI), Scale.

Tomato sells "Boost" ads to restaurants, paid per click. Restaurants say the ads just buy orders they
would have got anyway. Sales says 3x return on ad spend. This repo takes 1.6M rows of production data
across 9 cities and 6 months, and answers: **what is true, and what should change**.

**Live app:** the deployed link serves the ads-team dashboard, the restaurant-facing view, the
executive readout and the `POST /api/ask` analyst. `GET /api/health` is the liveness probe.

## The answers

**1. The 3x ROAS is an attribution artefact. Incremental ROAS is about 0.5-0.8x.**

| | Value |
|---|---|
| Reported ROAS (24h last-click) | **3.10x** on ₹24.09M attributed GMV and ₹7.77M spend |
| Incremental ROAS (difference-in-differences) | **0.47x-0.77x** across three designs, 0.52x trend-adjusted |
| Lift per advertising restaurant | **₹1,033-1,222 per restaurant-week**, on a ₹16,546 baseline (+6-7%) |
| Bootstrap 95% CI on the preferred design | ₹882 to ₹1,352 per restaurant-week |
| City-level total GMV per session | flat to -1.2% (permutation p = 0.02) |

Boost moves orders between restaurants more than it creates them. Adopters gain about 6%, non-adopters
in the same cities lose about 1.5%, and the city total does not move. Only about 5% of attributed GMV
is genuinely incremental.

**2. The week-21 Kolkata dip is an app bug, not the weather.**

Kolkata GMV fell 20.7% in the week of 24 Aug (₹1,886,167 to ₹1,495,020). Traffic fell 1.4%, AOV 2.0%,
and conversion 18.0%, which is 85% of the move. Payment failures went 1.50% to 18.59%, and UPI alone
went 1.29% to 26.18%. Build **7.4.0**, shipped to Kolkata only on 24 Aug, failed 618 of 1,374 attempts
(606 of them UPI) and converted at 9.3% against ~17% on every other build. The 7.4.1 hotfix lands in
the same week and conversion returns to 17.2%. Sized at ₹323k, or **83% of the dip**. Rain was the
heaviest in the country that week, but conversion on the unaffected builds held, so it is correlation.

**3. The money should move, and the price should come down.** Only 11 of 72 city x cuisine segments
clear break-even at the incremental ROAS. Reallocating a capped 30% of the losing segments' spend adds
₹220,000 of incremental GMV (+4.1%). Blended incremental GMV per click is ₹6.75 against a ₹9.66 CPC, so
the price needs to fall about 30% before Boost pays for itself. Live under the Budget optimiser tab.

**4. The 15 business questions**, each with its SQL: [`reports/ANSWERS.md`](reports/ANSWERS.md).

## What is in here

```
models/staging/*.sql      7 staging models: cleaning, dedupe, city aliases, GMV, weeks
models/marts/*.sql        9 marts: dims, facts, attribution, city-week, restaurant-week, campaign-day
models/schema.yml         46 tests: unique, not null, relationships, accepted values, custom asserts
pipeline/run_models.py    builds the DuckDB warehouse, runs the tests, exports parquet
analysis/01_questions.py  the 15 business questions -> reports/answers.csv + ANSWERS.md
analysis/02_incrementality.py  DiD x3, event study, bootstrap CI, permutation ITT, window sensitivity
analysis/03_week21_rootcause.py  decomposition, drill-down, sizing, ruled-out alternatives
analysis/04_ai_eval.py    20-question accuracy test for the AI analyst
analysis/05_budget_optimiser.py  where to move spend: segments, break-even CPC, capped reallocation
app/main.py               FastAPI: dashboards, /api/*, POST /api/ask
app/nl2sql.py             the text-to-SQL engine
app/semantic_layer.yml    metrics, dimensions, value synonyms, safety guards
app/static/*.html         ads-team dashboard and restaurant-facing view
reports/                  answers, incrementality, root cause, AI eval, exec readout
```

## Run it

```bash
pip install -r requirements.txt
# put the seven CSVs from the brief into data/
python pipeline/run_models.py --export     # ~15s, builds warehouse.duckdb, runs 46 tests, writes parquet
python pipeline/export_deploy.py           # slim projection for the app
python analysis/01_questions.py
python analysis/02_incrementality.py
python analysis/03_week21_rootcause.py
python analysis/04_ai_eval.py
uvicorn app.main:app --port 8000
```

The app reads only `data/parquet/`, which is committed, so it runs without the raw CSVs.
`pipeline/export_deploy.py` writes the slimmed deployment projection (the app does not need
`order_id`, `order_ts` or the raw value components, and dropping them keeps the repo small).

## The AI analyst

`POST /api/ask` with `{"question": "..."}` returns:

```json
{"answer": "ROAS: 3.10x.", "value": 3.1, "sql": "select round(...) as value", "chart": null, "intent": "scalar"}
```

- **Read-only.** It composes queries only from the semantic layer, and refuses any question that asks
  to change, delete or overwrite data.
- **Asks back when it is ambiguous.** No metric recognised, or two metrics named, returns a question
  rather than a guess.
- **Always returns the SQL** it ran, so any number can be checked.
- **Accuracy: 20/20 on our own 20-question test set** ([`reports/AI_EVAL.md`](reports/AI_EVAL.md)).
  Treat that as an upper bound: the test set was written after the engine, so it flatters it.

## Method notes

- **Incrementality.** Staggered rollout, 4 cities on 1 Jun and 5 on 27 Jul, so the late cities are a
  not-yet-treated control between 1 Jun and 26 Jul. Three designs (late-city control, same-city
  non-adopters, both), restaurant and week fixed effects, restaurant-clustered SEs, restaurant-level
  bootstrap, event study for parallel pre-trends, and randomisation inference for the city-level ITT
  because 9 clusters are too few for asymptotic SEs. Details in `reports/incrementality.json`.
- **Attribution.** 24h last-click, same customer, same restaurant, click inside the campaign flight.
  Chosen because it reproduces the sales team's 3x, and the sensitivity table in `METRICS.md` shows
  what the number becomes at every other window.
- **Metric choices and data-quality findings** are in [`METRICS.md`](METRICS.md); the schema is in
  [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md); the AI audit trail is in [`AI_USAGE.md`](AI_USAGE.md).
