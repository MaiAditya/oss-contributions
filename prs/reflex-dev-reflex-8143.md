# reflex-dev/reflex #8143: fix: return falsy values from ObjectVar.get like dict.get

- **Status:** in review (opened 2026-12-06)
- **Pull request:** https://github.com/reflex-dev/reflex/pull/8143
- **Issue:** https://github.com/reflex-dev/reflex/issues/8142
- **Size:** +60 / -12 in 3 files, 2 commit(s)

## Problem

`ObjectVar.get` returned the default when a key held a falsy value such as `0`, `""`, `False`, `[]` or `{}`.

## Fix

Rendered `.get` with nullish coalescing so stored falsy values are returned and only missing or null values fall back.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`422a92a9`](https://github.com/reflex-dev/reflex/pull/8143/commits/422a92a98ca9c0d29589e4f138b37ab789a6fb22) | 2026-12-06 | MaiAditya | fix: return falsy values from ObjectVar.get like dict.get |
| [`90095a7d`](https://github.com/reflex-dev/reflex/pull/8143/commits/90095a7d40b9d61c69dc05dd032ac72b8f7be26d) | 2026-12-18 | masenf | Merge branch 'main' into fix/object-var-get-falsy-values |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>packages/reflex-base/news/+object-var-get-falsy-values.bugfix.md</code> | +1 | -0 |
| <code>packages/reflex-base/src/reflex&#95;base/vars/object.py</code> | +22 | -12 |
| <code>tests/units/test&#95;var.py</code> | +37 | -0 |
