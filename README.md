# Electricity Grid Load & Peak-Demand Predictor

Dispatch analysts can use next-day hourly Germany load predictions to flag high-demand hours.

**Release:** verified historical replay on real public data, not a live deployment. Open [the static dashboard](site/index.html) after cloning or serve it below. The [metrics](site/metrics.json) identify the training/test dates, baseline, evaluation, and source hashes. [Download the segment results](site/segments.csv).

## Run the project

```bash
python -m pip install -r requirements.txt
PORTFOLIO_WEATHER=1 python run.py
python verify.py
python -m http.server 8000 --directory site
```

The pipeline downloads and caches source data on first use. Set `PORTFOLIO_DATA` to use an existing local cache. Run the last command and open localhost:8000, or build this repository's Docker image to host the published report.

## Data and evaluation

[Open Power System Data 2020-10-06, based on ENTSO-E Transparency. Open-Meteo historical weather; see its attribution terms.](https://data.open-power-system-data.org/time_series/2020-10-06/) Raw data is downloaded at runtime and not republished here. Model is histogram gradient boosting. The training-to-test split is chronological; tuning was not performed on the test set.

* 2018–2019 German total load, MW, UTC. Last quarter of 2019 is held out; this is not a live grid appliance.
* Load inputs are at least 24 hours old. The optional Berlin temperature is an archive reanalysis lagged by 24 hours, not a real-time sensor or a nationwide weather average.
* Train-set 90th percentile defines peak; model and weekly naive forecasts use the same threshold. No locational tariffs, constraints, or dispatch commands are modelled.

## Monitoring and limits

Watch missing or duplicate timestamps, missing features, and changes in the scoring population. When outcomes arrive, track performance by month and operating segment against the baseline. Use a prospective replay before replacing the reference with the learned model. The reports do not execute operational actions.

## Repository contents

- `ingest.py`: source retrieval, validation and feature input preparation.
- `run.py`: model training, baseline, holdout scoring and report generation.
- `site/`: versioned report, aggregates and held-out metrics.
- `verify.py`: output contract and chronology checks; can run without external data.
- `Dockerfile`: optionally serve the static report in a container.
