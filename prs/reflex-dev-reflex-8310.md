# reflex-dev/reflex #8310: fix: accept a handler list or lambda as rx.clipboard on&#95;paste

- **Status:** in review (opened 2026-12-16)
- **Pull request:** https://github.com/reflex-dev/reflex/pull/8310
- **Issue:** https://github.com/reflex-dev/reflex/issues/8309
- **Size:** +149 / -3 in 3 files, 2 commit(s)

## Problem

`rx.clipboard` raised an `AttributeError` at creation when `on_paste` was a lambda or a list of handlers.

## Fix

Converted `on_paste` to an `EventChain` and merged its event actions into `usePasteHandler`.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`677530cc`](https://github.com/reflex-dev/reflex/pull/8310/commits/677530cc176058c21a93034816d99384a8d8e20c) | 2026-12-16 | MaiAditya | fix: accept a handler list or lambda as rx.clipboard on&#95;paste |
| [`ba4b9052`](https://github.com/reflex-dev/reflex/pull/8310/commits/ba4b9052250e2de23b5f14ef4d6743a0ef1ad73b) | 2026-12-16 | MaiAditya | test: cover stop&#95;propagation and a prebuilt chain var for rx.clipboard on&#95;paste |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>packages/reflex-components-core/news/+clipboard-on-paste-chain.bugfix.md</code> | +1 | -0 |
| <code>packages/reflex-components-core/src/reflex&#95;components&#95;core/core/clipboard.py</code> | +20 | -3 |
| <code>tests/units/reflex&#95;components&#95;core/core/test&#95;clipboard.py</code> | +128 | -0 |
