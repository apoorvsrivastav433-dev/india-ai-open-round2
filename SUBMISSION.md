# Submit it in 30 minutes

Deadline: **today, 27 Dec, 11:59 PM IST.** Both the project and the walkthrough are needed to be
ranked. Late submissions are not scored.

Do these in order. Do not skip step 1.

---

## 1. Put the code on GitHub (10 min)

1. Go to https://github.com/new
2. Repository name: `india-ai-open-round2`
3. Visibility: **Public**. Do not tick "Add a README".
4. Click **Create repository**.
5. On the empty repo page click **uploading an existing file**.
6. Unzip `tomato-ads.zip` on your laptop. Open the `india-ai-open` folder.
7. Select **everything inside** the folder (all files and folders, not the folder itself) and drag it
   onto the GitHub upload page.
8. **Before you click Commit, check the file list.** You should see `README.md`, `METRICS.md`,
   `DATA_DICTIONARY.md`, `AI_USAGE.md`, `requirements.txt`, `render.yaml`, `Dockerfile`, and the
   folders `app/`, `models/`, `pipeline/`, `analysis/`, `reports/`, `data/parquet/`.
9. **Do not upload:** `data/orders.csv`, `data/ad_clicks.csv`, `data/ad_impressions.csv`,
   `data/campaigns.csv`, `data/restaurants.csv`, `data/sessions.csv`, `data/calendar.csv`,
   `data/*.zip`, `warehouse.duckdb`. They are 200MB+ and the repo will not push.
   **Do upload `data/parquet/`.** The live app reads it. Without it the app has no data and the
   dashboard is empty.
10. If GitHub refuses a file over 25MB, upload in two batches: everything except `data/parquet/fct_orders.parquet`
    first, then that file on its own.
11. Commit message: `Tomato Ads: incrementality analysis, dashboards, AI analyst`.
12. Click **Commit changes**.

Check: open the repo in a private window. It must load without logging in.

---

## 2. Deploy on Render (10 min)

1. Go to https://render.com and sign in with GitHub.
2. **New +** -> **Web Service**.
3. Connect GitHub, pick `india-ai-open-round2`, click **Connect**.
4. Render reads `render.yaml`. If it asks for values, set:
   - Name: `tomato-ads-analyst`
   - Runtime: **Python 3**
   - Build command: `pip install -r requirements.txt`
   - Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
   - Instance type: **Free**
5. **No environment variables.** Nothing else to fill in.
6. Click **Deploy Web Service**. Wait 3-5 minutes for "Live".
7. Open the URL it gives you (`https://<something>.onrender.com`). Check:
   - The dashboard shows numbers and charts.
   - `/restaurant` loads.
   - `/report` loads the executive readout.

**Free tier sleeps after 15 minutes idle and takes about 40 seconds to wake.** Their automated test
POSTs to `/api/ask`, so open your live URL once immediately before you submit, and keep the tab open
while you fill the form.

Sanity check the API before submitting (optional, from your phone browser is fine to skip):
`POST https://<your-url>/api/ask` with body `{"question": "What is the ROAS?"}` returns
`{"answer": "...", "value": 3.1, "sql": "..."}`.

---

## 3. Report link (3 min)

1. Go to https://drive.google.com and sign in.
2. Upload `exec_readout.pdf` from the zip (it is also in `reports/`).
3. Right-click the file -> **Share** -> **General access** -> **Anyone with the link** -> Viewer -> Done.
4. Copy the link. Test it in a private window.

---

## 4. Fill the portal (5 min)

Go to https://indiaaiopen.acciojob.com/aiopen/ and click **Submit project**.

| Field | What to paste |
|---|---|
| Repository | `https://github.com/apoorvsrivastav433-dev/india-ai-open-round2` |
| Live dashboard link | your Render URL, `https://<something>.onrender.com` |
| Report link | your Google Drive link |

**"What you built, in 3 lines" (600 char limit). Paste exactly this:**

```
Built a DuckDB warehouse of the 1.6M-row Boost dataset with 16 dbt-style models, 46 tests and written resolutions for the spec's four ambiguities. Answered all 15 business questions with queries, then used the staggered city rollout (4 cities in June, 5 in July) as a natural experiment: reported ROAS is 3.10x at 24h last-click, but difference-in-differences puts incremental ROAS at 0.47x-0.77x, because Boost moves orders between restaurants rather than creating them. Found the week-21 Kolkata dip: app build 7.4.0 broke UPI payments, 606 failed orders, 83% of the fall. Shipped two dashboards, a 2-page CFO memo, and a read-only text-to-SQL analyst at POST /api/ask (20/20 on my own test set).
```

Tick the confirmation box, then **Submit project**.

---

## 5. The walkthrough (after submitting)

- Your link arrives 1 to 24 hours after you submit, on AccioMatrix.
- You get 48 hours to take it. 15-20 minutes, one attempt, camera and mic on, laptop.
- They ask: why your incrementality estimate is believable, correlation vs causation in the dip, and
  one wrong answer from your AI analyst.

Rehearse these four answers tonight:

1. **Why believe the incrementality number?** The late cities had no Boost at all until 27 July, so
   they are a clean not-yet-treated control. Three designs agree (₹1,033-1,222 per restaurant-week).
   The pre-trend was +₹95/week, so the trend-adjusted number is ₹823 and the honest ROAS is 0.52x-0.70x.
2. **Correlation vs causation in the dip.** Rain was the heaviest in the country that week, but
   conversion on the unaffected app builds held at 17%. The dip splits by app version: 7.4.0 converts
   at 9.3%, everything else at ~17%. Rain does not break UPI.
3. **One wrong answer from the analyst.** It once answered "how many orders were cancelled" with
   delivered orders, because "orders" matched the delivered-orders metric first. Fixed with a phrase
   rule and a separate `cancelled_orders` metric. The eval in `reports/AI_EVAL.md` is what caught it.
4. **What broke while building.** The week number was computed without integer flooring, so "weekly"
   aggregates were silently daily. Caught by the row count (1,638 rows instead of 234).
