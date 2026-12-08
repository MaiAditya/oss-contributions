# pydantic/logfire #3012: Record token usage on OpenAI Agents response spans when sensitive data is excluded

- **Status:** in review (opened 2026-12-04)
- **Pull request:** https://github.com/pydantic/logfire/pull/3012
- **Issue:** https://github.com/pydantic/logfire/issues/3011
- **Size:** +52 / -16 in 2 files, 1 commit(s)

## Problem

With sensitive data tracing turned off, OpenAI Agents Responses API spans had no `gen_ai.usage` input, output, cache-read or reasoning token attributes.

## Fix

Kept recording token usage attributes on Responses API spans when sensitive data is excluded.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`031aea3d`](https://github.com/pydantic/logfire/pull/3012/commits/031aea3d3bad6f0254eb8084ad9ae0fdc76136be) | 2026-12-04 | MaiAditya | Record token usage on Agents response spans without sensitive data |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>logfire-sdk/logfire/&#95;internal/integrations/openai&#95;agents.py</code> | +23 | -16 |
| <code>tests/otel&#95;integrations/test&#95;openai&#95;agents.py</code> | +29 | -0 |
