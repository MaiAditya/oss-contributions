# Unstructured-IO/unstructured #4816: fix(chunking): keep a table's caption when the table is split into TableChunks

- **Status:** merged 2026-12-21 by @cragwolfe
- **Pull request:** https://github.com/Unstructured-IO/unstructured/pull/4816
- **Issue:** https://github.com/Unstructured-IO/unstructured/issues/4815
- **Size:** +379 / -4 in 5 files, 4 commit(s)

## Problem

When chunking split an oversized table, its `<caption>` was missing from every `TableChunk`, though `partition_html()` kept it in the `Table` element.

## Fix

Added the caption to the first chunk's text and HTML, reduced its row budget, and restored it when reconstructing tables.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`712d87cf`](https://github.com/Unstructured-IO/unstructured/pull/4816/commits/712d87cf3b528a1b7eb91af6f369a24c4f4c0872) | 2026-11-20 | MaiAditya | fix(chunking): keep a table's caption when the table is split into TableChunks |
| [`12e59ce5`](https://github.com/Unstructured-IO/unstructured/pull/4816/commits/12e59ce54da9614a3f60841c05bcae17000186b0) | 2026-11-20 | MaiAditya | fix(chunking): carry a table caption only when it fits with the first rows |
| [`70fded01`](https://github.com/Unstructured-IO/unstructured/pull/4816/commits/70fded019a057f92425f775401c04a128924cfae) | 2026-12-10 | cragwolfe | Merge branch 'main' into fix/table-chunk-caption |
| [`bddba830`](https://github.com/Unstructured-IO/unstructured/pull/4816/commits/bddba830bddb277c99c05feef38bd9e874e7ca38) | 2026-12-18 | MaiAditya | test(chunking): cover caption edge cases and log skipped captions |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>test&#95;unstructured/chunking/test&#95;base.py</code> | +264 | -0 |
| <code>test&#95;unstructured/common/test&#95;html&#95;table.py</code> | +25 | -0 |
| <code>unstructured/chunking/base.py</code> | +71 | -3 |
| <code>unstructured/chunking/dispatch.py</code> | +7 | -1 |
| <code>unstructured/common/html&#95;table.py</code> | +12 | -0 |
