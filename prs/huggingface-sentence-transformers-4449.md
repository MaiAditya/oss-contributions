# huggingface/sentence-transformers #4449: &#91;fix&#93; Use encode&#95;query/encode&#95;document in SparseEncoder model cards for IR models

- **Status:** merged 2026-11-27 by @tomaarsen
- **Pull request:** https://github.com/huggingface/sentence-transformers/pull/4449
- **Issue:** https://github.com/huggingface/sentence-transformers/issues/4448
- **Size:** +125 / -118 in 4 files, 2 commit(s)

## Problem

Since v5.4.0, `SparseEncoder` model cards showed the symmetric `model.encode(sentences)` snippet even for retrieval models, so inference-free SPLADE cards encoded documents through the query route.

## Fix

Moved the retrieval usage snippet to the base model card class so sparse cards use `encode_query` and `encode_document`.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`d11ce5d8`](https://github.com/huggingface/sentence-transformers/pull/4449/commits/d11ce5d83f70beb40355447d186ad818afdc9452) | 2026-11-24 | MaiAditya | &#91;fix&#93; Use encode&#95;query/encode&#95;document in SparseEncoder model cards for IR models |
| [`33745e7c`](https://github.com/huggingface/sentence-transformers/pull/4449/commits/33745e7cb0280120cdaf9a2d16215c2e5ae1cf7d) | 2026-11-27 | tomaarsen | Refine sparse encoder model card regression tests |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>sentence&#95;transformers/base/model&#95;card.py</code> | +94 | -6 |
| <code>sentence&#95;transformers/sentence&#95;transformer/model&#95;card.py</code> | +0 | -94 |
| <code>sentence&#95;transformers/sparse&#95;encoder/model&#95;card.py</code> | +0 | -18 |
| <code>tests/sparse&#95;encoder/test&#95;model&#95;card.py</code> | +31 | -0 |
