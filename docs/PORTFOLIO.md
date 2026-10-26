# TrafficPulse: portfolio evidence

Completed project artifacts, 26 October 2026. This is an AI-assisted learning project. Use these bullets only after you can reproduce the work and explain the choices; they describe repository evidence, not proof that you independently wrote every component. A mock interview guide is provided, but no completed learner interview or independent proficiency is claimed.

## Resume entry

**TrafficPulse | Hourly traffic forecasting | Python, scikit-learn, GitHub Actions**

- Developed an AI-assisted forecasting research project for one historical I-94 station, using timestamp-based lag features, chronological evaluation and tests for information leakage.
- Evaluated a frozen histogram gradient boosting model on 6,533 observed Jan-Sep 2018 hours: MAE 185.6 vehicles/hour versus 272.9 for a weekday/hour baseline, a 32.0% relative reduction in average absolute error.
- Evaluated prediction ranges and hypothetical capacity decisions; documented 90.6% overall holdout interval coverage versus 78.4% at 22:00, and built an offline historical replay demo.

Use two bullets if space is limited. Keep the comparison period, unit and baseline with the headline result. Do not label this result as accuracy, a guaranteed improvement, or a measured operational benefit.

## Evidence behind the claims

| Claim | Inspectable evidence |
|---|---|
| Hourly table preserves gaps and reconciles repeated timestamps | [Cleaning policy](CLEANING_POLICY.md), [manifest](../reports/part02_manifest.json) |
| Inputs stop at t-2; fitting follows the same availability rule | [Feature contract](FEATURE_CONTRACT.md), [feature tests](../tests/test_features.py), [holdout tests](../tests/test_holdout.py) |
| Model selected chronologically before final evaluation | [Model specification](MODELING_PLAN.md), [model results](MODEL_RESULTS.md), [published freeze](https://github.com/Kisara00555/trafficpulse/commit/d6101a1b824ec91d223d750a01fe3df65d90b782) |
| Holdout MAE and coverage | [Final results](HOLDOUT_RESULTS.md), [full report](../reports/part09_holdout.json) |
| Decisions are explicitly hypothetical | [Decision assumptions](DECISION_PLAN.md), [sensitivity results](DECISION_RESULTS.md) |
| Runnable demo and repeatable pipeline | [Replay demo](../demo/index.html), [reproduction guide](REPRODUCIBILITY.md), [acceptance record](ACCEPTANCE.md) |

## A short project explanation

TrafficPulse asks whether recent traffic history and calendar information can beat simple baselines for hourly traffic counts. The difficult part was making the comparison honest: repeated timestamps, missing hours and reporting delays can all cause misleading results. The selected tree reduced average absolute error by about 32% relative to the weekday/hour baseline on the final historical test period. Its uncertainty ranges were less reliable at some hours, so the project documents those failures rather than presenting one average as a guarantee. The decision study uses assumed costs, and the demo replays saved forecasts; neither establishes a deployed traffic service.

## Be ready to explain your contribution

Before an interview, write down what you personally ran, inspected, corrected and understood, separately from what AI generated. Do not invent decisions, code ownership, user adoption, savings or deployment. A useful demonstration is to reproduce the reports, explain a leakage test, and walk through a failed forecast without changing the model using test outcomes.

Source: Hogue (2019), UCI Metro Interstate Traffic Volume, [DOI](https://doi.org/10.24432/C5X60B), CC BY 4.0. Software licensing is still unspecified; this project does not grant a separate software license.
