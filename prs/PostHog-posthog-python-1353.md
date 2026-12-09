# PostHog/posthog-python #1353: fix(ai): declare inclusive cache reporting on OpenAI wrapper generations

- **Status:** merged 2026-12-09 by @ioannisj
- **Pull request:** https://github.com/PostHog/posthog-python/pull/1353
- **Issue:** https://github.com/PostHog/posthog-python/issues/1352
- **Size:** +355 / -4 in 4 files, 2 commit(s)

## Problem

The OpenAI wrapper did not declare that cached tokens are included in the input total, so Claude models via OpenRouter had cached tokens billed twice.

## Fix

Set `$ai_cache_reporting_exclusive` to `False` for OpenAI-shaped usage, as the Gemini wrapper already does.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`2b8456d2`](https://github.com/PostHog/posthog-python/pull/1353/commits/2b8456d2535642852f7e2a3e1a9e1e72857f8599) | 2026-12-06 | MaiAditya | fix(ai): declare inclusive cache reporting on OpenAI wrapper generations |
| [`61aeba97`](https://github.com/PostHog/posthog-python/pull/1353/commits/61aeba9762c97a34ceee977e255af160590eea1b) | 2026-12-09 | MaiAditya | test(ai): cover cache reporting declaration on the async OpenAI client |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>.sampo/changesets/openai-cache-reporting-inclusive.md</code> | +5 | -0 |
| <code>posthog/ai/openai/openai&#95;converter.py</code> | +13 | -0 |
| <code>posthog/ai/utils.py</code> | +40 | -4 |
| <code>posthog/test/ai/openai/test&#95;openai.py</code> | +297 | -0 |
