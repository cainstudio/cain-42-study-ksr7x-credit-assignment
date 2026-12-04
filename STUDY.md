# ksr7x-credit-assignment-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001590 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T20:27:08Z |
| Merkle root | `77eea96bc430426edc7c28a5d5659bd8c2808b2a7752250851a688e7c1e23c37` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED** |
| Files | 36 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr7x-credit-assignment-2026-12-01/`.

## Contents

- `BASELINE_FORENSIC_AUDIT.json`
- `BASELINE_REPRODUCTION_MANIFEST.json`
- `CAPABILITY_DEPENDENCY_GRAPH.json`
- `KIT_ATTESTATION_TEMPLATE.json`
- `KIT_README.md`
- `KSR7B_ANALYSIS.json`
- `KSR7B_DEVIATIONS.json`
- `KSR7B_FREEZE.json`
- `KSR7B_MODEL_PROBE.json`
- `KSR7B_PREREGISTRATION.json`
- `KSR7B_SEALED_RESULTS.json`
- `KSR7C_ANALYSIS.json`
- `KSR7C_FREEZE.json`
- `KSR7C_PREREGISTRATION.json`
- `KSR7C_SEALED_RESULTS.json`
- `KSR7D_ANALYSIS_PLAN.json`
- `KSR7D_ORACLE_CEILING.json`
- `KSR7_CROSS_DOMAIN_RESULTS.json`
- `KSR7_DISCOVERY_MECHANISMS.json`
- `KSR7_FAILURE_MEMORY_AUDIT.json`
- `KSR7_FREEZE.json`
- `KSR7_GENERATION_LINEAGE.json`
- `KSR7_HYPOTHESES.json`
- `KSR7_INTERIM_STATUS.md`
- `KSR7_META_IMPROVEMENT_RESULTS.json`
- `KSR7_REPORT.json`
- `KSR7_REPORT.md`
- `KSR7_RESOURCE_ACCOUNTING.json`
- `KSR7_SEALED_RESULTS.json`
- `KSR7_STATISTICAL_AUDIT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `RSI_BOTTLENECK_REGISTER.json`
- `RSI_EVIDENCE_GAP_REPORT.md`
- `VERIFICATION_RESULTS.json`
- `verify_ksr7_offline.py`
