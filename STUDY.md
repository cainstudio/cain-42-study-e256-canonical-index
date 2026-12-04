# e256-canonical-index-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000207 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T11:53:57Z |
| Merkle root | `6e7544126238defe47def5b8e2970776308ca3d54c29f573db9e937cc536abbd` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 12 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e256-canonical-index-2026-11-25/`.

## Contents

- `E256_CANONICAL_EVIDENCE_INDEX.json`
- `E256_FINAL_REPORT.md`
- `E256_LIMITATIONS.md`
- `E256_MANIFEST.json`
- `E256_NEXT_PLAN.md`
- `E256_ORGANISM_STATUS.md`
- `E256_REVIEWER_INVITATION.md`
- `E256_REVIEWER_REGISTRY.json`
- `E256_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_e256_offline.py`
