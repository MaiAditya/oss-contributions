# openlit/openlit #2121: fix(vertexai): read generation&#95;config passed as a GenerationConfig object

- **Status:** in review (opened 2026-12-06)
- **Pull request:** https://github.com/openlit/openlit/pull/2121
- **Issue:** https://github.com/openlit/openlit/issues/2120
- **Size:** +211 / -3 in 2 files, 1 commit(s)

## Problem

Vertex AI spans were marked ERROR and lost token counts, cost and messages when `generation_config` was a `GenerationConfig` object, because the code called `.get()` on it.

## Fix

Added `_generation_config` to convert `to_dict()` objects to dicts before reading request parameters.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`e17b9756`](https://github.com/openlit/openlit/pull/2121/commits/e17b9756711175d03ac7f833bf56a6ec60de6c9b) | 2026-12-05 | MaiAditya | fix(vertexai): read generation&#95;config passed as a GenerationConfig object |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>sdk/python/src/openlit/instrumentation/vertexai/utils.py</code> | +16 | -3 |
| <code>sdk/python/tests/test&#95;vertexai&#95;generation&#95;config.py</code> | +195 | -0 |
