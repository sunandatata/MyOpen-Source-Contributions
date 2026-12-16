# Match the CloudWatch session ID exactly in Strands Evals

| | |
|---|---|
| **Company** | Amazon (AWS) |
| **Repository** | [strands-agents/evals](https://github.com/strands-agents/evals) (`src/strands_evals/providers/cloudwatch_provider.py`) |
| **Issue** | No issue filed; found while reading the trace providers. The bug is described in the PR body |
| **Pull request** | Not opened yet. Branch: [fix/cloudwatch-exact-session-filter](https://github.com/sunandatata/evals/tree/fix/cloudwatch-exact-session-filter) |
| **Commits** | 6253e37 fix(providers): match the CloudWatch session ID exactly; 26316c2 test(providers): check the CloudWatch session filters are exact matches (web-editor commits, same tree as the tested local commit 3b5974a) |
| **Status** | Awaiting approval (not submitted) |
| **Domain** | AI/ML |
| **Technologies** | Python, boto3 (CloudWatch Logs `StartQuery` / `GetQueryResults`), CloudWatch Logs Insights query language, OpenTelemetry traces, pytest, unittest.mock |

## Problem

Strands Evals is AWS's framework for evaluating AI agents. `CloudWatchProvider` loads an agent session's traces from CloudWatch Logs (for example, agents running on Bedrock AgentCore) so evaluators can score them.

When you ask for one session, for example `get_evaluation_data("sess-1")`, the provider also returns the traces of every other session whose ID contains `sess-1`: `sess-10`, `sess-11`, `sess-100` and so on. Those traces are evaluated as if they belonged to `sess-1`, and the "final answer" that gets scored can come from a different session.

Demo with mocked CloudWatch results holding one record for `sess-1` and one for `sess-10` (the rows a substring match returns): the provider built session `sess-1` with traces `['t1', 't9']`, and the output used for evaluation was sess-10's answer, "Your order is cancelled.".

## Root cause

Both Logs Insights queries in the provider filtered with `filter attributes.session.id like '<session_id>'`: the events query on the runtime log group and the `spanId → parentSpanId` hierarchy query on `aws/spans`. In Logs Insights, `like` with a quoted string is a **substring** match ([filter documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-Filter.html)).

The provider then hands every returned span to the mapper. `CloudWatchSessionMapper`, which handles Strands traces on AgentCore, groups spans by trace ID and does not check the session ID again, so nothing removes the extra sessions later.

## Solution

- Use `=` instead of `like` in both queries. This is the same filter AWS's own AgentCore investigation queries use (`filter attributes.session.id = "SESSION_ID"`).
- A short comment explains why the match must be exact.
- Side benefit: Logs Insights can use a field index for `=` and `IN` filters, while a `like` filter always scans every event.

Alternatives considered:

- Also filter spans by session ID in Python after the query: safer against any future query change, but a bigger change touching several mappers. The query is the right place to fix it.
- Escape quotes in the session ID: an ID containing `'` still breaks the query. That was already true before, so it's left out of scope and noted in the PR.

## Testing

- New `test_query_matches_session_id_exactly`; `test_hierarchy_enriches_parent_span_id` now also checks the `aws/spans` query. Both fail on main (8170dcd) and pass with the fix.
- `pytest tests -n 4`: 6173 passed, 7 skipped (Python 3.13, all extras installed with uv).
- `ruff check` and `ruff format --check` pass on the changed files. `mypy` on the provider: no issues.
- Not run: `hatch test --all` on Python 3.10-3.14, and `tests_integ` (they need a real AWS account).
- CI status: not run yet (PR not opened).

## Impact

When the provider is pointed at CloudWatch, evaluating one session returns only that session's traces, so scores and the evaluated final answer belong to the right session. The query string change is covered by unit tests. The substring behaviour of `like` comes from the AWS documentation; it was not reproduced against a real AWS account.

## Review notes

None yet.

## Interview explainer

**Root cause in one line:** a query used a substring operator (`like`) where it needed equality (`=`), so one session's evaluation pulled in other sessions whose IDs contained the same text.

**Design choices:** fix it in the query, not with extra filtering afterwards; change both queries so the events and the parent-child links agree; follow the filter AWS documents for AgentCore; leave quoting of IDs for a separate change.

**Likely interview questions:**

1. What is the difference between `like` and `=` in a query language, and when is each one right?
2. Why did the mapper not catch the extra sessions?
3. How did you show the bug without an AWS account?
4. Why does an equality filter run faster than a substring filter when there is an index?
5. A session ID with a quote still breaks the query. How would you fix that safely?
