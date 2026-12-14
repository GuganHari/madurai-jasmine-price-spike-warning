# Madurai Jasmine — Agricultural Market Intelligence & Price Spike Warning

A static, responsive dashboard built with HTML, CSS, JavaScript and Chart.js. It reads the historical project data from local JSON files and can be hosted on GitHub Pages.

## Run locally

Because the dashboard loads JSON with `fetch`, serve this folder over HTTP rather than opening `index.html` directly as a `file://` URL.

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish with GitHub Pages

1. Put the contents of this folder (`index.html`, `assets/`, `data/`, and this README) in the root of a GitHub repository, or in the repository's `/docs` folder.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the branch (usually `main`) and the folder (`/ (root)` or `/docs`) containing `index.html`, then save.
5. Wait for the Pages deployment to finish and open the URL shown in Settings → Pages.

No Python server or backend is required after deployment. Chart.js and the fonts are loaded from public CDNs, so visitors need an internet connection.

https://guganhari.github.io/madurai-jasmine-price-spike-warning/#overview

## Data included

- `data/master.json` — daily calendar panel, including blank market days and contextual weather/calendar fields.
- `data/market.json` — observed Agmarknet jasmine market records.
- `data/weather.json` — NASA POWER weather series.
- `data/events.json` — festival and public-holiday calendar records.
- `data/muhurtham.json` — Muhurtham date records.
- `data/test_predictions.json` — saved held-out test predictions used for model metrics and confusion counts.

## Research scope and limitations

- Market: Anna nagar (Uzhavar Sandhai), Madurai, Tamil Nadu.
- Market observations: 16 July 2024 to 25 November 2026; 679 observed market days and 184 blank calendar dates in the daily panel.
- Latest recorded modal price: ₹400/kg on 25 November 2026; latest recorded arrival: 0.04 metric tonnes.
- The warning reproduces the project's rule: alert when the selected day's modal price is at or below 13/14 of the rolling 7-calendar-day median, requiring at least 3 observed prices in that window.
- The target studied by the research is a 50% or larger price rise within the next 3 calendar days. The warning is an experimental historical indicator, not a guaranteed forecast or farmer/trading advisory.
- Test set: 164 days, 20 spike days. Price-dip rule: 12 hits, 37 false alerts, 8 misses, 107 correct quiet days. Logistic regression: 7 hits, 22 false alerts, 13 misses, 122 correct quiet days. XGBoost: 19 hits, 109 false alerts, 1 miss, 35 correct quiet days.
- The market sample is one small farmers' market, not the full Madurai wholesale flower trade. Missing market days remain blank. Weather and calendar associations do not prove causation. The test period excludes December and January.

## Important implementation note

This site is a static historical dashboard. It does not fetch live Agmarknet prices, execute Python models in the browser, or generate a live forecast. The Spike Warning tab reproduces the documented price-dip rule using the included historical data.
