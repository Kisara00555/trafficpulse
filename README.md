# TrafficPulse

**Hourly traffic forecasting with honest evaluation and uncertainty.**

Status: **All ten project parts complete, 26 October 2026.** Historical research prototype; see the [acceptance record](docs/ACCEPTANCE.md) for verification scope and remaining limitations.

[![Data contract tests](https://github.com/Kisara00555/trafficpulse/actions/workflows/tests.yml/badge.svg)](https://github.com/Kisara00555/trafficpulse/actions/workflows/tests.yml)

## The question

Can we forecast the next hour's reported westbound I-94 traffic volume more reliably than simple historical baselines, using only information available before that hour starts?

This is a historical research prototype for a hypothetical traffic-operations analyst. An explicitly hypothetical capacity-planning exercise now compares shortfall and unused-capacity penalties across nine scenarios. The data do not contain staffing, costs, speed, incidents, or travel time. Traffic volume is not a direct measure of congestion, and this project cannot demonstrate reduced congestion or real savings.

## What this project demonstrates

- Forecasting with time-based evaluation and explicit information-availability rules.
- Data engineering that catches missing hours and repeated timestamps, not just null cells.
- Simple baselines before complex models; error analysis by time and season.
- Prediction intervals, calibration checks, and transparent operational scenarios.
- Reproducible code, meaningful tests, documented decisions, and incremental Git history.

See [the roadmap](docs/ROADMAP.md) for actual completion dates. The [resume evidence](docs/PORTFOLIO.md), [interview guide](docs/INTERVIEW_GUIDE.md), and [reproduction guide](docs/REPRODUCIBILITY.md) provide the final handoff. Interview proficiency requires your own practice; no completed learner interview is claimed.

## Start here

- **Result:** MAE 185.6 versus 272.9 vehicles/hour for the weekday/hour baseline on 6,533 observed Jan-Sep 2018 hours: 32.0% lower average absolute error. [Full result and caveats](docs/HOLDOUT_RESULTS.md).
- **Reliability:** nominal 90% ranges covered 90.6% overall, but only 78.4% at 22:00. One historical station does not establish current operational performance.
- **Demo:** open [demo/index.html](demo/index.html) locally; it replays 48 preselected historical hours, with actual-count reveal. It is not live inference.
- **Reproduce:** follow the [fresh-clone instructions](docs/REPRODUCIBILITY.md); preserve the final report and use the documented frozen verification path.

## Part 1 source audit

| Structural check | Result |
|---|---:|
| Raw rows | 48,204 |
| Distinct source timestamps | 40,575 |
| Hourly slots from first to last timestamp | 52,551 |
| Absent hourly slots | 11,976 |
| Timestamps represented by multiple rows | 5,445 |
| Exact duplicate rows | 17 |
| Timestamps with conflicting traffic counts | 0 |
| Rows with nonpositive Kelvin temperature | 10 |

No blank cells were found. Missing hours and duplicate observations still require explicit treatment. Counts use a naive hourly grid because the source labels times as local CST without resolving daylight-saving interpretation. The largest gap spans 7,386 missing hourly slots. We will not interpolate traffic through that gap.

The full evidence is in [day01_audit.json](reports/day01_audit.json); the input fingerprint and attribution are in [source_manifest.json](reports/source_manifest.json).

## Part 3 baseline results

We calculated training summaries without opening the final test partition, then compared three reference forecasts on the same 8,667 eligible hours in the 2017 validation period. Lower MAE means a smaller typical absolute error.

The fitted means use only training counts available by the first validation forecast: source timestamps through 2016-12-31 22:00 inclusive (25,328 observed hours). Descriptive training profiles use all 25,329 observed training hours; they are not used as fitted forecast parameters. A review on 12 October corrected this one-hour boundary and regenerated the results below.

| Baseline | MAE (vehicles/hour) | RMSE (vehicles/hour) |
|---|---:|---:|
| Training global mean | 1,742.8 | 1,985.1 |
| Training weekday + hour mean | **279.1** | **461.7** |
| Same hour last week | 302.6 | 564.2 |

The weekday-and-hour average beat repeating last week's exact count on this validation population. The same-week-lag was available for 8,667 of 8,713 observed validation targets (99.5%); the comparison excludes the 46 targets without that lag. These are historical results for one station and one validation year, not a guarantee of future performance. Full details are in the [training-only summary and validation report](reports/part03_baselines.json), the [error comparison chart](reports/part03_baselines.svg), and the [executed analysis notebook](notebooks/03_training_baselines.ipynb).

## Part 4 forecasting inputs

Run `python -m trafficpulse.features` after Part 2. This verifies the training/validation fingerprints and creates 15 calendar, exact-time lag and rolling-history inputs in ignored local CSVs. Missing readings remain missing. All observed inputs stop at least two hours before the forecast target; the final holdout is not loaded.

Of 8,713 observed validation targets, 8,148 have every feature (93.5%). Part 5 now handles missing inputs and compares learned models. See the [feature contract](docs/FEATURE_CONTRACT.md), [coverage report](reports/part04_features.json), and [daily explanation](docs/daily/2026-10-14.md).

## Part 5 model comparison

Using settings selected on 2016 data, the tree model achieved **MAE 190.2 vehicles/hour**, compared with **278.7** for the weekday/hour baseline and **381.1** for Ridge, on the same **8,713 observed 2017 validation targets**. All targets were predicted, including 565 with incomplete historical inputs. These are validation results for one historical station; the final holdout was evaluated later in Part 9.

See the [experiment plan](docs/MODELING_PLAN.md), [full comparisons and limitations](docs/MODEL_RESULTS.md), and [machine-readable results](reports/part05_models.json). After data preparation, install the modeling dependencies with `python -m pip install -e ".[model]"`, then run `python -m trafficpulse.models`.

## Part 6 performance across time

The tree beat all three baselines and Ridge in each 2017 quarter under both fixed-origin and quarterly-refit policies. Quarterly tree MAE ranged from **175.3 to 206.4 vehicles/hour**. Refitting changed annual tree MAE only from 190.16 to 189.98; this does not establish a reliable improvement. Error varies substantially by month and hour, and complete inputs still permit large failures. Final holdout results are reported in Part 9.

Run `python -m trafficpulse.backtest` after Part 5. See the [fixed backtest plan](docs/BACKTEST_PLAN.md), [comparisons and failure cases](docs/BACKTEST_RESULTS.md), and [full results](reports/part06_backtest.json).

## Part 7 uncertainty ranges

Using January-June calibration errors, nominal 90% tree ranges covered **90.3% of 4,397 observed July-December 2017 targets**, with mean width **843.1 vehicles/hour**. The baseline covered 88.3% with wider ranges. Coverage fell to **76.6% at 22:00** and **86.2% in December**: the overall rate does not guarantee reliability for every hour. These are previously inspected development data; final holdout results are reported in Part 9.

Run `python -m trafficpulse.intervals` after Part 5. See the [interval specification](docs/INTERVAL_PLAN.md), [coverage and limitations](docs/INTERVAL_RESULTS.md), and [full evidence](reports/part07_intervals.json).

## Part 8 hypothetical decisions

Across 4,397 observed July-December 2017 hours, planning from the tree's upper bound reduced shortfall from **19.1% to 2.7% of hours** under an assumed 500 vehicle-equivalents per resource block. Mean unused capacity rose from **254.3 to 653.4 per hour**. More conservative planning was not always cheaper, and the simpler baseline beat the tree's point rule in one of nine assumed cost/capacity scenarios despite worse forecast MAE. These are simulated tradeoffs, not real staffing savings or congestion improvements.

Run `python -m trafficpulse.decisions` after Part 7. See the [scenario specification](docs/DECISION_PLAN.md), [all comparisons and caveats](docs/DECISION_RESULTS.md), and [full results](reports/part08_decisions.json). Models and intervals were unchanged; the final holdout was evaluated later in Part 9.

## Part 9 final holdout and demo

On the same **6,533 observed January-September 2018 targets**, the frozen tree scored **MAE 185.6 vehicles/hour**, versus **272.9** for the weekday/hour baseline: **32.0% lower average absolute error**, not an accuracy percentage. Its nominal 90% ranges covered **90.6%** overall, but only **78.4% at 22:00**. The specification was published before the final assessment; no settings were changed using these outcomes. The holdout is now consumed and must not become a tuning set.

Open the self-contained [historical replay demo](demo/index.html) locally in a browser (GitHub shows its HTML source). It covers the first 48 hours chosen before evaluation, with an hour selector, visible input cutoff and optional actual-count reveal. It is saved forecast replay, not live inference or a deployed service. See [final results, limitations and reproduction steps](docs/HOLDOUT_RESULTS.md), [the frozen specification](docs/HOLDOUT_PLAN.md), and [the full report](reports/part09_holdout.json).

## Run Part 1

Python 3.10 or later for the standard-library data pipeline. Use Python 3.12 and the pinned model extra for the complete modeling workflow and all tests.

```sh
python -m venv .venv
# Activate on Windows PowerShell:
.venv\Scripts\Activate.ps1
# Or on macOS/Linux: source .venv/bin/activate
python -m pip install -e ".[model]"
python -m trafficpulse.data --download
python -m unittest discover -s tests -v
```

For the standard-library data steps only, an installation-free alternative is to set `PYTHONPATH` to `src`, then run the last two commands. On PowerShell use `$env:PYTHONPATH='src'`; on macOS/Linux use `export PYTHONPATH=src`.

The download is about 396 KB. Repeated runs reuse the local archive and verify it against the recorded SHA-256 checksum. The archive is excluded from Git. Delete or move the local archive yourself only if intentionally requesting a fresh download. If UCI changes the archive, the pipeline stops for review instead of silently accepting changed inputs.

## Repository guide

Part 2: run `python -m trafficpulse.prepare` after Part 1. This creates ignored local CSVs in `data/processed/` and a reproducible [manifest](reports/part02_manifest.json). Part 3: run `python -m trafficpulse.baselines`; this reads only the training and validation CSVs and writes the [baseline report](reports/part03_baselines.json) and charts in `reports/`. The executed notebook is [03_training_baselines.ipynb](notebooks/03_training_baselines.ipynb). For notebook execution use Python 3.12+ with `nbformat nbclient ipykernel nbconvert`; from the repository root set `PYTHONPATH` to `src` (PowerShell: `$env:PYTHONPATH='src'`; macOS/Linux: `export PYTHONPATH=src`), then run `python -m nbconvert --execute --to notebook --inplace notebooks/03_training_baselines.ipynb`. The standard-library pipeline supports Python 3.10+. Missing targets remain blank; weather is retained only in the raw source. See the [latest learning note](docs/daily/2026-10-26.md).

- `src/trafficpulse/data.py`: download, source verification, structural audit.
- `src/trafficpulse/baselines.py`: training-only summaries and identical-population validation scores.
- `tests/test_data.py`: small examples that test consequential data failure modes.
- `tests/test_baselines.py`: partition, missing-lag, and no-test-input checks.
- `docs/PROJECT_BRIEF.md`: forecasting contract and evaluation plan.
- `docs/DATA_CARD.md`: field meanings, source, license, and limits.
- `docs/ROADMAP.md`: one learning milestone per session.
- `docs/daily/2026-10-26.md`: latest plain-language explanation and interview practice.
- `.github/workflows/tests.yml`: automated tests on each push and pull request. [Initial GitHub verification passed](https://github.com/Kisara00555/trafficpulse/actions/runs/37206079243).

## Source and license

Hogue, J. (2019). *Metro Interstate Traffic Volume*. UCI Machine Learning Repository. [DOI: 10.24432/C5X60B](https://doi.org/10.24432/C5X60B). [Official dataset page](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume).

Source data are licensed **CC BY 4.0**. The source covers a single historical Minnesota traffic station and does not establish performance on current traffic or other locations. No software license has been selected yet; choose one before broader distribution.

## Portfolio integrity

This repository was developed with AI assistance as a learning project. The learner should run each milestone, explain its assumptions, and make substantive choices before describing the finished project as their own interview work. Resume claims must describe completed, measured work. No invented accuracy, savings, deployment, or users.
