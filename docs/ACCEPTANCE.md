# Final acceptance record - 26 October 2026

**Accepted as a historical research portfolio, with the limitations below.** All ten artifact milestones are complete on 26 October. The final handoff adds resume evidence, a self-guided mock interview and reproducibility instructions. Publication verification for this documentation commit is reported in the accompanying chat after push; this file does not predeclare a future CI result.

## Acceptance map

| Criterion from the brief | Evidence and scope |
|---|---|
| Rebuild from attributed, fingerprinted input | Source DOI/CC BY 4.0 in [data card](DATA_CARD.md); archive and partition hashes in committed manifests; [run path](REPRODUCIBILITY.md) |
| Test time and feature availability | Synthetic feature, fit-boundary and holdout tests; observed inputs only through t-2; no current-hour weather |
| Fair model comparison including uncertainty/failures | [Final results](HOLDOUT_RESULTS.md): identical 6,533 observed targets, all 6,552 slots predicted; subgroup coverage and largest errors disclosed |
| Explain operational assumptions plainly | [Decision study](DECISION_RESULTS.md) and [portfolio evidence](PORTFOLIO.md): assumed costs/capacity, no measured savings |
| Demo and reproducible run path | [Offline demo](../demo/index.html), [reproduction guide](REPRODUCIBILITY.md), [interview walkthrough](INTERVIEW_GUIDE.md) |

## Verification record

On 26 October, a separate full Git clone at scientific commit `a6a1fc917f6e213de27f891b52d136a1f148d358` and a new Python 3.12 environment installed the pinned model extra successfully. A fresh source download through Windows PowerShell passed certificate validation and matched the committed SHA-256. The direct Python download failed with an expired-certificate validation error; its cause was not established. The verified alternative is documented in [reproduction](REPRODUCIBILITY.md); TLS validation was never bypassed.

The new environment successfully ran data audit, preparation, baselines, features, model comparison, backtests, intervals, decisions, frozen prediction restoration and demo generation. **All 65 tests passed.** Training/validation/test CSVs, model validation predictions, backtest predictions, interval predictions and final holdout predictions matched the original bytes. The final report and demo matched after normalizing text line endings. The frozen report was preserved, and no settings were changed using test outcomes.

Eleven JSON reports agreed in all scientific fields. The comparison explicitly identified metadata differences instead of treating them as numeric drift:

- `source_manifest.json`: the audit timestamp changes with a new audit.
- `part05_models.json`: the recorded plan fingerprint reflects LF body lines with a final CRLF; a fresh Windows checkout uses CRLF throughout. Reconstructing the mixed-line-ending representation reproduced the original saved hash exactly.
- `part06_backtest.json`: the backtest-plan hash reflects LF versus CRLF, plus the changed raw hash of the Part 5 report.
- `part07_intervals.json`: the changed raw Part 5 report hash.
- `part08_decisions.json`: the propagated raw Part 7 report hash.

No other JSON differences were found; SVG charts matched after normalizing line endings. These older raw-text provenance hashes are platform-sensitive. They were not rewritten in the original evidence. The final holdout freeze already canonicalizes text to LF and its verification passed unchanged.

Independent arithmetic from saved predictions reconfirmed MAE 185.605886 versus 272.895616 (31.9865% relative reduction), coverage 5,922/6,533 overall and 214/273 at 22:00, and the failure example used in the interview walkthrough.

Earlier evidence remains in the [24 October note](daily/2026-10-24.md): 1,140 metric-field checks and browser tests of first/last boundaries, selection, next/previous and actual reveal/hide. The demo's content is unchanged and reproduced exactly today; browser controls were not retested today. The notebook's rendered methods, table and charts were verified on 14 October; that visual check is historical, not newly repeated today. The optional notebook was not re-executed in this final fresh environment. This acceptance covers the Python pipeline, existing demo and documentation, not live deployment or every operating system.

## Limitations retained at handoff

One historical station; Jan-Sep 2018 holdout rather than a full year; source-clock/DST ambiguity; unknown actual reporting latency and no latency-sensitivity study; missing hours and uncertain zero-count interpretation; limited chronological tuning; no formal interval guarantee; weaker coverage at some hours; hypothetical decision assumptions; no live deployment or prospective validation. The final holdout is consumed and cannot be reused to tune models while retaining an untouched-test claim.

The software license is unspecified (separate from the source data's CC BY 4.0). Selecting a software license is an owner decision and was not an acceptance criterion. No license was invented during maintenance.

The learning materials and mock-interview guide are complete artifacts, not proof of the learner's independent authorship or proficiency. The project explicitly discloses AI assistance. Personal practice remains the learner's next step.

## Maintenance boundary

After acceptance, stop new scientific milestones. Only address demonstrated reproducibility, documentation or presentation problems; preserve all original scientific evidence and never tune against final holdout outcomes. No empty activity commits. The existing 19:00 Colombo check-in should be quiet when no useful maintenance or action is needed.
