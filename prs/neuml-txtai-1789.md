# neuml/txtai #1789: Separate translated lines and chunks with a space

- **Status:** merged 2026-12-06 by @davidmezzetti
- **Pull request:** https://github.com/neuml/txtai/pull/1789
- **Issue:** https://github.com/neuml/txtai/issues/1788
- **Size:** +14 / -3 in 2 files, 1 commit(s)

## Problem

`Translation.translate` ran multi-line and long inputs together with no separator, so translated lines and chunks were glued into one string.

## Fix

Joined translated lines and chunks of the same input with a space, in plain and `showmodels` output.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`8c850f14`](https://github.com/neuml/txtai/pull/1789/commits/8c850f14b5985fa65b1f0ae9756e568e0422d7b8) | 2026-12-06 | MaiAditya | Separate translated lines and chunks with a space |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>src/python/txtai/pipeline/text/translation.py</code> | +3 | -3 |
| <code>test/python/testpipeline/testtext/testtranslation.py</code> | +11 | -0 |
