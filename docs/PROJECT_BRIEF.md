# Project brief and forecasting contract

## Intended decision

A hypothetical traffic-operations analyst needs an hourly demand forecast and uncertainty range. Part 8 compares hypothetical capacity-allocation rules under assumed costs. This is decision-support research, not an operational traffic-control system.

## Forecasting contract, version 0.1

- Unit: one source-clock hour at Minnesota DoT ATR station 301, westbound I-94.
- Target: reported traffic count for hour t.
- Issue time: the start of hour t; one-hour horizon.
- Conservative availability assumption: only observations timestamped at or before t-2 are usable, allowing one extra hour for reporting. Real reporting latency is unknown. Latency sensitivity was not evaluated and remains a limitation; it is outside the completed scope.
- Calendar features for t are knowable. Holiday features require a documented calendar, not simply copying a sparse raw label.
- Actual weather during t is not known at issue time. Exclude it from the production-style feature set. Archived weather forecasts are not currently available. Historical weather could be used only at permitted lags.
- No random row split. Repeated timestamps must belong to one partition.
- Split proposal, frozen before model exploration: training before 2017-01-01; validation during 2017; final holdout from 2018-01-01 through the last source timestamp. Part 2 will verify coverage and record any necessary revision before model work.
- Structural checks can inspect all partitions. Model selection, feature tuning, and outcome-distribution exploration must not use final holdout outcomes.
- Rolling evaluation may use genuinely earlier test-period observations once they satisfy the availability rule; no refitting on future outcomes. Document this distinction.

## Planned evaluation

1. Training-only hour-of-week average and same-hour-last-week baselines.
2. MAE in vehicles/hour as the primary error metric, RMSE as a large-error measure.
3. Report coverage and sample counts. Compare models on identical eligible timestamps; separately report performance and coverage on the full scored population with a documented fallback.
4. Calendar-based backtesting on contiguous validation windows. Never assume adjacent rows are adjacent hours.
5. Later quantile or calibrated intervals: empirical coverage, interval width, and breakdowns by season/time. Time dependence means nominal coverage is not guaranteed.
6. Simulated decision costs with explicit staffing capacity and under/over-cost assumptions. Sensitivity analysis, not real savings claims.
7. Evaluate the final selected approach on holdout once, after freezing the specification.

## Acceptance criteria by the final milestone

- Rebuild features and results from attributed, fingerprinted input.
- Test time boundaries and feature availability; no future observations in a forecast.
- Report baseline and selected model on the same population, including failures and uncertainty.
- Explain the main error patterns, limitations, and operational assumptions in ordinary language.
- Provide a small demo and a reproducible run path. Deployment is optional and cannot be claimed unless verified.

## Final status, 26 October 2026

All ten artifact milestones are complete; see the [acceptance record](ACCEPTANCE.md) for verified scope, open limitations and publication evidence. [Portfolio evidence](PORTFOLIO.md), [interview practice](INTERVIEW_GUIDE.md) and [reproduction instructions](REPRODUCIBILITY.md) complete the handoff. This is an AI-assisted historical research prototype. Learner proficiency, live deployment and measured operational impact are not asserted. The final holdout remains consumed; no further scientific tuning is authorized by the maintenance schedule.

## Dated decisions and open questions

Part 9 completed on 24 October 2026 after the specification freeze and first evaluation on 23 October. The tree achieved holdout MAE 185.6 versus 272.9 for the weekday/hour baseline across 6,533 identical observed targets; its nominal 90% ranges covered 90.6% overall but only 78.4% at hour 22. A local 48-hour historical replay demo is provided. No settings were changed using holdout outcomes. The final holdout is now consumed, not available for model selection. See [HOLDOUT_RESULTS.md](HOLDOUT_RESULTS.md). Part 10 now targets 25 October, with final review/handoff on 26 October; there is no spare day for further delays.

The dated entries below describe their status at the time; their references to a sealed holdout are historical.

Part 8 completed on 21 October 2026. Four fixed forecast-based allocation rules were compared across nine explicitly hypothetical capacity/cost scenarios on the same 4,397 July-December 2017 targets. Upper-bound planning reduced shortfall but increased unused capacity; a lower forecast MAE did not guarantee lower decision loss in every scenario. No real staffing or savings claim is supported. The models, intervals and final holdout remain unchanged; see [DECISION_RESULTS.md](DECISION_RESULTS.md). Parts 9 and 10 now target 22 and 23 October, with review/corrections on 24-25 October and final acceptance on 26 October.

Part 7 completed on 18 October 2026. Separate January-June calibration and July-December evaluation produced tree interval coverage 90.3% at mean width 843.1 vehicles/hour across 4,397 observed targets. Nominal coverage is 90%, but hour-22 coverage was only 76.6% and December coverage 86.2%. The fixed model and radii were not adjusted using interval evaluation outcomes. These reused development data and time dependence do not support a formal coverage guarantee. See [INTERVAL_RESULTS.md](INTERVAL_RESULTS.md). Final holdout remains sealed.

Part 6 completed on 17 October 2026. Four expanding-origin quarterly backtests retain the Part 5 settings and availability contract. The tree outperformed the three baselines and Ridge in every quarter under both fitting policies. Quarterly refitting barely changed annual MAE (190.16 to 189.98), so the fixed-origin reference remains provisional. Error slices and large failures are documented in [BACKTEST_RESULTS.md](BACKTEST_RESULTS.md); these are previously inspected validation data, not final holdout evidence. The roadmap now targets Parts 7-10 on 18-21 October and retains the 26 October deadline.

Part 5 completed on 15 October 2026. Settings were selected on a 2016 chronological tuning window, then refitted on available training labels before scoring 2017. Histogram boosting (31 leaves) is the provisional champion: MAE 190.2 versus 278.7 for the weekday/hour baseline on all 8,713 observed validation targets. Ridge scored 381.1. Missing inputs are handled explicitly and final holdout outcomes remain unused. See [MODEL_RESULTS.md](MODEL_RESULTS.md) for populations, tuning evidence and limitations.

Part 4 completed on 14 October 2026: 15 calendar, exact-timestamp lag and rolling-history predictors with no learned preprocessing. All observed inputs are at t-2 or older. Missing inputs are preserved; 8,148 of 8,713 observed validation targets have complete inputs. The final holdout remains sealed. See [FEATURE_CONTRACT.md](FEATURE_CONTRACT.md) for the allowlist, coverage and rules for Part 5 fitting.

The 12 October review corrected Part 3 fitting to stop at 2016-12-31 22:00 inclusive, respecting the two-hour delay at the first validation forecast. The fixed models use 25,328 observed training labels; descriptive profiles retain all 25,329. A regression test changes the unavailable last training label and confirms it cannot change the first forecast. Rounded scores below are unchanged. The delivery deadline is 26 October 2026; see the dated roadmap.

Part 2 implemented the proposed split boundaries without alteration on 7 October 2026. The cleaned output is target-only: one agreed count per source-clock hour, blanks for absent hours, and no interpolation. Weather/holiday fields remain raw and excluded pending later feature decisions. See `CLEANING_POLICY.md` for the frozen rules and structural coverage; timezone interpretation and zero-count meaning remain open.

Part 3, completed on 12 October 2026, summarizes observed training targets and compares three simple baselines on 8,667 common eligible hours in 2017 validation. The training weekday-hour mean achieved MAE 279.1 and RMSE 461.7 vehicles/hour; same-hour-last-week achieved 302.6 and 564.2; the training global mean achieved 1,742.8 and 1,985.1. The exact one-week lag was present for 99.5% of observed validation targets. The analysis loads only the training and validation partitions; the final holdout remains unused. See `reports/part03_baselines.json` and `notebooks/03_training_baselines.ipynb`. These scores are a baseline reference for one station/year, not operational performance.

Part 1 chooses the problem and preserves raw evidence. It does not deduplicate, impute, train, or score a model. We must resolve repeated weather records, missing-hour policy, DST/source-time ambiguity, zero-volume interpretation, temperature faults, and holiday encoding. Long gaps will stay missing. Suitability of the eventual staffing proxy must be evaluated, not assumed.
