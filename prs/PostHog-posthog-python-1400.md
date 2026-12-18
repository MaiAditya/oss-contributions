# PostHog/posthog-python #1400: fix(ai): capture streamed OpenAI custom tool calls

- **Status:** merged 2026-12-17 by @turnipdabeets
- **Pull request:** https://github.com/PostHog/posthog-python/pull/1400
- **Issue:** https://github.com/PostHog/posthog-python/issues/1399
- **Size:** +164 / -0 in 4 files, 1 commit(s)

## Problem

Streamed OpenAI custom tool calls were captured in `$ai_output_choices` with an empty name and arguments, because the stream accumulator only read `function`.

## Fix

Read `custom.name` and `custom.input` from streamed deltas when there is no `function`, matching the non-streamed shape.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`5c04288d`](https://github.com/PostHog/posthog-python/pull/1400/commits/5c04288d08fabe9527dadf52c8bc9aaebedd63dd) | 2026-12-16 | MaiAditya | fix(ai): capture streamed OpenAI custom tool calls |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>.sampo/changesets/openai-streamed-custom-tool-calls.md</code> | +5 | -0 |
| <code>posthog/ai/openai/openai&#95;converter.py</code> | +10 | -0 |
| <code>posthog/test/ai/openai/test&#95;openai.py</code> | +112 | -0 |
| <code>posthog/test/ai/openai/test&#95;openai&#95;converter.py</code> | +37 | -0 |
