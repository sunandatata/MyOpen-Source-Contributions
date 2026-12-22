# Report detail defect rates for every evaluator in Azure AI Evaluation

| | |
|---|---|
| **Company** | Microsoft |
| **Repository** | [Azure/azure-sdk-for-python](https://github.com/Azure/azure-sdk-for-python), package `azure-ai-evaluation` (`azure/ai/evaluation/_evaluate/_evaluate.py`) |
| **Issue** | No issue filed; found while reading the metric aggregation code. The bug is described in the PR body |
| **Pull request** | Not opened yet. Branch: [fix/evaluation-aggregate-every-details-column](https://github.com/sunandatata/azure-sdk-for-python/tree/fix/evaluation-aggregate-every-details-column) |
| **Commits** | 62124af [evaluation] Report detail defect rates for every evaluator that returns details; 7730c04 [evaluation] Test detail defect rates of several evaluators in one run; 83dc273 [evaluation] Add CHANGELOG entry (web-editor commits, same tree as the tested local commit 4287036) |
| **Status** | Closed (not needed: another contributor opened the same fix as #50486 on 2026-12-20) |
| **Domain** | AI/ML |
| **Technologies** | Python, pandas, Azure AI Evaluation SDK (safety evaluators, `evaluate()`), pytest |

## Problem

`azure-ai-evaluation` is Microsoft's Python SDK for scoring generative AI apps and agents (quality, safety, red teaming). You pass a dataset and a set of evaluators to `evaluate()`, and it returns per-row results plus summary metrics such as defect rates.

Some safety evaluators also return a breakdown called `details`: `CodeVulnerabilityEvaluator` reports which kind of vulnerability was found (`sql_injection`, `path_injection` and so on), and `UngroundedAttributesEvaluator` reports `emotional_state`, `protected_class` and `groundedness`. `evaluate()` turns each breakdown into its own defect rate, for example `code_vulnerability.code_vulnerability_details.sql_injection_defect_rate`.

When one run has more than one such evaluator, only the last one's breakdown appears in the metrics. Two common cases:

- `CodeVulnerabilityEvaluator` and `UngroundedAttributesEvaluator` in the same run: the code vulnerability breakdown is missing.
- Two `CodeVulnerabilityEvaluator` instances, to compare two models: the first model's breakdown is missing.

Nothing warns you; the keys are just not there. The overall label defect rates (`code_vulnerability.code_vulnerability_defect_rate`) are still correct.

## Root cause

`_aggregate_label_defect_metrics` loops over the result columns. Label columns are collected with `label_cols.append(col)`, but details columns were collected with `details_cols = col`. Every match overwrote the one before, so `details_cols` ended up as one string, the last details column, and only that column was aggregated. The variable was even initialised as a list (`details_cols = []`), which shows the intent.

## Solution

- `details_cols.append(col)`, then loop over every details column and compute its detail defect rates separately, with the same key format as before (`<details column>.<key>_defect_rate`).
- Runs with a single details column produce exactly the same metrics as before.
- The loop reads the column values directly (`for row in df[details_col]`) instead of going through a one-column DataFrame, which also makes the types clear (mypy reports 2 fewer errors on the file).
- CHANGELOG entry under 1.18.13 Bugs Fixed.

Alternative considered: merging all details columns into one dictionary. Rejected, because different evaluators can use the same detail key names, and the metric keys must stay tied to the column they came from.

## Testing

- New `test_aggregate_label_defect_metrics_with_several_details_columns` (two different evaluators) and `test_aggregate_metrics_keeps_details_defect_rates_of_two_evaluators_of_one_kind` (two instances of one evaluator, with a failed row). Both fail on main (AssertionError, KeyError) and pass with the fix.
- `pytest tests/unittests -n 4` in `sdk/evaluation/azure-ai-evaluation` (Python 3.12, upstream main 6cea2c9): 2655 passed, 10 skipped. Main: 2653 passed, 10 skipped.
- `black` 24.4.0 (the version the repo pins) passes on the changed files. pylint with `eng/pylintrc`: 9.51/10 on both main and the branch, no new messages. mypy on `_evaluate.py`: 23 errors on the branch, 25 on main (this package turns mypy and pylint off in CI; only black is on).
- Not run: end-to-end tests (they need Azure resources and recordings).
- CI status: not run yet (PR not opened).

## Impact

Every evaluator that returns details now gets its breakdown in the summary metrics, so safety results can be compared across evaluators and across models in one run. Verified with unit tests on the aggregation function and on `_aggregate_metrics`; not checked against a live Azure AI Foundry project.

## Review notes

2026-12-22: before our PR was opened, another contributor (zuraiz-anjum) opened [Azure/azure-sdk-for-python#50486](https://github.com/Azure/azure-sdk-for-python/pull/50486) on 2026-12-20 with the same fix (`details_cols.append(col)`, a CHANGELOG line and a regression test). Opening a second PR for the same bug would duplicate it, so this branch is not needed. Lesson again: in busy repos, open the PR soon after preparing it.

## Interview explainer

**Root cause in one line:** a loop meant to collect a list of columns used `=` instead of `.append()`, so each match overwrote the last and only one evaluator's breakdown was aggregated.

**Design choices:** smallest possible change; keep the metric key format so dashboards and the Foundry portal see the same names; aggregate each column separately rather than merging them, because evaluators can share detail key names; tests for both "different evaluators" and "same evaluator twice".

**Likely interview questions:**

1. How can a bug like `x = col` instead of `x.append(col)` survive in a big SDK, and how would you catch it earlier (tests with two inputs, type checking)?
2. Why is silently missing data worse than an error?
3. Why aggregate each details column separately instead of merging them into one dictionary?
4. What is a defect rate, and how is it computed from per-row labels?
5. How did you make sure runs with one evaluator get exactly the same metrics as before?
