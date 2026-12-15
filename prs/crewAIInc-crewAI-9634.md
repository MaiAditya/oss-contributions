# crewAIInc/crewAI #9634: fix(llm): use api&#95;base as the endpoint for openai-compatible providers

- **Status:** merged 2026-12-15 by @Vidit-Ostwal
- **Pull request:** https://github.com/crewAIInc/crewAI/pull/9634
- **Issue:** https://github.com/crewAIInc/crewAI/issues/9633
- **Size:** +44 / -1 in 2 files, 1 commit(s)

## Problem

Passing `api_base` to `LLM(...)` had no effect for OpenAI-compatible providers such as `ollama` and `hosted_vllm`, so requests went to the default localhost endpoint.

## Fix

Passed `base_url or api_base` to `_resolve_base_url`, so `api_base` now overrides env vars and defaults.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`9324793a`](https://github.com/crewAIInc/crewAI/pull/9634/commits/9324793a4a0120ab7854ecb5550d4bcb7da36e5a) | 2026-11-21 | MaiAditya | fix(llm): use api&#95;base as the endpoint for openai-compatible providers |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>lib/crewai/src/crewai/llms/providers/openai&#95;compatible/completion.py</code> | +5 | -1 |
| <code>lib/crewai/tests/llms/openai&#95;compatible/test&#95;openai&#95;compatible.py</code> | +39 | -0 |
