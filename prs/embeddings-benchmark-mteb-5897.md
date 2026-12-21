# embeddings-benchmark/mteb #5897: fix: skip queries without reranking candidates

- **Status:** merged 2026-12-20 by @Samoed
- **Pull request:** https://github.com/embeddings-benchmark/mteb/pull/5897
- **Issue:** https://github.com/embeddings-benchmark/mteb/issues/5896
- **Size:** +741 / -124 in 17 files, 14 commit(s)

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
| [`44103c20`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/44103c2038ae1720d680f0b70765274d79568f83) | 2026-12-18 | Samoed | improve statistics calculation |
| [`5668da6d`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/5668da6d198362705deb2ec3455e397c2bdc76df) | 2026-12-18 | Samoed | compute relevant docs per query |
| [`67d20656`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/67d20656e802bd593457b3ebd4384d0300465c78) | 2026-12-18 | Samoed | examples |
| [`9d4bcce8`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/9d4bcce8e9a2d33feb949e323e9ca57ba03b9b8a) | 2026-12-19 | Samoed | more |
| [`20e383ef`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/20e383eff71469686c99cf4d70e7d60f59a0bc79) | 2026-12-19 | Samoed | update |
| [`b375bc73`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/b375bc733c7a1949e26a67865fd1fff743e4df6f) | 2026-12-20 | Samoed | fix test |
| [`fa47f3b6`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/fa47f3b6790bf02585dff8e579551a5acadcc2b0) | 2026-12-20 | Samoed | add pirvate |
| [`d4b8cd40`](https://github.com/embeddings-benchmark/mteb/pull/5897/commits/d4b8cd40b8bae5ed24245b85649fd9c89cab988a) | 2026-12-20 | Samoed | Merge branch 'main' into fix/random-colbert-missing-top-ranked |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>mteb/abstasks/&#95;statistics&#95;calculation.py</code> | +32 | -22 |
| <code>mteb/abstasks/retrieval.py</code> | +33 | -9 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3ComputerScienceBGEm3Reranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3ComputerScienceBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3EnergyBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3FinanceEnBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3FinanceFrBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3HrBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3IndustrialBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3PharmaceuticalsBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/descriptive&#95;stats/Reranking/Vidore3PhysicsBM25sReranking.v2.json</code> | +43 | -8 |
| <code>mteb/mocks/mock&#95;tasks/reranking.py</code> | +45 | -0 |
| <code>mteb/mocks/mock&#95;tasks/retrieval.py</code> | +20 | -0 |
| <code>mteb/types/statistics.py</code> | +10 | -0 |
| <code>tests/test&#95;abstasks/test&#95;retrieval&#95;statistics.py</code> | +68 | -5 |
| <code>tests/test&#95;search&#95;index/test&#95;search&#95;index.py</code> | +33 | -11 |
| <code>tests/test&#95;tasks/test&#95;task&#95;quality.py</code> | +113 | -5 |
