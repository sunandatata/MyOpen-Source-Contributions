# Pass search params and float16 queries through Faiss's PyTorch wrappers

| | |
|---|---|
| **Company** | Meta |
| **Repository** | [facebookresearch/faiss](https://github.com/facebookresearch/faiss) (`contrib/torch_utils.py`) |
| **Issue** | No issue filed; found by reading the code. The bug is described in the PR body |
| **Pull request** | Not opened yet. Branch: [fix/torch-utils-search-params](https://github.com/sunandatata/faiss/tree/fix/torch-utils-search-params) |
| **Commits** | 38dc119 Pass search params and numeric_type through the torch_utils wrappers; e741756 Test search params and float16 queries in the torch_utils wrappers (web-editor commits, same tree as the tested local commit ef30d2a) |
| **Status** | Awaiting approval (not submitted) |
| **Domain** | AI/ML |
| **Technologies** | Python, PyTorch, Faiss (vector search), SWIG bindings, pytest/unittest |

## Problem

Faiss is Meta's library for vector similarity search, used under many RAG and recommendation systems. `import faiss.contrib.torch_utils` lets Faiss indexes take PyTorch tensors. It does this by replacing methods such as `Index.search` on every index class.

Two things broke once that module was imported:

1. **Search parameters stopped working, even for numpy arrays.** The replacement `search`, `search_and_reconstruct` and `range_search` methods had no `params` argument. So `index.search(xq, k, params=faiss.SearchParameters(sel=faiss.IDSelectorRange(50, 150)))`, the usual way to filter results by ID or set `nprobe` per call, raised `TypeError: ... got an unexpected keyword argument 'params'`. It worked before the import and failed after it.
2. **Float16 queries did not work, and a wrong call gave silent garbage.** `search` accepts `numeric_type`, but did not pass it to the helper that builds the data pointer, which always assumes float32. A float16 tensor with `numeric_type=faiss.Float16` failed an assertion. A float32 tensor with `numeric_type=faiss.Float16` passed the assertion and was then read by the C++ code as float16 data: the results were wrong neighbors with distances of 3.4e38, and no error.

## Root cause

The wrappers in `contrib/torch_utils.py` copy the signatures of the numpy wrappers in `faiss/python/class_wrappers.py`, but were not updated when `params` (and later `numeric_type`) were added there. Because the torch wrapper replaces the method for numpy inputs too (it forwards numpy arrays to the saved numpy method), a missing argument breaks every caller, not only torch users. Separately, `torch_replacement_search` called `search_methods_common(x, k, D, I)` without `numeric_type`, so the pointer was always built with `swig_ptr_from_FloatTensor`, while `search_ex` was told the data was float16.

## Solution

- `search`, `search_and_reconstruct` and `range_search` now take a keyword-only `params=None`. It is forwarded to the numpy method for numpy inputs and to the C++ call (`search_ex`, `search_and_reconstruct_c`, `range_search_c`) for tensors, on CPU and GPU.
- `search` passes `numeric_type` to `search_methods_common` (so a float16 tensor gets a float16 pointer and a float32 tensor declared as float16 is rejected) and to the numpy method.
- Existing positional arguments (`D`, `I`, `R`, `numeric_type`) keep their positions, so current callers are unaffected.

Alternatives considered:

- Adding `params` to `search_preassigned` too: left out, because the numpy `search_preassigned` asserts that `params` is `None` (not supported there either).
- Making `params` positional: rejected, because it would shift existing positional arguments; keyword-only matches the numpy API.

## Testing

- New tests in `tests/torch_test_contrib.py` (one method per case, sharing a helper, as Faiss's AGENTS.md asks):
  - `test_search_params`, `test_search_and_reconstruct_params`, `test_range_search_params`: with an `IDSelectorRange(50, 150)`, numpy and torch queries give the same results as a separate index that holds only the selected vectors.
  - `test_search_float16`: float16 torch queries with `numeric_type=faiss.Float16` return the same neighbors as the same values in float32, and float32 data declared as float16 raises instead of returning garbage.
- On upstream `main` (3634d63), built from source (CPU, generic): the 4 new tests fail (3 `TypeError`, 1 `AssertionError`). With the fix: `tests/torch_test_contrib.py` 17 passed.
- Same results with the `faiss-cpu` 1.16.1 wheel and the fixed `torch_utils.py` copied in.
- `tests/test_contrib.py` and `tests/test_search_params.py` on the source build: 99 passed.
- `flake8` on the changed files: only E741 (variable named `I`), the same naming the existing code uses.
- The fork branch was fetched back and compared with the tested commit: identical tree.
- CI status: not run yet (PR not opened).

## Impact

After importing `faiss.contrib.torch_utils`, filtered search and per-call search parameters work again for numpy and torch queries, and float16 torch queries work instead of failing or silently returning wrong neighbors. Verified with the unit tests above on CPU; the GPU code path gets the same one-argument change but was not run here (no GPU).

## Review notes

None yet. Faiss needs the Meta CLA signed before a PR can be merged.

## Interview explainer

**Root cause in one line:** a wrapper layer that copies another API's signatures fell out of sync with it, so a newer keyword argument was rejected and a dtype flag was not passed on.

**Design choices:** keyword-only `params` to keep existing positional calls working; forward the same arguments on both the numpy and the tensor path; leave `search_preassigned` alone because the API under it does not support `params`; test against an independent reference (an index holding only the allowed IDs) instead of mocking.

**Likely interview questions:**

1. Why did importing a torch helper module break numpy searches?
2. What is an `IDSelector`, and why does filtered vector search matter for RAG?
3. Why did a float32 tensor declared as float16 return garbage instead of an error?
4. Why make `params` keyword-only instead of adding it as a positional argument?
5. How did you test the GPU path without a GPU, and what risk is left?
