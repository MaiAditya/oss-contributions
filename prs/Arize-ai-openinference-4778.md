# Arize-ai/openinference #4778: fix(langchain): record cache writes reported per TTL

- **Status:** in review (opened 2026-12-15)
- **Pull request:** https://github.com/Arize-ai/openinference/pull/4778
- **Issue:** https://github.com/Arize-ai/openinference/issues/4777
- **Size:** +100 / -0 in 2 files, 1 commit(s)

## Problem

Cache writes that langchain-anthropic and langchain-aws report per TTL were dropped, so spans had `cache_read` but no `cache_write` and cost tracking under-priced them.

## Fix

Summed the `ephemeral_*_input_tokens` counts into `cache_write` when `cache_creation` is 0 or missing.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`9b6b9f59`](https://github.com/Arize-ai/openinference/pull/4778/commits/9b6b9f5938c0e5e1740b2944319aa0adec1d568b) | 2026-12-15 | MaiAditya | fix(langchain): record cache writes reported per TTL |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>python/instrumentation/openinference-instrumentation-langchain/src/openinference/instrumentation/langchain/&#95;tracer.py</code> | +10 | -0 |
| <code>python/instrumentation/openinference-instrumentation-langchain/tests/test&#95;token&#95;counts.py</code> | +90 | -0 |
