# Arize-ai/openinference #4552: fix(instrumentation): keep decorator spans open across generator iteration

- **Status:** in review (opened 2026-12-05)
- **Pull request:** https://github.com/Arize-ai/openinference/pull/4552
- **Issue:** https://github.com/Arize-ai/openinference/issues/4496
- **Size:** +735 / -92 in 3 files, 1 commit(s)

## Problem

`OITracer` decorators ended the span when a generator was created, and `llm` and `decision` left their span current between yielded items.

## Fix

Kept spans open across generator and async generator iteration and ended them on exhaustion, error or early close.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`007d886b`](https://github.com/Arize-ai/openinference/pull/4552/commits/007d886b808bbcacd53a166d891aba030eefe4d2) | 2026-12-01 | MaiAditya | fix(instrumentation): keep decorator spans open across generator iteration |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>python/openinference-instrumentation/src/openinference/instrumentation/&#95;tracers.py</code> | +265 | -92 |
| <code>python/openinference-instrumentation/src/openinference/instrumentation/context&#95;attributes.py</code> | +29 | -0 |
| <code>python/openinference-instrumentation/tests/test&#95;manual&#95;instrumentation.py</code> | +441 | -0 |
