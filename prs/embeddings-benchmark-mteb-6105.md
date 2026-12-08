# embeddings-benchmark/mteb #6105: fix: apply static prompt&#95;dict prompts in VllmEncoderWrapper and OpenAIAPIEncodeWrapper

- **Status:** merged 2026-12-06 by @Samoed
- **Pull request:** https://github.com/embeddings-benchmark/mteb/pull/6105
- **Size:** +109 / -50 in 5 files, 2 commit(s)

## Problem

`VllmEncoderWrapper` and `OpenAIAPIEncodeWrapper` sent texts without their prefixes when `use_instructions=False`, so e5-style models were scored without `query: ` or `passage: `.

## Fix

Looked up static prompts in `prompts_dict` with `get_prompt`, as `OpenAIAPITokenEmbedWrapper` does.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`ffce4817`](https://github.com/embeddings-benchmark/mteb/pull/6105/commits/ffce48176dd8e9a83a2afe0d9043f703839adbca) | 2026-12-06 | MaiAditya | fix: apply static prompt&#95;dict prompts in VllmEncoderWrapper and OpenAIAPIEncodeWrapper |
| [`5d32cb87`](https://github.com/embeddings-benchmark/mteb/pull/6105/commits/5d32cb87c5d1dff2eb778e09fb1d6ac6f30db442) | 2026-12-06 | Samoed | simplify logic |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>mteb/models/abs&#95;encoder.py</code> | +41 | -0 |
| <code>mteb/models/openai&#95;wrappers.py</code> | +20 | -24 |
| <code>mteb/models/vllm&#95;wrapper.py</code> | +16 | -25 |
| <code>tests/test&#95;models/test&#95;get&#95;task&#95;instruction.py</code> | +26 | -1 |
| <code>tests/test&#95;models/test&#95;openai&#95;api&#95;wrapper.py</code> | +6 | -0 |
