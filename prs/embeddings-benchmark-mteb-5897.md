# embeddings-benchmark/mteb #5897: fix: skip queries without reranking candidates

- **Status:** in review (opened 2026-11-16)
- **Pull request:** https://github.com/embeddings-benchmark/mteb/pull/5897
- **Issue:** https://github.com/embeddings-benchmark/mteb/issues/5896
- **Size:** +57 / -15 in 2 files, 6 commit(s)

## Problem

Reranking tasks where a query had a missing or empty `top_ranked` entry crashed the random ColBERT baseline with `KeyError` or `IndexError`.

## Fix

Excluded queries without reranking candidates in the shared retrieval filter, after maintainer review.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`29a5d8c1`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/29a5d8c1f365d633054ac45fbddb31623c1e69cb) | 2026-11-16 | MaiAditya | fix: skip queries without reranking candidates in the random ColBERT baseline |
| [`e02ecc59`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/e02ecc5956a4b4f6ee0f8df0c635fc7068a20196) | 2026-11-16 | Samoed | make better fix |
| [`22aaee5b`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/22aaee5bf1dc4f2e625630b1cb15df6e1f62d2f9) | 2026-11-25 | Samoed | fix tests |
| [`6a051286`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/6a0512861552021afe6a5a24855d7746a030e890) | 2026-11-25 | Samoed | Delete tests/test&#95;models/test&#95;random&#95;colbert&#95;baseline.py |
| [`483f6593`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/483f6593a4f39118f9bb4b550050e787791ee74d) | 2026-12-15 | Samoed | Merge remote-tracking branch 'origin/main' into fix/random-colbert-missing-top-ranked |
| [`9d403e0a`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/9d403e0a1ebd09bb87666f92fdcc64f250787e2a) | 2026-12-15 | Samoed | update |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>mteb/abstasks/retrieval.py</code> | +24 | -4 |
| <code>tests/test&#95;search&#95;index/test&#95;search&#95;index.py</code> | +33 | -11 |
