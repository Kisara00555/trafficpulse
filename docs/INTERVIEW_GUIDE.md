# TrafficPulse interview practice

A self-guided mock interview, prepared 26 October 2026. These are prompts and answer guides, not a record of a completed learner interview. Read the [portfolio evidence](PORTFOLIO.md) and [final limitations](HOLDOUT_RESULTS.md) first.

## Five-minute demonstration

1. Explain the target: count for hour t at the start of t, with observed data only through t-2. For 09:00, the latest usable observed hour is 07:00. The two-hour source cutoff includes an assumed reporting delay; it is not a two-hour forecast horizon.
2. Open the local [demo](../demo/index.html). It works without a server. Select 2018-01-01 01:00 and reveal the actual count. The actual 1,408 is outside the tree range; this is a useful failure example, not a live forecast.
3. Show the [full holdout comparison](HOLDOUT_RESULTS.md). Explain why every method is scored on the same 6,533 observed targets, while predictions exist for all 6,552 slots.
4. Explain one leakage test: changing t-1, t or future observations must not change the feature vector for t. Earlier test observations can become later lag inputs; they cannot become model-training or calibration labels.
5. Finish with limitations: one station, source-clock/DST ambiguity, assumed latency, nonuniform interval coverage and a hypothetical decision study.

## Questions and answer checkpoints

| Interview question | What a sound answer includes |
|---|---|
| Why is a complex model not automatically good? | It must beat a meaningful baseline on comparable future data. Complexity alone proves nothing. Here the frozen tree's MAE is lower, but that finding is limited to the measured station and period. |
| Why not randomly split rows? | Adjacent periods share temporal structure; repeated timestamps can cross boundaries. Chronological splits and fitting cutoffs reflect forecasting information availability. |
| How can a dataset with no blank cells have missing data? | Missing hours are absent rows. Build a timestamp grid; keep absent counts missing and observed zeros as zeros. Never sum repeated weather records into a larger traffic count. |
| Why not use actual weather for the target hour? | It is unavailable when issuing that forecast. Archived forecasts were not supplied. Calendar values are known in advance. |
| How was the model chosen? | A 2016 chronological tuning window selected among three Ridge penalties and two tree leaf limits. The selected tree has 31 leaves. 2017 was evaluated afterward; the final 2018 period was opened only after a published specification freeze. |
| How are missing predictors handled? | The tree handles missing values natively; Ridge uses training-fitted imputation and scaling. Difficult hours are retained rather than dropped from the primary comparison. |
| What does 32% lower MAE mean? | (272.8956 - 185.6059) / 272.8956 is about 0.32. MAE is average absolute count error, not a percentage of correct predictions. |
| Does 90.6% coverage guarantee each next range? | No. It is empirical coverage over the observed holdout. At 22:00 it is only 78.4%; time dependence and varying conditions limit interpretation. |
| Did better forecasts save money? | No measured savings. Nine assumed cost/capacity scenarios show tradeoffs between shortfall and unused capacity. Lower MAE does not guarantee lower decision loss. |
| Can you now tune to fix the July 4 error? | Not while preserving this evaluation as an untouched test of the revised model. The holdout is consumed. Any future research needs a new evaluation design and fresh evidence. |
| Is the demo deployed or making live predictions? | No. It is a self-contained replay of the first 48 test hours chosen before inspecting results. Actual outcomes are bundled; hiding them is a learning aid. |
| What would real deployment require? | Verified latency/timezone semantics, current representative data, monitoring and retraining policies, operational requirements and prospective validation. These are requirements, not completed capabilities. |

## Ten-minute self-check

Explain the project aloud without reading the answer column. Then locate the evidence for each statement. Mark each question as 'can explain', 'needs practice', or 'not yet understood'; do not turn this self-rating into a model metric.

Optional exercise: calculate the MAE reduction using the two four-decimal values above, then explain why 90.6% overall coverage and 78.4% coverage at one hour can both be true.

Personal contribution prompt: which command did you run yourself, which test can you explain, and which modeling choice can you defend? State AI assistance honestly.
