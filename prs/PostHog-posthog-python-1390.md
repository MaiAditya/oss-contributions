# PostHog/posthog-python #1390: fix(ai): capture Gemini tools from a dict config

- **Status:** merged 2026-12-16 by @turnipdabeets
- **Pull request:** https://github.com/PostHog/posthog-python/pull/1390
- **Issue:** https://github.com/PostHog/posthog-python/issues/1389
- **Size:** +44 / -2 in 3 files, 1 commit(s)

## Problem

Gemini tools passed through a dict `config` were missing from `$ai_generation` events, even though `system_instruction` from the same dict was captured.

## Fix

Read `tools` from dict configs too, with the same credential masking as typed tools.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`0dc2516c`](https://github.com/PostHog/posthog-python/pull/1390/commits/0dc2516c22bd8bd889e6d6b61bb89a816a87f65e) | 2026-12-16 | MaiAditya | fix(ai): capture Gemini tools from a dict config |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>.sampo/changesets/gemini-dict-config-tools.md</code> | +5 | -0 |
| <code>posthog/ai/gemini/gemini&#95;converter.py</code> | +6 | -2 |
| <code>posthog/test/ai/gemini/test&#95;gemini.py</code> | +33 | -0 |
