# reflex-dev/reflex #7891: fix: resolve relative alembic script&#95;location before matching frames

- **Status:** merged 2026-12-11 by @FarhanAliRaza
- **Pull request:** https://github.com/reflex-dev/reflex/pull/7891
- **Issue:** https://github.com/reflex-dev/reflex/issues/7856
- **Size:** +105 / -19 in 3 files, 2 commit(s)

## Problem

With a relative `script_location` in `alembic.ini`, a failing hand-edited `env.py` was logged with a full traceback instead of the one-line `reflex db init` hint.

## Fix

Resolved the script directory and traceback file paths in `_raised_in_env_py()` before comparing them.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`a29c76dd`](https://github.com/reflex-dev/reflex/pull/7891/commits/a29c76dda29fd9e7cf8810d14b91b25954dfef99) | 2026-11-13 | MaiAditya | fix: resolve relative alembic script&#95;location before matching frames |
| [`f32f4360`](https://github.com/reflex-dev/reflex/pull/7891/commits/f32f4360b32a81ac9e2fe9f5aafdab5d830af7d3) | 2026-12-11 | FarhanAliRaza | Keep the hint for an env.py symlinked out of the script directory |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>news/+alembic-relative-script-location.bugfix.md</code> | +1 | -0 |
| <code>reflex/utils/migrations.py</code> | +6 | -1 |
| <code>tests/units/utils/test&#95;migrations.py</code> | +98 | -18 |
