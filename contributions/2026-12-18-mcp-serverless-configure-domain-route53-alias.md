# Create the Route 53 alias for configure_domain correctly

| | |
|---|---|
| **Company** | Amazon (AWS) |
| **Repository** | [awslabs/mcp](https://github.com/awslabs/mcp) (`src/aws-serverless-mcp-server`) |
| **Issue** | None filed. The bug is described in the PR body. |
| **Pull request** | [#5345](https://github.com/awslabs/mcp/pull/5345) |
| **Commits** | [501df8b](https://github.com/sunandatata/mcp/commit/501df8b020b2fb1e8e2fac7cdd20722e15f01d3f) fix(aws-serverless-mcp-server): create configure_domain's Route 53 alias correctly; [1e64db6](https://github.com/sunandatata/mcp/commit/1e64db6) test(aws-serverless-mcp-server): cover the configure_domain alias target and hosted zone choice |
| **Status** | Submitted |
| **Domain** | Cloud |
| **Technologies** | Python, boto3 (Route 53, CloudFront, ACM), DNS, MCP, pytest, unittest.mock |

## Problem

The AWS Serverless MCP server lets an AI agent deploy a web app and then attach a custom domain with the `configure_domain` tool. With `create_route53_record=True`, the tool writes a Route 53 alias record that should send the domain to the app's CloudFront distribution.

Two things went wrong:

1. The record pointed at `<distribution ID>.cloudfront.net`, for example `E2QWRUHAPOMQZL.cloudfront.net`. That name does not exist, so the custom domain never reached the site, even though the tool reported success.
2. The hosted zone (the DNS "folder" the record goes into) could be the wrong one:
   - `app.notexample.com` was put into the zone `example.com`;
   - for `app.dev.example.com`, the parent zone `example.com` could be picked over `dev.example.com`, the zone that actually answers for that name;
   - a private zone with the same name could be picked, although CloudFront aliases can't live in a private zone;
   - a domain typed with capital letters matched no zone.

## Root cause

- `_create_route53_record` built `AliasTarget.DNSName` as `f'{distribution_id}.cloudfront.net'`. The [Route 53 AliasTarget API reference](https://docs.aws.amazon.com/Route53/latest/APIReference/API_AliasTarget.html) says to use "the domain name that CloudFront assigned when you created your distribution" (like `d111111abcdef8.cloudfront.net`). The distribution ID and that domain name are different values. The existing unit test even asserted the wrong value, while its mocked distribution had the right `DomainName`.
- The zone was the first entry where `domain_name.endswith(zone_name)`. A plain string check has no label boundary, no preference for the most specific zone, no check for private zones, and is case-sensitive.

## Solution

- `_update_cloudfront_distribution` returns `(distribution_id, distribution_domain)`, taking `DomainName` from the `DistributionSummary` it already finds. The alias target and the tool's result use that domain. No extra API call.
- New pure helper `_find_public_hosted_zone(hosted_zones, domain_name)`:
  - lowercases both names and drops the trailing dot;
  - matches only if the domain equals the zone name or ends with `.` plus the zone name (whole labels);
  - skips zones with `Config.PrivateZone` set;
  - keeps the longest matching name, the same way DNS delegation picks the most specific zone.
- With no public zone that contains the domain, the tool returns `No public Route 53 hosted zone found for <domain>` and writes nothing.

Design notes:

- Paging through `list_hosted_zones` (and the ACM and CloudFront lists) is already proposed in [#5179](https://github.com/awslabs/mcp/pull/5179), so this PR does not touch it. The helper takes a plain list, so it works the same on zones from every page.
- Not done: a new `hosted_zone_id` parameter so the user can name the zone. It would change the tool's interface, which is too much for a bug fix.
- Rejected: keeping private zones as a fallback. AWS refuses CloudFront aliases there, so the result would be an error from Route 53 anyway, only less clear.

## Testing

- Unit tests added or updated: in `tests/test_configure_domain.py`, 2 existing tests updated to expect the real distribution domain, plus 12 new cases: the alias target, zone choice (lookalike domain, parent vs subzone, private zone skipped, capital letters), three no-public-zone cases, and four helper edge cases (apex, trailing dot, missing `Config`, missing `Name`).
- On the old code, 10 cases fail: the 2 updated tests and the 8 new cases that go through `configure_domain`. One of them (the empty zone list) fails only because the error message changed. The 4 helper tests need the new function, so they can't run on the old code.
- Integration tests: none. They would need a real AWS account, a domain and a CloudFront distribution.
- Commands run locally on 2026-12-18, on upstream main f953cf5:
  - `uv run pytest tests/test_configure_domain.py`: 16 passed
  - `uv run pytest tests`: 529 passed, 2 failed. The same 2 tests in `test_deployment_manager.py` fail on main too (517 passed, 2 failed), because they rely on read-only file permissions and the test machine ran as root.
  - `ruff check`, `ruff format --check`, `pyright` (0 errors) on the changed files; `pre-commit run --files` passes except gitleaks, which could not be installed (Go downloads blocked).
- CI status: pending. No checks had started right after the PR was opened. Fork PRs from first-time contributors usually wait for a maintainer to approve the workflows.

## Impact

Once merged, `configure_domain` would create an alias record that points at the distribution's real CloudFront name, in the zone that actually serves the domain. So far this is verified only with unit tests that mock the AWS calls, not against a real AWS account.

## Review notes

None yet.

## Interview explainer

**Root cause:** a hostname was built from the wrong field (the distribution ID instead of the domain name CloudFront assigns), and DNS zones were matched as plain strings instead of label by label.

**Design choices:** reuse data the code already fetched; a small pure helper that is easy to test; longest match like DNS delegation; skip private zones because AWS forbids CloudFront aliases there; leave paging to the existing PR so the two don't overlap.

**Likely interview questions:**

1. What is a Route 53 alias record, and how is it different from a CNAME?
2. Why is `endswith` wrong for matching domain names?
3. Why pick the longest matching zone?
4. What is split-horizon DNS, and why skip private zones here?
5. How did you test DNS changes without an AWS account?
