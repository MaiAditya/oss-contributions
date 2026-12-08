# comet-ml/opik #10118: &#91;issue-10117&#93; &#91;SDK&#93; fix: log DSPy LM spans for models without a provider prefix

- **Status:** merged 2026-12-08 by @BorisTkachenko
- **Pull request:** https://github.com/comet-ml/opik/pull/10118
- **Issue:** https://github.com/comet-ml/opik/issues/10117
- **Size:** +25 / -4 in 2 files, 1 commit(s)

## Problem

`OpikCallback` logged no LM span for DSPy model names without a provider prefix, such as `dspy.LM("gpt-4o-mini")`, so traces had no usage or cost.

## Fix

Treated a model name without `/` as provider `openai`, as DSPy does, and kept splitting prefixed names.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`7c7da823`](https://github.com/comet-ml/opik/pull/10118/commits/7c7da8237a4c299b4f40d9146adfe3e3caba7e72) | 2026-12-06 | MaiAditya | &#91;issue-10117&#93; &#91;SDK&#93; fix: log DSPy LM spans for models without a provider prefix |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>sdks/python/src/opik/integrations/dspy/callback.py</code> | +5 | -1 |
| <code>sdks/python/tests/library&#95;integration/dspy/test&#95;dspy&#95;offline.py</code> | +20 | -3 |
