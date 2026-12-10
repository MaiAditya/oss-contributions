# agentscope-ai/agentscope #4679: fix(model): reject interrupted deepseek non-streaming generations

- **Status:** in review (opened 2026-12-09)
- **Pull request:** https://github.com/agentscope-ai/agentscope/pull/4679
- **Issue:** https://github.com/agentscope-ai/agentscope/issues/4678
- **Size:** +33 / -1 in 2 files, 1 commit(s)

## Problem

Non-streaming DeepSeek generations interrupted with `insufficient_system_resource` or `aborted` came back as completed replies, with truncated tool-call arguments repaired into a dispatchable call.

## Fix

Raised a `RuntimeError` for non-terminal finish reasons, matching streaming mode, and added a test.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`eb5bbb4b`](https://github.com/agentscope-ai/agentscope/pull/4679/commits/eb5bbb4bc19966699d587db006c66a4ee7d73555) | 2026-12-09 | MaiAditya | fix(model): reject interrupted deepseek non-streaming generations |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>src/agentscope/model/&#95;deepseek/&#95;model.py</code> | +11 | -1 |
| <code>tests/model&#95;deepseek&#95;test.py</code> | +22 | -0 |
