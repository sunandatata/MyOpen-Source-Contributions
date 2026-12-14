# Read every page of hub content versions in the SageMaker AI Registry

| | |
|---|---|
| **Company** | Amazon (AWS) |
| **Repository** | [aws/sagemaker-python-sdk](https://github.com/aws/sagemaker-python-sdk) (`sagemaker-train`, `sagemaker/ai_registry`) |
| **Issue** | No issue filed; found by scanning the code. The bug is described in the PR body |
| **Pull request** | Not opened yet. Branch: [fix/ai-registry-list-hub-content-versions-pagination](https://github.com/sunandatata/sagemaker-python-sdk/tree/fix/ai-registry-list-hub-content-versions-pagination) |
| **Commits** | 0d95143 fix: read every page in AIRHub.list_hub_content_versions; c9e8b34 test: cover NextToken paging in AIRHub.list_hub_content_versions (web-editor commits, same content as the tested local commit 042b9f5) |
| **Status** | Awaiting approval (not submitted) |
| **Domain** | AI/ML |
| **Technologies** | Python, boto3 (SageMaker `ListHubContentVersions`), SageMaker AI Registry, pytest, unittest.mock |

## Problem

The SageMaker AI Registry stores datasets and evaluators used for model customization (fine-tuning). Each one can have many versions. `AIRHub.list_hub_content_versions` is documented as "List all versions of a hub content", but it returned only the first page of the AWS answer.

Every AI Registry caller goes through it:

- `DataSet.get_versions()`, `Evaluator.get_versions()` and `AIRHubEntity.get_versions()` returned only the first page of versions.
- `delete()` and `delete_by_name()` without a `version` are meant to delete every version. They deleted only the first page, left the other versions in the hub, and still returned `True`, so the caller believed the dataset or evaluator was gone.

## Root cause

`ListHubContentVersions` is a paginated AWS API. When there are more results, the response includes a `NextToken`, and the caller must send it back to get the next page. The SDK sent one request and returned `HubContentSummaries` from it, never reading `NextToken`. botocore has no built-in paginator for this operation, so the loop has to be written by hand. The JumpStart helper `_list_hub_content_versions_helper` in `sagemaker-core` already does exactly that for the same API.

I found it with a small `ast` script that lists functions calling `list_*` / `describe_*` methods without mentioning `NextToken` or a paginator. Then I read each flagged caller and checked whether skipping later pages could change the result.

## Solution

- `AIRHub.list_hub_content_versions` now loops: call the API, add the summaries, stop when `NextToken` is missing or empty, otherwise send it in the next request.
- The request is otherwise unchanged (no `MaxResults` added), and the public signature and return type are unchanged. All callers are fixed by this one change.
- No changelog edit: this repo builds its changelog from commit messages at release time.

Alternatives considered:

- Fixing each caller: rejected, because they all share this function, and the function's own docstring promises all versions.
- Adding `MaxResults=100` to cut the number of calls: left out to keep the request the same as before and the change minimal. It can be a follow-up if maintainers want it.
- A maximum page count as a safety limit: not added, matching the JumpStart helper. The loop ends when the service stops sending a token.

## Testing

- New regression tests in `sagemaker-train/tests/unit/ai_registry/test_air_hub.py`, each failing on `master` (7bdf84b) and passing with the fix:
  - `test_list_hub_content_versions_follows_next_token`
  - `test_list_hub_content_versions_uses_session_client_for_every_page` (also checks that an empty `NextToken` ends the loop)
  - `test_delete_by_name_deletes_versions_on_later_pages` (on master, only `2.0.0` was deleted and the call returned `True`)
- `TZ=UTC pytest tests/unit/ai_registry -n 4`: 2282 passed (master: 2279 passed). Without `TZ=UTC`, `TestCoerceDatetime::test_epoch_integer` fails on both master and the branch, because it depends on the local time zone.
- The rest of `sagemaker-train/tests/unit` was not run: those tests import `sagemaker-serve` and `sagemaker-mlops`, which were not installed here.
- `black --check`, `flake8`, `pydocstyle` on the changed files: pass. `pylint` on `air_hub.py`: 9.86/10 on master and on the branch (two existing import-order messages).
- The fork branch was fetched back and compared with the tested commit: identical.
- CI status: not run yet (PR not opened).

## Impact

Listing versions of an AI Registry dataset or evaluator returns every version, and deleting all versions really removes all of them. Verified with unit tests using a fake two-page `ListHubContentVersions` response; not run against a real AWS account.

## Review notes

None yet.

## Interview explainer

**Root cause in one line:** a "list all" function read only page 1 of a paginated AWS API, so a delete-all left data behind and still reported success.

**Design choices:** fix the one shared function so every caller is fixed at once; keep the request, signature and return type unchanged; stop on a missing or empty token; follow the pattern the SDK already uses for JumpStart.

**Likely interview questions:**

1. What is API pagination, and what does `NextToken` mean?
2. Why fix it in `AIRHub` instead of in each caller?
3. Why is a delete that returns `True` but skips data worse than a list that is too short?
4. How did you test paging without an AWS account?
5. Would you add a page limit or `MaxResults` to the loop? Why or why not?
