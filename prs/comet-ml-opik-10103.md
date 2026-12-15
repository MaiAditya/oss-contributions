# comet-ml/opik #10103: &#91;issue-10102&#93; &#91;SDK&#93; fix: keep reasoning&#95;content in streamed LiteLLM traces

- **Status:** merged 2026-12-15 by @andrescrz
- **Pull request:** https://github.com/comet-ml/opik/pull/10103
- **Issue:** https://github.com/comet-ml/opik/issues/10102
- **Size:** +174 / -3 in 3 files, 1 commit(s)

## Problem

`track_completion` dropped reasoning from streamed LiteLLM completions, so logged span output lacked `reasoning_content`.

## Fix

Joined streamed `reasoning_content` deltas into `message.reasoning_content` of the aggregated response.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`e45b6f76`](https://github.com/comet-ml/opik/pull/10103/commits/e45b6f76ff446b07cf2ecb6042b6109cf89b83f7) | 2026-12-04 | MaiAditya | &#91;issue-10102&#93; &#91;SDK&#93; fix: keep reasoning&#95;content in streamed LiteLLM traces |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>sdks/python/src/opik/integrations/litellm/completion&#95;chunks&#95;aggregator.py</code> | +16 | -3 |
| <code>sdks/python/tests/library&#95;integration/litellm/test&#95;litellm&#95;stream&#95;reasoning.py</code> | +134 | -0 |
| <code>sdks/python/tests/unit/integrations/litellm/test&#95;completion&#95;chunks&#95;aggregator.py</code> | +24 | -0 |
