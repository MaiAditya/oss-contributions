# docling-project/docling #5297: fix(jats): keep attributions, speakers and statement labels

- **Status:** in review (opened 2026-11-11)
- **Pull request:** https://github.com/docling-project/docling/pull/5297
- **Issue:** https://github.com/docling-project/docling/issues/5296
- **Size:** +73 / -1 in 2 files, 2 commit(s)

## Problem

Quote attributions, speech speakers and statement labels and titles were dropped when converting JATS articles.

## Fix

Kept `<attrib>`, `<speaker>` and statement labels and titles as text items.

## Commits

| Commit | Date | Author | Message |
|---|---|---|---|
| [`ff83f897`](https://github.com/docling-project/docling/pull/5297/commits/ff83f8973d896467cbf11b1a7a04435b09494eb7) | 2026-11-11 | MaiAditya | fix(jats): keep attributions, speakers and statement labels |
| [`5083e0c3`](https://github.com/docling-project/docling/pull/5297/commits/5083e0c337ecfcb175174627bafb7e926102e9f0) | 2026-12-21 | MaiAditya | fix(jats): keep reading order for blocks inside a paragraph |

## Files changed

| File | Added | Removed |
|---|---|---|
| <code>docling/backend/xml/jats&#95;backend.py</code> | +10 | -1 |
| <code>tests/test&#95;backend&#95;jats.py</code> | +63 | -0 |
