# Send OpenAPI tool request bodies when the media type has parameters

| | |
|---|---|
| **Company** | Google |
| **Repository** | [google/adk-python](https://github.com/google/adk-python) |
| **Issue** | No issue filed. The bug is described in the PR body, which the project's CONTRIBUTING allows |
| **Pull request** | Not opened (not needed after the upstream fix). Branch: [`fix/openapi-body-media-type-params`](https://github.com/sunandatata/adk-python/tree/fix/openapi-body-media-type-params) |
| **Commits** | [`268182ab`](https://github.com/sunandatata/adk-python/commit/268182ab) fix(tools): send RestApiTool request bodies when the media type has parameters |
| **Status** | Closed: not needed, fixed upstream by a maintainer in [44eda10](https://github.com/google/adk-python/commit/44eda109c267e6b44e4189c0e29d7a7f79479da7) |
| **Domain** | AI/ML · Backend |
| **Technologies** | Python, httpx, OpenAPI 3, HTTP media types (RFC 9110), pytest |

## Problem

ADK's `OpenAPIToolset` turns each operation in an OpenAPI spec into a tool that an agent can call (`RestApiTool`). Suppose the spec declares the request body as `application/json; charset=utf-8`, which generated specs often do. The tool then sent the HTTP request with an **empty body** while still setting `Content-Type: application/json; charset=utf-8`. The model was shown the body fields (for example `name`) and filled them in, but the server received nothing. It usually answered 400, and retrying could not help.

`Application/JSON`, `application/problem+json; charset=utf-8`, `application/x-www-form-urlencoded; charset=utf-8` and `text/plain; charset=utf-8` failed the same way.

Reproduced on `main` (7b4b033) with an `httpx.MockTransport` that echoes the body it receives:

```
'application/json'                {'server_received_body': '{"name":"Rex"}'}
'application/json; charset=utf-8' {'server_received_body': ''}
```

## Root cause

`RestApiTool._prepare_request_params` chooses how to encode the body (`json=`, `data=` or `files=`) by comparing the spec's content key with exact lowercase strings such as `"application/json"`. A key with parameters or different casing matched none of them, so no body was attached. The header was still set from the raw key.

The parser side (`OperationParser._process_request_body`) builds the body parameters for any media type. So the two halves disagreed: the model was asked for the fields, and the sender threw them away.

Per RFC 9110 (section 8.3.1), media types are case-insensitive and may carry parameters, so all of these keys are valid.

## Solution

- Added a small helper, `_media_type_essence()`, that returns the lowercase `type/subtype` part. For example, `"Application/JSON; charset=utf-8"` becomes `"application/json"`.
- The encoding branches compare that value. The `Content-Type` header keeps the spec's original value, so a declared `charset` is still sent.
- A multipart key with parameters now also leaves `Content-Type` unset, so httpx writes it together with the boundary. Plain `multipart/form-data` already worked this way.

Design choices:
- I normalized at the comparison point instead of rewriting the spec at parse time, so the header and the model's view of the spec stay exactly as written.
- I kept the change to one function plus one pure helper, which keeps it easy to review.
- Media types with no branch at all (such as `application/xml`) are out of scope and unchanged.

## Testing

- Unit tests added in `tests/unittests/tools/openapi_tool/openapi_spec_parser/test_rest_api_tool.py`:
  - A parametrized test over five media types (JSON with charset, uppercase JSON, `+json` with charset, form with charset, text with charset). It checks the body kwarg and the header.
  - Multipart with parameters: no forced header, and the boundary matches the body.
  - End to end: a full `tool.call` through `httpx.MockTransport`. The server receives `{"name": "Rex"}`.
- All 7 new cases fail on `main` and pass with the fix.
- `pytest tests/unittests/tools/openapi_tool tests/unittests/tools/apihub_tool tests/unittests/tools/application_integration_tool`: 655 passed.
- `pytest tests/unittests/tools`: 3850 passed, 2 skipped.
- `pre-commit run` on the changed files: all hooks passed (ruff, isort, pyink, addlicense, compliance checks, codespell).
- `mypy` on `rest_api_tool.py`: no issues, the same as on `main`.
- CI status: not run yet, because the PR has not been opened.

## Impact

Agents that call REST APIs through `OpenAPIToolset` now send the body for specs whose media types carry a charset or use other casing. Verified only with unit tests and the mock-transport end-to-end test above.

## Review notes

2026-12-11: before this PR was opened, a Google maintainer fixed the same bug upstream in commit [44eda10](https://github.com/google/adk-python/commit/44eda109c267e6b44e4189c0e29d7a7f79479da7) ("normalize OpenAPI request body media types before encoding"). It uses the same approach (lowercase the media type and drop its parameters before choosing the body encoding) and also encodes text bodies with the declared charset. This branch now conflicts with main, so no PR will be opened. Lesson: in a busy repo, open a prepared fix soon.

## Interview notes

**Root cause in one line:** the code compared media types as exact strings, but media types are case-insensitive and can carry parameters, so `application/json; charset=utf-8` fell through every branch and the body was dropped.

**Design choices:** normalize only where the decision is made, keep the original header, add a pure helper that is easy to test, and keep the scope to known media types.

**Likely interview questions:**
1. What is a media type, and what are its parameters? Why is `charset` one of them?
2. Why keep the original `Content-Type` header instead of the normalized one?
3. Why must the multipart `Content-Type` include a boundary, and who should generate it?
4. How did you prove the bug end to end without a real server?
5. What other places might compare protocol strings too strictly (headers, URLs, enum values)?
