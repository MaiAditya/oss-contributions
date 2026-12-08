# neuml/txtai #1794: Pass stop strings to non-streaming Hugging Face LLM generation

- **Status:** merged 2026-12-08 by @davidmezzetti
- **Pull request:** https://github.com/neuml/txtai/pull/1794
- **Issue:** https://github.com/neuml/txtai/issues/1793
- **Size:** +6 / -1 in 2 files, 1 commit(s)

## Problem

Non-streaming generation with Hugging Face models ignored `stop`; only the streaming path honored it.

## Fix

Set `stop_strings` next to the tokenizer in `HFLLM.parameters` and extended `testStop` to cover both paths.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`6b7bc190`](https://github.com/neuml/txtai/pull/1794/commits/6b7bc190f1e930b2351eca5e7613f4d0960deb5a) | 2026-12-06 | MaiAditya | Pass stop strings to non-streaming Hugging Face LLM generation |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>src/python/txtai/pipeline/llm/huggingface.py</code> | +2 | -1 |
| <code>test/python/testpipeline/testllm/testllm.py</code> | +4 | -0 |
