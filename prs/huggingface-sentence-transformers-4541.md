# huggingface/sentence-transformers #4541: &#91;fix&#93; Support per-dataset router&#95;mapping in CrossEncoderTrainer

- **Status:** in review (opened 2026-12-06)
- **Pull request:** https://github.com/huggingface/sentence-transformers/pull/4541
- **Issue:** https://github.com/huggingface/sentence-transformers/issues/4540
- **Size:** +105 / -1 in 3 files, 1 commit(s)

## Problem

`CrossEncoderTrainingArguments.router_mapping` was ignored in training on a `DatasetDict`, and the model card used task `document`, so `CrossEncoderTrainer` could raise `No route found`.

## Fix

Added the `dataset_name` column for per-dataset mappings and expanded the mapping for model card dataset statistics.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`2e9b56f6`](https://github.com/huggingface/sentence-transformers/pull/4541/commits/2e9b56f6a3dc178376f19e26efc37db87d2169cf) | 2026-12-06 | MaiAditya | &#91;fix&#93; Support per-dataset router&#95;mapping in CrossEncoderTrainer |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>sentence&#95;transformers/cross&#95;encoder/model&#95;card.py</code> | +23 | -1 |
| <code>sentence&#95;transformers/cross&#95;encoder/trainer.py</code> | +12 | -0 |
| <code>tests/cross&#95;encoder/test&#95;trainer.py</code> | +70 | -0 |
