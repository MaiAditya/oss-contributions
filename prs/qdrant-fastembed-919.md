# qdrant/fastembed #919: Add perplexity-ai/pplx-embed-v1-0.6b text embedding model

- **Status:** in review (opened 2026-11-30)
- **Pull request:** https://github.com/qdrant/fastembed/pull/919
- **Issue:** https://github.com/qdrant/fastembed/issues/613
- **Size:** +102 / -0 in 3 files, 1 commit(s)

## Problem

FastEmbed had no support for `perplexity-ai/pplx-embed-v1-0.6b`, a prefix-free multilingual embedding model requested in &#35;613, so it could not be used with `TextEmbedding`.

## Fix

Added the model with a new `PooledTanhNormalizedEmbedding` class that applies `tanh` to mean-pooled output before normalizing.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`5b8e2888`](https://github.com/qdrant/fastembed/pull/919/commits/5b8e28883ce659c9c551eaca5aad137102501935) | 2026-11-30 | MaiAditya | Add perplexity-ai/pplx-embed-v1-0.6b text embedding model |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>fastembed/text/pooled&#95;tanh&#95;normalized&#95;embedding.py</code> | +74 | -0 |
| <code>fastembed/text/text&#95;embedding.py</code> | +2 | -0 |
| <code>tests/test&#95;text&#95;onnx&#95;embeddings.py</code> | +26 | -0 |
