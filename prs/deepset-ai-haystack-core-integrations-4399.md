# deepset-ai/haystack-core-integrations #4399: fix: watsonx - report token usage for streaming responses

- **Status:** merged 2026-12-14 by @bogdankostic
- **Pull request:** https://github.com/deepset-ai/haystack-core-integrations/pull/4399
- **Issue:** https://github.com/deepset-ai/haystack-core-integrations/issues/4398
- **Size:** +125 / -3 in 2 files, 1 commit(s)

## Problem

`WatsonxChatGenerator` replies had `meta["usage"]` set to `None` when a `streaming_callback` was used, so streaming runs lost token counts.

## Fix

Read `usage` from stream events, in a final chunk with choices or a trailing one without, into `meta["usage"]`.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`178de8b3`](https://github.com/deepset-ai/haystack-core-integrations/pull/4399/commits/178de8b37549bba3cced77879fed0bc8ed1990f2) | 2026-12-04 | MaiAditya | fix(watsonx): report token usage for streaming responses |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>integrations/watsonx/src/haystack&#95;integrations/components/generators/watsonx/chat/chat&#95;generator.py</code> | +10 | -3 |
| <code>integrations/watsonx/tests/test&#95;chat&#95;generator.py</code> | +115 | -0 |
