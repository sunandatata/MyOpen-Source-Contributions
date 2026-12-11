# Build valid dataset names for DatasetBuilder hub registration

| | |
|---|---|
| **Company** | Amazon (AWS) |
| **Repository** | [aws/sagemaker-python-sdk](https://github.com/aws/sagemaker-python-sdk) |
| **Issue** | [#6643](https://github.com/aws/sagemaker-python-sdk/issues/6643) |
| **Pull request** | Not opened yet (fix committed locally on 2026-12-10; not pushed to the fork yet) |
| **Commits** | 27335d3 fix: build valid HubContentName for DatasetBuilder datasets (local) |
| **Status** | In progress |
| **Domain** | Data engineering |
| **Technologies** | Python, regex, SageMaker Feature Store, SageMaker Hub (ImportHubContent), pytest, unittest.mock |

## Problem

`DatasetBuilder` builds a training dataset from a SageMaker Feature Store group. With `register_as_dataset=True` it should also register that dataset in SageMaker Hub, so it gets a dataset entry and lineage.

If the feature group name has an underscore (for example `my_feature_group_v1`) or is longer than 44 characters, nothing gets registered. The SDK only logs a warning, so the caller gets no dataset, no lineage, and no error to react to.

## Root cause

`_register_as_hub_content_dataset` built the dataset name as `fs-{feature_group_name}-{timestamp}` and sent it to the `ImportHubContent` API unchanged.

`HubContentName` only allows letters, digits and hyphens, up to 63 characters. Feature group names may contain underscores and can be 64 characters long. So the API rejected the name, and a catch-all `except` turned that error into a warning.

## Solution

A new pure helper, `_hub_content_dataset_name(base_name, timestamp)`:

- replaces every character outside `[a-zA-Z0-9-]` with `-`;
- shortens the feature-group part so the whole name fits in 63 characters;
- always keeps the timestamp at the end, so names stay unique.

Names that were already valid do not change.

Design notes:

- The feature-group part is trimmed rather than the end of the whole string, so the timestamp that keeps names unique is never cut off.
- Whether this optional step should raise instead of warn is left unchanged, because the issue author asked for that to be discussed separately.

## Testing

- Unit tests added: 10 new tests. 8 fail with the old naming, and all 10 pass with the fix. Each generated name is checked against the API's own `HubContentName` pattern.
- Commands run locally on 2026-12-10, on upstream master c6e77de:
  - `sagemaker-mlops` `tests/unit/sagemaker/mlops/feature_store`: 617 passed (607 on master)
  - Full `sagemaker-mlops` `tests/unit`: 1296 passed, 6 failed. The same 6 tests in `tests/unit/workflow` fail on master too, because they need a local AWS region.
  - `black --check`, `flake8` and `pydocstyle` pass; `pylint` 10.00/10 on `dataset_builder.py`
- CI status: not run yet (PR not opened).

## Impact

Once merged, dataset registration would work for feature groups whose names contain underscores or are long, instead of failing silently. So far this is verified only with unit tests that mock the AWS call.

## Review notes

None yet. This write-up was rebuilt on 2026-12-11 from the tracker, because the original file was only shared in chat and never committed.

## Interview explainer

**Root cause:** a cloud resource name was built from user data without applying the API's naming rule, and a broad `except` hid the API error.

**Design choices:** a pure helper that is easy to test; replace invalid characters; a length budget that keeps the timestamp; raise-vs-warn left to the maintainers.

**Likely interview questions:**

1. Why trim the group name and keep the timestamp?
2. Should an optional step like lineage registration raise or only warn when it fails?
3. Can two different feature groups now get the same name? When?
4. How did you test an AWS call without an AWS account?
5. Is it better to validate names in the SDK or let the API reject them?
