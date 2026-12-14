# Read every ListServices page in the CloudWatch Application Signals MCP server

| | |
|---|---|
| **Company** | Amazon (AWS) |
| **Repository** | [awslabs/mcp](https://github.com/awslabs/mcp) (`src/cloudwatch-applicationsignals-mcp-server`) |
| **Issue** | No issue filed; found by scanning the code. The bug is described in the PR body |
| **Pull request** | Not opened yet. Branch: [fix/applicationsignals-list-services-pagination](https://github.com/sunandatata/mcp/tree/fix/applicationsignals-list-services-pagination) |
| **Commits** | 8 web-editor commits (c5e82a4 … cf1201b), identical in content to the tested local commit 87bb864 |
| **Status** | Awaiting approval (not submitted) |
| **Domain** | Cloud |
| **Technologies** | Python, boto3 (Application Signals `ListServices`), Model Context Protocol, pytest, unittest.mock |

## Problem

The CloudWatch Application Signals MCP server lets AI agents inspect the health of services that AWS Application Signals monitors. Three of its code paths read only the first page of the `ListServices` API (100 services):

- `list_slis` built its SLI health report from the first 100 services, so breached services on later pages were missing from the report and its totals.
- `audit_services`, given a service target without `Environment` (for example `{"Name": "checkout"}`), failed with `Service 'checkout' not found in Application Signals` when that service was on page 2 or later.
- The startup service-to-environment cache (`initialize_env_cache`) only covered the first 100 services, so later services got no `Environment` auto-filled.

Accounts with fewer than 100 services never notice. Larger accounts get silently incomplete answers.

## Root cause

AWS list APIs return results in pages. Each response holds up to `MaxResults` items and a `NextToken` when more exist. These three callers passed `MaxResults=100`, read `ServiceSummaries`, and never looked at `NextToken`. Other callers in the same server (`list_monitored_services`, `endpoint_metrics`, `service_events/tools`, `group_tools`) already looped through every page, and `utils.list_services_paginated` existed for exactly this purpose.

I found it with a small `ast` script that lists functions calling `list_*` / `describe_*` methods without mentioning `NextToken` or a paginator. Then I compared the flagged callers with the ones that already paginate.

## Solution

- All three callers now use the existing `list_services_paginated` helper.
- In `validate_and_enrich_service_targets`, the pages are fetched once per call and reused for every target, instead of once per target.
- Error handling is unchanged. The helper logs and re-raises, and each caller keeps its existing `except` behaviour.
- CHANGELOG: one "Fixed" entry.

**Test-fixture change:** after the fix, the full test suite ran out of memory. The cause was `main()`, which warms the env cache at startup. Two autouse fixtures used an unconfigured `MagicMock` client, whose `list_services()` returns a mock with a truthy `NextToken`, so the new loop never ended. I found it by running the suite file by file with a memory cap, then test by test. The fixtures in `test_server.py` and `test_server_audit_functions.py` now default `list_services` to one empty page, and tests that need services still set their own.

Alternatives considered:

- A hand-written loop in each caller: rejected, because the helper already exists and duplicating loops is how this bug happened.
- boto3's built-in paginator: also correct, but the server's own convention is the helper.

## Testing

- New regression tests, each failing on `main` (db0dfd8) and passing with the fix:
  - `test_server.py::test_list_slis_follows_next_token`
  - `test_service_audit_utils.py::TestValidateAndEnrichServiceTargets::test_validate_enrich_finds_service_on_later_page` (also checks the pages are read only once for two targets)
  - `test_state.py::TestInitializeEnvCache::test_follows_next_token_across_pages`
- Server suite, all files except the two below: 1433 passed (main: 1430).
- `test_audit_services_filtering.py`: 11 passed on main and branch (slow, about 3 minutes, because it retries AWS calls that this environment blocks).
- `test_initialization.py`: `test_aws_client_initialization_error` fails on both main and branch here ("DID NOT RAISE"), so it is environment-related and not caused by this change.
- `ruff check`, `ruff format`: pass. `pyright` on the changed files: 0 errors. Repo pre-commit hooks: pass (gitleaks could not be installed here because Go module downloads are blocked; detect-secrets passed).
- CI status: not run yet (PR not opened).

## Impact

Agents using this MCP server against accounts with more than 100 Application Signals services get complete SLI reports, can audit any service by name, and get Environment auto-filled for all services. Verified with unit tests using a fake two-page `ListServices` response; not run against a real AWS account.

## Review notes

None yet.

## Interview explainer

**Root cause in one line:** the code asked an AWS list API for one page and never followed `NextToken`, so everything after the first 100 results was silently lost.

**Design choices:** reuse the existing pagination helper, fetch once per call in the audit path, keep error handling unchanged, and fix the test mocks so they end pagination the way the real API does.

**Likely interview questions:**

1. What is API pagination, and why do AWS APIs use `NextToken` instead of returning everything at once?
2. Why reuse the helper instead of writing a loop in each place?
3. Why fetch all pages once per call in the audit path?
4. The test suite ran out of memory after your fix. Why, and how did you find the cause?
5. How would you search a large codebase for other missing-pagination bugs?
