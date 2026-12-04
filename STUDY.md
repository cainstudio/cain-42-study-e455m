# e455m-derivational-repair-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Recover the job, not the action: derivational self-repair and its proved boundary.

| | |
|---|---|
| OMEGA seal | OMEGA-000000723 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T12:43:53Z |
| Merkle root | `8f3c318d2779943fc0969e5aed2410f6c31913dd0d6340cc76bfe32908efdee3` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **DERIVATIONAL_SELF_REPAIR_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e455m-derivational-repair-2026-11-27/`.

## Contents

- `E455M_ACCEPTANCE_REGISTRY.json`
- `E455M_DEVIATIONS.json`
- `E455M_EXTERNAL_REVIEW_STATUS.json`
- `E455M_FINAL_REPORT.md`
- `E455M_LIMITATIONS.md`
- `E455M_MANIFEST.json`
- `E455M_NEXT_PLAN.md`
- `E455M_OMEGA_SEAL.json`
- `E455M_PREREGISTRATION.json`
- `E455M_PREREGISTRATION_FREEZE.json`
- `E455M_PUBKEY.pem`
- `E455M_PUBLIC_SUMMARY.md`
- `E455M_RUN_REPORT.json`
- `E455M_SIGNED_BODY.json`
- `E455M_TAMPER_RESULTS.json`
- `E455M_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e455m_offline.py`
