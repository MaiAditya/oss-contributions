# neuml/txtai #1946: Check for index files under the prefix when an object storage index exists

- **Status:** merged 2026-12-18 by @davidmezzetti
- **Pull request:** https://github.com/neuml/txtai/pull/1946
- **Issue:** https://github.com/neuml/txtai/issues/1922
- **Size:** +61 / -20 in 2 files, 2 commit(s)

## Problem

`Embeddings.exists` returned `True` for an uncompressed cloud object storage index whenever the container existed, so an `Application` failed on startup with `FileNotFoundError` when nothing was saved under the prefix.

## Fix

Required at least one object under the prefix when checking an index path, via a new `objects()` helper.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`b2507b59`](https://github.com/neuml/txtai/pull/1946/commits/b2507b59c859b88d99120aba0d110c87eb074462) | 2026-12-17 | MaiAditya | Check for index files under the prefix when an object storage index exists |
| [`73c1070e`](https://github.com/neuml/txtai/pull/1946/commits/73c1070e42334c70218e416ae92354d050f86f31) | 2026-12-18 | davidmezzetti | Merge branch 'master' into fix/cloud-exists-empty-prefix |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>src/python/txtai/cloud/storage.py</code> | +37 | -20 |
| <code>test/python/testcloud.py</code> | +24 | -0 |
