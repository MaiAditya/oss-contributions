# ray-project/ray #68967: &#91;RLlib&#93; Skip the optimizer step on non-finite gradients when torch&#95;skip&#95;nan&#95;gradients=True

- **Status:** in review (opened 2026-12-09)
- **Pull request:** https://github.com/ray-project/ray/pull/68967
- **Issue:** https://github.com/ray-project/ray/issues/68960
- **Size:** +87 / -9 in 3 files, 1 commit(s)

## Problem

With `torch_skip_nan_gradients=True`, `TorchLearner.apply_gradients` still ran the optimizer step on `nan` gradients, so `nan` reached Adam's state and the parameters.

## Fix

Negated the flag in the guard so the step is skipped when any gradient is non-finite, and added a test.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`523853fb`](https://github.com/ray-project/ray/pull/68967/commits/523853fbe7c969b9fb14962a392e09225fdea020) | 2026-12-09 | MaiAditya | &#91;RLlib&#93; Skip the optimizer step on non-finite gradients when torch&#95;skip&#95;nan&#95;gradients=True |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>python/ray/rllib/BUILD.bazel</code> | +12 | -0 |
| <code>python/ray/rllib/core/learner/torch/tests/test&#95;torch&#95;learner&#95;nan&#95;gradients.py</code> | +69 | -0 |
| <code>python/ray/rllib/core/learner/torch/torch&#95;learner.py</code> | +6 | -9 |
