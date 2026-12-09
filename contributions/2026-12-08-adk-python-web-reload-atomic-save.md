# Reload agents in `adk web` when an editor saves by renaming

| | |
|---|---|
| **Company** | Google |
| **Repository** | [google/adk-python](https://github.com/google/adk-python) |
| **Issue** | No issue filed; the bug is described in the PR body, as the project's CONTRIBUTING allows |
| **Pull request** | Not opened yet (awaiting approval). Branch: [`fix/web-reload-on-atomic-save`](https://github.com/sunandatata/adk-python/tree/fix/web-reload-on-atomic-save) |
| **Commits** | [`24e6f41`](https://github.com/sunandatata/adk-python/commit/24e6f41) fix(cli): reload agents in adk web when an editor saves by renaming<br>[`4a5de77`](https://github.com/sunandatata/adk-python/commit/4a5de77) test(cli): cover atomic saves, deletes and renames in adk web reload |
| **Status** | Awaiting approval |
| **Domain** | AI/ML · Backend |
| **Technologies** | Python, watchdog (file-system events), FastAPI dev server, pytest |

## Problem

`adk web --reload_agents` and `adk api_server --reload_agents` are supposed to pick up edits to an agent's code without a restart. With editors that save atomically, such as JetBrains IDEs with "safe write" on, the server kept running the old agent until it was restarted. Deleting a module the agent imports, or renaming it away, was also ignored.

Reproduced on `main` (5745c06, and again on 17717fe) with a real watchdog `Observer` (watchdog 7.1.1, Linux): after `os.replace(tmp, "agents/my_agent/agent.py")`, nothing was evicted from the loader cache, both when the temp file was inside the agents folder and when it was outside it.

## Root cause

`AgentChangeEventHandler` (`src/google/adk/cli/utils/agent_change_handler.py`) overrode only `on_modified`. An atomic save never modifies `agent.py` in place. The editor writes a temporary file and renames it over the original. watchdog reports that as a `FileMovedEvent` whose `dest_path` is `agent.py`, or as a `FileCreatedEvent` when the temporary file was outside the watched tree. Neither event reached `on_modified`, so the agent was never evicted and its runner was never reset.

`adk run --reload_agents` uses a different handler (`_AgentReloadHandler` in `cli.py`) that already reacts to created, deleted, modified and moved events and checks `dest_path`. The two hot-reload paths had drifted apart.

## Solution

- `on_created`, `on_deleted`, `on_moved` and `on_modified` all go through one `_handle_change(event, *paths)` method.
- For a move, both ends are checked. The destination catches an atomic save, and the source catches a module renamed away.
- Directory events are ignored, because the files inside report their own events.
- Agent names are collected in a dict, which keeps their order and evicts each agent once even when both ends of a move belong to it.
- The path-to-agent-names logic moves unchanged into a module-level `_agent_names_for(agents_dir, path)` helper.
- The deprecated `current_app_name_ref` mode keeps its behavior.

Alternatives considered: overriding `on_any_event` like `_AgentReloadHandler` does. Rejected because watchdog also emits opened/closed events, and the typed per-event methods keep the existing `on_modified` API that tests and subclasses rely on.

## Testing

- Unit tests added (`tests/unittests/cli/utils/test_agent_change_handler.py`):
  - an atomic save, for three temp-file names
  - a file renamed away
  - a move between unwatched files (ignored)
  - a file created in the tree
  - a file deleted from the tree
  - a directory move (ignored)
- All results below were re-run on 2026-12-08 against upstream `main` 17717fe.
- The 6 new behavior tests fail on unpatched `main` and pass with the fix. The handler file has 31 tests in total, all passing.
- `pytest tests/unittests/cli`: 1622 passed, 6 skipped, 1 xfailed.
- E2E: a real watchdog `Observer` on a temporary agents folder, then `os.replace` over `agent.py`. On `main` both scenarios fail with nothing evicted. With the fix, both evict `my_agent` and queue its runner for cleanup.
- pre-commit on the changed files (ruff, isort, pyink, addlicense, codespell, ADK compliance checks): all passed.
- mypy, compared the way CI compares it: 74 errors on `main`, the same 74 with the change, no new ones.
- CI status: not run yet.

## Impact

Hot reload in `adk web` / `adk api_server` now picks up saves from editors that save atomically, plus deletions and renames of agent modules. That brings it in line with `adk run`. Verified locally only; not yet reviewed upstream.

## Review notes

None yet.

## Interview notes

**Root cause in one line:** the web server's file watcher only listened for in-place edits, but atomic saves show up as renames or creations.

**Design choices:**
- Check both ends of a move.
- Ignore directory events.
- Deduplicate evictions while keeping their order (a dict rather than a set).
- Keep the existing public `on_modified` method.
- Move the path logic, unchanged, into a pure helper so it can be tested on its own.

**Likely questions:**
1. Why does an atomic save show up as a move or a create instead of a modify, and why do editors save that way (crash safety, no half-written files)?
2. Why check both `src_path` and `dest_path` on a move? Give one example where each end matters.
3. Why ignore directory events? What would go wrong if you handled them?
4. Why a dict instead of a set to collect agent names?
5. How would you test file-watcher behavior without flaky timing? Compare synthetic events in unit tests with a real Observer in an E2E check.
