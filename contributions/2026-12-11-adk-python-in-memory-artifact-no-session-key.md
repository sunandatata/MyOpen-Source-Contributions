# Encode the scope of session-less in-memory artifact keys

| | |
|---|---|
| **Company** | Google |
| **Repository** | [google/adk-python](https://github.com/google/adk-python) |
| **Issue** | No issue filed; the bug is described in the PR body (follow-up to [#7599](https://github.com/google/adk-python/pull/7599) and [#7706](https://github.com/google/adk-python/issues/7706)) |
| **Pull request** | Not opened: fixed upstream first in [5630c88](https://github.com/google/adk-python/commit/5630c88af0f89afde9af63ccae1d4ed746b22751). Old branch: [fix/in-memory-artifact-no-session-encoding](https://github.com/sunandatata/adk-python/tree/fix/in-memory-artifact-no-session-encoding) |
| **Commits** | [9ffd2e2](https://github.com/sunandatata/adk-python/commit/9ffd2e260686cf9613c2ba0485ab51be3c169450) fix(artifacts): encode the scope of session-less in-memory artifact keys |
| **Status** | Closed (not needed: fixed upstream on 2026-12-14) |
| **Domain** | Backend |
| **Technologies** | Python, asyncio, pytest |

## Problem

ADK's `InMemoryArtifactService` stores files ("artifacts") that agents save. A call with `session_id=None` means "this user's own files, shared across sessions", the same place the `user:` filename prefix points to.

When `app_name` or `user_id` contains `/` or `%` (for example `team/alice` or `50%off`):

- `save_artifact(..., session_id=None)` works, but `load_artifact`, `list_versions`, `list_artifact_versions`, `get_artifact_version` and `delete_artifact` with `session_id=None` cannot find the file again.
- Worse, the session-less lookup can land on another user's file. `load_artifact(user_id="team/alice", session_id=None, filename="notes.txt")` returned the session file `user/user:notes.txt` that user `team` saved in session `alice`, and `delete_artifact` with the same arguments deleted it.

Reproduction (before the fix):

```
InMemoryArtifactService  user_id='team/alice'   load(session_id=None)=None   load('user:')=found  list_versions=[]
InMemoryArtifactService  user_id='50%off'       load(session_id=None)=None   load('user:')=found  list_versions=[]
team/alice got: team's private data
```

## Root cause

The service builds one string key per artifact. To stop IDs that contain `/` from mixing up scopes (issue #7706), it escapes `/` and `%` in `app_name` and `user_id` (`_encode_segment`).

PR #7599, merged on 2026-12-11, added a new branch to `_artifact_path` for `session_id=None`. That PR was written against an older `main`, before the escaping existed, so its new branch joined the raw IDs: `f"{app_name}/{user_id}/user/user:{filename}"`. Both changes were correct on their own; together they produced a key that skips the escaping.

`save_artifact` was not affected because it adds the `user:` prefix before building the key, so it takes the escaped branch. Every other method took the raw branch, so saves and reads disagreed, and a raw key could equal another scope's escaped key.

## Solution

One line: the `session_id=None` branch now uses the same escaped `scope` as the `user:` branch:

```python
if session_id is None:
  return f"{scope}/user/user:{filename}"
```

Design notes:

- Kept the branch order so mypy still knows `session_id` is a string in the session branch below.
- Keys for IDs without `/` or `%` are unchanged, so nothing that worked before moves (an existing test pins those keys).
- Considered rewriting the filename to `user:` first so both cases share one return line. Rejected to keep the diff minimal and the type narrowing simple.
- `GcsArtifactService` has a separate open discussion about escaping (#8532, PRs #8537/#8538), so it is left out of scope.

## Testing

- Unit tests added:
  - Two new cases in `test_in_memory_slash_in_identifiers_keeps_scopes_separate`: a session-less user scope against a colliding session scope, in both orders.
  - New `test_in_memory_no_session_id_round_trips_encoded_identifiers`, for `team/alice`, `50%off` and app `team/project`: save, load, list versions, version metadata, `user:` lookup and delete, all with `session_id=None`.
  - Result: 5 of the new cases fail on `main` (8834257); all 10 cases of the two tests pass with the fix.
- Commands run locally (Python 3.11):
  - `pytest tests/unittests/artifacts -n 8` → 2332 passed, 29 xfailed
  - `pytest tests/unittests/tools tests/unittests/sessions tests/unittests/flows tests/unittests/test_runners.py -n 4` → 6660 passed, 3 skipped, 26 xfailed. (A first run with 8 workers showed 2 failures while the machine ran out of memory; the rerun had none, and the failing resume test passes alone on both branch and `main`.)
  - `pre-commit run --files <changed files>` → all hooks passed (ruff, isort, pyink, addlicense, ADK compliance, codespell)
  - `mypy` on the changed file → no issues (same as `main`); `pylint` → 9.54/10 (same as `main`, no new messages)
  - Manual script with the public API: after the fix, every session-less round trip works and `team/alice` no longer reads `team`'s file.
- CI status: not run yet (PR not opened).

## Impact

For apps that use `InMemoryArtifactService` (tests, local development, some samples) with IDs containing `/` or `%`, session-less artifact calls now find the right file and can no longer read or delete a file from a different user's session. Verified only with unit tests and a local script.

## Review notes

2026-12-14: before the PR was opened, a Google maintainer (George Weale) fixed the same bug upstream in commit [5630c88](https://github.com/google/adk-python/commit/5630c88af0f89afde9af63ccae1d4ed746b22751) ("encode app and user ids in sessionless in-memory keys"). It uses the same approach (reuse the escaped scope and add the `user:` prefix) and adds 136 lines of tests. This branch now conflicts with `main`, so no PR is needed. Lesson: in busy repos, open the PR soon after preparing it.

## Interview explainer

**Root cause in one breath:** two correct PRs merged into a bug. One added escaping of IDs in storage keys; the other, written before that, added a new code path that built keys without the escaping. Saves used the escaped key and reads used the raw one.

**Design choices:** smallest possible fix (reuse the escaped `scope`), no change to keys of plain IDs, tests that check both the round trip and that two scopes stay isolated.

**Likely interview questions:**

1. Why do you need to escape `/` when you join IDs into one key?
2. How can two correct pull requests produce a bug when both are merged?
3. Why did saving work but loading fail?
4. How did you prove the cross-user read, and why does it matter even for an in-memory service?
5. How would you prevent this class of bug in the future (for example, one function that builds every key)?
