# lmnr-ai/lmnr-python #473: fix(anthropic): keep the Stream API on instrumented create(stream=True) results

- **Status:** in review (opened 2026-12-04)
- **Pull request:** https://github.com/lmnr-ai/lmnr-python/pull/473
- **Issue:** https://github.com/lmnr-ai/lmnr-python/issues/472
- **Size:** +270 / -14 in 3 files, 3 commit(s)

## Problem

With Anthropic instrumentation on, `messages.create(stream=True)` returned a bare generator, so `with`, `close()` and `.response` failed.

## Fix

Wrapped the SDK `Stream` and `AsyncStream` in a `wrapt.ObjectProxy` that records through the existing generator.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`1fac8959`](https://github.com/lmnr-ai/lmnr-python/pull/473/commits/1fac8959db453686c0ae0f059de7feeb1f1a802f) | 2026-12-04 | MaiAditya | fix(anthropic): keep the Stream API on instrumented create(stream=True) results |
| [`e108a2ca`](https://github.com/lmnr-ai/lmnr-python/pull/473/commits/e108a2ca44b5f5cade6144cf22676e182eeac4f0) | 2026-12-09 | MaiAditya | fix(anthropic): keep partial stream data when a stream is left by an exception |
| [`7d71d810`](https://github.com/lmnr-ai/lmnr-python/pull/473/commits/7d71d8101fc9c43678bb6d7f82726a515c754b78) | 2026-12-19 | MaiAditya | fix(anthropic): end cancelled streams as failed |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>src/lmnr/opentelemetry&#95;lib/opentelemetry/instrumentation/anthropic/&#95;&#95;init&#95;&#95;.py</code> | +6 | -2 |
| <code>src/lmnr/opentelemetry&#95;lib/opentelemetry/instrumentation/anthropic/streaming.py</code> | +154 | -11 |
| <code>tests/test&#95;instrumentations/test&#95;anthropic/test&#95;stream&#95;early&#95;close.py</code> | +110 | -1 |
