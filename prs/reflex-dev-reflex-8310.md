# reflex-dev/reflex #8310: fix: accept a handler list or lambda as rx.clipboard on&#95;paste

- **Status:** in review (opened 2026-12-16)
- **Pull request:** https://github.com/reflex-dev/reflex/pull/8310
- **Issue:** https://github.com/reflex-dev/reflex/issues/8309
- **Size:** +235 / -7 in 3 files, 7 commit(s)

## Problem

`rx.clipboard` raised an `AttributeError` at creation when `on_paste` was a lambda or a list of handlers.

## Fix

Converted `on_paste` to an `EventChain` and merged its event actions into `usePasteHandler`.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`677530cc`](https://github.com/reflex-dev/reflex/pull/8310/commits/677530cc176058c21a93034816d99384a8d8e20c) | 2026-12-16 | MaiAditya | fix: accept a handler list or lambda as rx.clipboard on&#95;paste |
| [`ba4b9052`](https://github.com/reflex-dev/reflex/pull/8310/commits/ba4b9052250e2de23b5f14ef4d6743a0ef1ad73b) | 2026-12-16 | MaiAditya | test: cover stop&#95;propagation and a prebuilt chain var for rx.clipboard on&#95;paste |
| [`05c1bf89`](https://github.com/reflex-dev/reflex/pull/8310/commits/05c1bf890594bb25b7fd94d4c25e830babc125bc) | 2026-12-18 | FarhanAliRaza | Merge main to pick up the GCP dry-run test stabilization |
| [`97ccca1a`](https://github.com/reflex-dev/reflex/pull/8310/commits/97ccca1a6425ee504e3e0666cc1553363bcf1a79) | 2026-12-18 | FarhanAliRaza | Test clipboard hooks without paste handlers |
| [`bf662ff9`](https://github.com/reflex-dev/reflex/pull/8310/commits/bf662ff9b2dcc4393889f9ba36e6760b69c6dfa0) | 2026-12-18 | FarhanAliRaza | Reuse the normalized paste chain and skip absent handlers |
| [`bae0cc7f`](https://github.com/reflex-dev/reflex/pull/8310/commits/bae0cc7fcd3fecbf41f134ad3cf5707bf0e3e668) | 2026-12-21 | FarhanAliRaza | Preserve native paste actions requested by any handler |
| [`77f4372c`](https://github.com/reflex-dev/reflex/pull/8310/commits/77f4372ca1a0409fd39da1d7fa0c42aa4a403e06) | 2026-12-21 | MaiAditya | test: cover mixed native paste actions and chain-level overrides for rx.clipboard |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>packages/reflex-components-core/news/+clipboard-on-paste-chain.bugfix.md</code> | +1 | -0 |
| <code>packages/reflex-components-core/src/reflex&#95;components&#95;core/core/clipboard.py</code> | +24 | -7 |
| <code>tests/units/reflex&#95;components&#95;core/core/test&#95;clipboard.py</code> | +210 | -0 |
