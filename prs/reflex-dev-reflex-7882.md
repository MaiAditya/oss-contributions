# reflex-dev/reflex #7882: fix: reject page routes that match the same URLs

- **Status:** merged 2026-12-15 by @FarhanAliRaza
- **Pull request:** https://github.com/reflex-dev/reflex/pull/7882
- **Issue:** https://github.com/reflex-dev/reflex/issues/7833
- **Size:** +129 / -64 in 6 files, 5 commit(s)

## Problem

Routes like `/Foo` and `/foo` were both accepted although matching is case-insensitive, leaving one page unreachable with no warning.

## Fix

Made `add_page` raise `RouteValueError` for routes that match the same URLs, including plugin-contributed pages.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`2b54c97d`](https://github.com/reflex-dev/reflex/pull/7882/commits/2b54c97d4d24110782fa27ef35c4c4d68078aaf8) | 2026-11-13 | MaiAditya | fix: reject page routes that match the same URLs |
| [`656e9655`](https://github.com/reflex-dev/reflex/pull/7882/commits/656e96551fe97d97581409fd73d0f1a4a64dbf8c) | 2026-11-13 | MaiAditya | fix: keep the index route and literal keyword segments distinct |
| [`59ce017c`](https://github.com/reflex-dev/reflex/pull/7882/commits/59ce017c83c9e1c2e1b2183ec98a3c1283bfb765) | 2026-12-01 | MaiAditya | Document the route key invariant and pin keyword-spelled segments |
| [`5a424cca`](https://github.com/reflex-dev/reflex/pull/7882/commits/5a424cca09165886d266b767a42ec7f2a6ba01b4) | 2026-12-14 | FarhanAliRaza | fix(routes): probe app pages by their URL match key |
| [`4ed85537`](https://github.com/reflex-dev/reflex/pull/7882/commits/4ed85537749dff153ef504d8b5056518ff89538e) | 2026-12-14 | FarhanAliRaza | Reuse route conflict checks before page evaluation and drop the persistent route index |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>news/+route-case-collision.bugfix.md</code> | +1 | -0 |
| <code>reflex/app.py</code> | +48 | -48 |
| <code>reflex/compiler/compiler.py</code> | +1 | -1 |
| <code>tests/units/compiler/test&#95;compiler.py</code> | +27 | -11 |
| <code>tests/units/test&#95;app.py</code> | +42 | -0 |
| <code>tests/units/test&#95;route.py</code> | +10 | -4 |
