# STATUS · public edition ledger

Last updated: 2026-12-19.

Every row is either a fact someone can re-check, or a gap we have not closed. No aspirational rows.

## What exists

| Item | Where | Re-checkable how |
|---|---|---|
| Draft 00 of the spec | `spec/draft-zhao-uibc-evidence-chain-00.md` (17,114 B) | read it |
| Reference verifier | `zhaoxinghua09-cell/uibc-core`, PyPI `uibc-core` 0.5.0 | `pip install uibc-core` then `uibc verify <pkg>` |
| Online entry | `https://zhaoxinghua09-cell.github.io/uibc-core/` | open it |
| Organisation identity | `https://github.com/UIBC` | open it |

## Gaps, in the order they hurt

| Gap | Measured value | Why it matters |
|---|---|---|
| External verification nodes | **0** | Independence rests on two implementations by the same author |
| Third-party run receipts | **0** | No `RUNS.md` row is a real run yet |
| Published normative spec | **none** (draft-00 only) | Readers have nothing to conform *to* |
| Check count consistency | closed 2026-11-25: abstract and Section 5 both say 19; S19 added to the table | S19 had no sentence anywhere in the draft, so a reader could not have implemented it |
| S19 baseline | **open in the published reference verifier 0.5.0**; candidate fix on `UIBC/uibc-core` branch `fix/s19-high-water-accepted` (`6a5657cb`), not merged or released | A package whose outcome is `FAIL` still writes the high-water mark in 0.5.0; Section 7.6 forbids it. The candidate writes the marker only after all other terminal checks PASS and makes `freshness.record` refuse an unplaceable/regressing head (`tests/test_freshness.py` 18 passed). Until it is merged and released, this remains an open defect against the spec. |
| Root algorithm | provisional | Cannot be ratified while flagged provisional |
| Transparent log / witness | none | Timestamps prove time, not that a log accepted the bytes |

## Why this repository exists separately

The core repository carries implementation, tests and history. This one carries only what a reader needs in order to judge the format: the text, the status, the gaps. Small enough to read in one sitting, small enough to review line by line.

## Change log

- 2026-11-23: repository created; draft 00 published as-is, with the check-count drift recorded rather than silently fixed.
- 2026-12-19: STATUS refreshed. Recorded a candidate reference-verifier fix for the S19 baseline rule (branch `fix/s19-high-water-accepted`, commit `6a5657cb` on `UIBC/uibc-core`): high-water mark written only after all other terminal checks PASS; existing marker refuses an unplaceable/regressing head. Not merged, not in a release; draft 00/root algorithm/independent verification gaps are unchanged.
