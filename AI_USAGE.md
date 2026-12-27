# Where AI helped, and where I checked it

The brief scores "AI judgment: where AI helped, where you checked it, and where you didn't use it".
This is the honest log.

## Where AI helped

- **Scaffolding the models.** The 16 SQL models were drafted with an AI assistant from the metric
  spec and the CSV headers. The assistant wrote the first version of every staging query.
- **The incrementality code.** The two-way fixed-effects estimator, the event study and the bootstrap
  were drafted with AI, then rewritten when the first version's fixed-effect demeaning was wrong and
  the estimates came back unstable.
- **The text-to-SQL engine.** The parser, the phrase rules and the semantic layer were built with AI
  pair-programming, then hardened by the 20-question eval in `reports/AI_EVAL.md`.
- **Prose.** The README, the metric definitions and the executive readout were drafted with AI and
  edited for accuracy against the numbers.

## Where AI was wrong, and how I caught it

- **It said the ads worked.** The first draft compared boosted restaurants with non-boosted ones and
  reported a large lift. That is selection: restaurants choose to advertise. The event study showed
  adopters were already outgrowing the control group before Boost existed (₹95/week, t=2.1), which is
  why the report leads with the trend-adjusted number and a range, not a point estimate.
- **It got the week numbers wrong.** The first `week_no` expression divided by 7 without integer
  flooring, so weeks came out as 21.14 and every "weekly" aggregate was silently a daily one. Caught
  by reading the row count: `mart_city_week` had 1,638 rows, which is 9 cities x 182 days, when it
  should have been 9 x 26 = 234. The uniqueness test did not catch it, because fractional weeks are
  still unique.
- **It invented a data-quality story.** A draft claimed the city aliases made Kolkata look 20% smaller.
  Checking: the aliases are 369 rows, 0.1% of volume. Rewritten to say what is actually true, that they
  break the grain and the joins, not the volume.
- **It misread the AOV question.** A first pass said Boost raises AOV. The t-test says -0.07%, p=0.72.
  There is no AOV effect, and the report says so.
- **The AI analyst answered "how many orders were cancelled" with delivered orders.** Caught by the
  eval, fixed with a phrase rule and a `cancelled_orders` metric.

## Where I did not use AI

- **Every number in the report.** Each one is produced by SQL that is checked into `models/` or
  `analysis/`, and the answer table in `reports/answers.csv` carries its own query.
- **The root cause.** The app-version drill-down was done by hand: I opened the order rows for Kolkata
  week 21, split them by `app_version` and `payment_method`, and read the failure counts. AI did not
  propose 7.4.0; the data did.
- **The recommendation.** Cutting spend and re-targeting is a judgement call from the numbers, written
  by hand.

## Reproducing

```bash
python pipeline/run_models.py --export   # build + 46 tests + parquet
python analysis/01_questions.py          # the 15 answers
python analysis/02_incrementality.py     # DiD, event study, bootstrap
python analysis/03_week21_rootcause.py   # the dip
python analysis/04_ai_eval.py            # 20-question accuracy
python analysis/05_budget_optimiser.py    # budget reallocation and break-even CPC
uvicorn app.main:app --port 8000         # dashboards + /api/ask
```
