# Prune empty event handler entries when handlers are unregistered in botocore

| | |
|---|---|
| **Company** | Amazon (AWS) |
| **Repository** | [boto/botocore](https://github.com/boto/botocore) |
| **Issue** | [#3915](https://github.com/boto/botocore/issues/3915) |
| **Pull request** | [#3929](https://github.com/boto/botocore/pull/3929) (branch [fix/hooks-prune-empty-trie-nodes](https://github.com/sunandatata/botocore/tree/fix/hooks-prune-empty-trie-nodes)) |
| **Commits** | 69d535b Prune empty event handler trie nodes on unregister; 579a3fa Test that unregister prunes empty handler trie nodes; 0c4fba2 Add changelog entry for pruning empty handler trie nodes |
| **Status** | Submitted |
| **Domain** | Cloud |
| **Technologies** | Python, botocore event system (HierarchicalEmitter, prefix trie), pytest, tracemalloc |

## Problem

botocore is the core library under boto3 and the AWS CLI. Every client has an event emitter: code registers handlers on dotted event names such as `before-call.s3.PutObject`, and botocore calls them at the right moment.

Two things went wrong when a handler was unregistered:

1. **Memory kept growing.** After the last handler for an event name was removed, the entry for that name stayed in the emitter. Registering and unregistering handlers on 100,000 different event names left 100,000 empty entries and about 59 MB of memory on the client (the reproduction in the issue). This matters for long-lived clients that add and remove handlers on dynamically named events.
2. **A crash on a harmless call.** Unregistering a handler from an event name that only exists as a prefix of a registered one, for example `unregister('before-call.s3', h)` when only `before-call.s3.PutObject` has handlers, raised `AttributeError: 'NoneType' object has no attribute 'first'`. Unregistering from an unknown event name is normally a silent no-op.

## Root cause

The emitter stores handlers in `_PrefixTrie` (`botocore/hooks.py`), a tree with one node per part of the event name. Each node's `values` is either `None` (no handler was ever added there) or a `NodeList`, a named tuple of three lists (`first`, `middle`, `last`).

`_remove_item` deletes a node when `not next_node['children'] and not next_node['values']`. A tuple with three items is always truthy in Python, even when all three lists are empty, so this test was never true for a node that once had handlers. That node stayed, and so did every node above it, because each still had a child.

The same function read `node_list.first` without checking for `None`, so a node that is only a path to deeper names crashed.

## Solution

- New helper `_has_values(node)`: true only if `values` is not `None` and at least one of its three lists is non-empty (`any(node_list)`). The prune check uses it, so a node with no handlers and no children is removed, and the existing recursion then removes empty parents too.
- New helper `_remove_value(node, key_parts, value)`: removes the value from the first list that holds it (same order as before) and raises `ValueError` if no list holds it, including when `values` is `None`. This is what the `remove_item` docstring already promised. The only caller, `HierarchicalEmitter.unregister`, already catches `ValueError`, so for users the call becomes a no-op instead of a crash.
- A changelog entry in `.changes/next-release/`, as botocore requires.

Alternatives considered: resetting an empty `NodeList` to `None` (would also work, but touches more places that read `values`); only updating the docstring instead of raising (the issue offered both; raising keeps the documented contract and needs no change in the caller).

## Testing

- Unit tests added: 11 new tests in `tests/unit/test_hooks.py` (8 for `_PrefixTrie.remove_item`, 3 through `HierarchicalEmitter`): pruning a plain and a wildcard key, keeping a parent that still has handlers, keeping sibling keys, keeping a key with other handlers left, `ValueError` for a value not at the key, for a prefix-only key and for a missing key, no trie growth over 100 register/unregister cycles, no error when unregistering from a prefix, and registering again after a key was pruned.
- On upstream `develop` (e76edf0) 8 of the 11 new tests fail; with the fix all 54 tests in `test_hooks.py` pass.
- `pytest tests/unit -n 2` (with an empty AWS config file, see below): 5272 passed, 113 skipped.
- Functional tests that register or unregister handlers (`test_s3.py`, `test_event_alias.py`, `test_events.py`, `test_client.py`, `test_credentials.py`, `test_retry.py`, `test_sagemaker.py`, plugin tests): 782 passed, 10 skipped.
- Full `pytest tests/functional -n 2`: the sandbox (8 GB memory) kills two test workers for lack of memory and pytest-xdist then stops with an internal error, on `develop` and on the branch alike. Before it stopped: branch 42,983 passed and 1 failed (the test on the killed worker); `develop` 42,292 passed and 1 failed the same way. So the full functional suite was not completed here.
- `pre-commit run` on the changed files: ruff check, ruff format, end-of-file and whitespace hooks pass.
- Issue's reproduction script: before the fix 100,000 nodes and 59.0 MB kept, and `AttributeError` on the prefix unregister; after the fix 0 nodes, 0.0 MB, and the prefix unregister is a no-op.
- Note: 4 S3 addressing-style tests in `tests/unit/test_client.py` fail on both `develop` and the branch when a local `~/.aws/config` sets S3 options; they pass with `AWS_CONFIG_FILE` pointed at an empty file.
- CI status: pending (PR opened 2026-12-22).

## Impact

Clients that register and unregister handlers on many different event names no longer grow in memory, and an unregister on a prefix event name no longer crashes. Clients with a fixed set of event names behave exactly as before.

## Review notes

None yet.

## Interview explainer

**Root cause:** a truthiness check on a container (a named tuple of three lists) instead of on its contents. A tuple with items is always truthy, so the "is this node empty?" test never passed and empty entries were never deleted.

**Design choices:** two small helpers so the intent is named in code; keep the existing recursive pruning, which already handles parents once the leaf check is right; raise the documented `ValueError` and rely on the caller that already catches it; tests on both the private trie and the public emitter.

**Likely interview questions:**

1. Why is `NodeList([], [], [])` truthy in Python, and what does `any()` check instead?
2. What is a prefix trie, and why does botocore use one for event names with wildcards?
3. How did you prove the memory leak and its fix (tracemalloc)?
4. Why raise `ValueError` inside the trie instead of returning silently?
5. How do you make sure removing nodes does not delete handlers that other event names still need?
