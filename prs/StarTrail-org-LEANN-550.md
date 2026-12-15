# StarTrail-org/LEANN #550: fix(cli): keep the passage id scheme when rebuild and watch replay a build

- **Status:** merged 2026-12-15 by @ASuresh0524
- **Pull request:** https://github.com/StarTrail-org/LEANN/pull/550
- **Issue:** https://github.com/StarTrail-org/LEANN/issues/549
- **Size:** +39 / -0 in 3 files, 1 commit(s)

## Problem

`leann rebuild` and `leann watch` dropped `--id-scheme` when replaying a build, so `content-hash` indexes came back with sequential IDs after a file changed.

## Fix

Passed the `passage_id_scheme` stored in `meta.json` as `--id-scheme` when reconstructing build arguments.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`1ba9ea47`](https://github.com/StarTrail-org/LEANN/pull/550/commits/1ba9ea4769bd64652559f32f4c91bd826fa3c46a) | 2026-12-09 | MaiAditya | fix(cli): keep the passage id scheme when rebuild and watch replay a build |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>docs/changelog.d/2026-12-09-rebuild-keep-id-scheme.md</code> | +11 | -0 |
| <code>packages/leann-core/src/leann/cli.py</code> | +2 | -0 |
| <code>tests/test&#95;rebuild&#95;cli.py</code> | +26 | -0 |
