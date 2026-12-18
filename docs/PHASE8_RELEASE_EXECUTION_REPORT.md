# SecureFLResearch — Phase 8: Controlled Release Execution Report

**Execution date:** 2026-12-08  
**Release identity:** SecureFLResearch v0.3.0  
**Snapshot type:** new content-addressed research snapshot  
**Overall status:** RELEASE VERIFIED WITH LIMITATIONS

## 1. Release identity and locations

- **Human-readable release:** SecureFLResearch v0.3.0 — Protocol v2.0 Research Snapshot
- **Release snapshot ID:** `secureflresearch-0.3.0-protocol-v2-content-snapshot-2026-12-08`
- **Staging directory:** `C:\Users\samik\Downloads\SecureFLResearch-v0.3.0-release-20261208`
- **Release archive:** `C:\Users\samik\Downloads\SecureFLResearch-v0.3.0-content-snapshot-20261208.zip`
- **Checksum file:** `C:\Users\samik\Downloads\SecureFLResearch-v0.3.0-content-snapshot-20261208.sha256.txt`

This is a new content-addressed snapshot. It is not represented as an original Git release, an exact historical campaign source checkout, or a rerun of the Protocol-v2 campaign.

## 2. Preflight

### Project root

The audited project root was:

`C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release`

The project has no project-owned `.git` metadata. The enclosing user-home worktree is unrelated and unborn, so no project Git identity was assumed.

### Required documents

All Phase 1–7 required reports and primary documents were found:

- `docs/FINAL_RESEARCH_EVIDENCE_AUDIT.md`
- `docs/PHASE2_RELEASE_PROVENANCE_REPORT.md`
- `docs/PHASE3_STATISTICAL_RECONCILIATION.md`
- `docs/PHASE4_MANUSCRIPT_EVIDENCE_FREEZE.md`
- `docs/PHASE5_REPRODUCIBILITY_RELEASE_AUDIT.md`
- `docs/PHASE6_TARGETED_REMEDIATION_ASSESSMENT.md`
- `docs/PHASE7_RELEASE_PREPARATION_PLAN.md`
- `EXPERIMENTAL_PROTOCOL.md`
- `REPRODUCIBILITY_GUIDE.md`
- `RESULTS_ANALYSIS.md`
- `CHANGELOG.md`

### Disk and paths

- Free disk space: approximately 173.2 GB.
- Staging path did not exist before execution.
- Archive path did not exist before execution.
- Checksum path did not exist before execution.

## 3. Included and excluded inventory

### Included

The staging directory and archive include:

- Python source under `src/` and scripts under `scripts/`.
- Tests under `tests/`.
- Frontend source and dependency metadata; raw Node modules are excluded.
- Python project metadata and dependency lockfiles.
- `EXPERIMENTAL_PROTOCOL.md`, `REPRODUCIBILITY_GUIDE.md`, `RESULTS_ANALYSIS.md`, `CHANGELOG.md` and relevant historical documentation.
- All 314 files listed in `configs/protocol_v2/manifest.json`.
- Protocol-v2 run log and statistical/selection/pair/reproducibility analysis files.
- `results_v2/`: 180 run directories.
- `results_v2_pairs/`: 54 C1/C2 run directories plus `manifests/`.
- `results_v2_sensitivity/`: 78 run directories.
- `results_v2_repro/`: 2 repeated run directories.
- Protocol-v2 figures and relevant reports.
- Dataset identity documentation and `data/manifest.json`, with no raw or processed MNIST bytes.
- Phase 1–7 audit and release-preparation reports.
- New release metadata: `RELEASE_README.md`, `SOURCE_TREE_MANIFEST.json`, `SOURCE_TREE_SHA256.txt`, `ENVIRONMENT_MANIFEST.json`, `ARTIFACT_INDEX.json`, `VERIFICATION_REPORT.md`.

### Excluded

The staging and archive exclude:

- `.git` and Git object data.
- `.venv`, `venv`, `env` and virtual environments.
- `frontend/node_modules` and `frontend/dist`.
- caches and test/build output directories.
- `data/raw` and `data/processed`.
- secret, credential and local environment files.
- temporary and backup output directories from the supplied project inventory.
- arbitrary machine-local absolute paths and editor/IDE state.

## 4. Source-tree digest

The new source snapshot contains 710 selected source/document/config/test entries.

- **New source-tree digest:** `49d690ec7f7c2912f791ac9f9e1a8b70daa2086ff736f5a741df9188696340c9`
- **Source manifest SHA-256:** `9dca40709d65f3f7c78ded548e488afd256b8d03c3fcdef1ea1d78dd554cdf40`, as stored in `SOURCE_TREE_SHA256.txt`.
- **Historical campaign source revision hash:** `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba`.

### Source hashing procedure

- Relative POSIX paths sorted by UTF-8 byte sequence.
- CRLF and CR normalized to LF for text entries.
- SHA-256 computed on normalized text bytes.
- Aggregate entry serialization: `relative_path + NUL + per-file SHA-256 + LF`.
- Symlinks rejected and not followed.
- Manifest, release metadata and archive checksum were excluded from the source digest.
- The source manifest and source digest were independently reverified with zero missing entries and zero mismatched file hashes.

The historical campaign source hash and the new source-tree digest are separate identifiers.

## 5. Archive integrity

- **Archive SHA-256:** `8b6470c8641654021989627e5df2170b13fe61816c08c12fa60c4bbeddf59bb5`
- Archive entries: 2596.
- ZIP CRC check: passed; `testzip()` returned no bad entry.
- Required release metadata and required experiment artifacts were found in the archive listing.
- Archive file is deterministic in entry ordering and fixed timestamps as specified by the Phase 7 plan.

## 6. Environment

### Historical campaign environment

- OS: Windows 11.
- Python: 3.12.13.
- torch: 2.11.0+cu128.
- torchvision: 0.26.0+cu128.
- NumPy: 2.5.4.
- pandas: 3.1.2.
- SciPy: 1.18.1.
- scikit-learn: 1.9.1.
- PyYAML: 6.0.4.
- pytest: 9.2.0.
- CUDA 12.8 build context.
- GPU: NVIDIA GeForce RTX 5050 Laptop GPU.
- driver: 592.27.
- Node.js: 25.9.0.
- npm: 11.12.1.

These values are copied from historical release documentation. They were not observed again as campaign environment values.

### Newly observed environment

- OS: Windows 10 build 26300 per the Python platform report.
- Python: 3.11.9.
- pytest: 9.1.1.
- torch: 2.14.0+cpu.
- torchvision: 0.29.0+cpu.
- NumPy: 2.4.6.
- CUDA: unavailable.
- GPU: unavailable.
- Node.js: 24.8.0.
- npm: 11.6.0.

## 7. Python test evidence

Command:

```text
C:/Users/samik/AppData/Local/Programs/Python/Python311/python.exe -m pytest -q
```

Outcome:

- Exit status: 0.
- Passed: 370.
- Failed: 0.
- Skipped: 0.
- Warnings: 2 FastAPI/Starlette deprecation warnings.
- Runtime: 84.89 seconds.

This is a newly reproduced test result using Python 3.11 and CPU torch. It is not a reproduction of the historical Python 3.12/CUDA campaign environment.

## 8. Frontend build evidence

Command attempted:

```text
npm run build
```

Outcome:

- **BLOCKED**.
- `frontend/node_modules` was absent.
- No build process was started.
- No build output directory was created.
- No dependency install or update was performed.

## 9. Artifact integrity

### Configuration manifest

- 314 configuration entries.
- 0 missing files.
- 0 SHA-256 mismatches.

### Run log

- 287 work-item rows.
- 287 completed.
- 0 failed.
- 27 pair-kind rows.
- 260 run-kind rows.
- 285 unique item IDs.

The 285 unique IDs are explained by two reproducibility repeats.

### Result directories

- `results_v2/`: 180 directories.
- `results_v2_pairs/`: 54 C1/C2 run directories plus a `manifests/` directory.
- `results_v2_sensitivity/`: 78 directories.
- `results_v2_repro/`: 2 directories.

### Core result artifacts

The release staging includes the required summary, metrics, diagnostics, status and configuration files in the existing protocol-v2 run roots.

### Dataset identity

- `data/manifest.json` is included.
- Raw and processed MNIST files are excluded.
- Dataset artifact redistribution is not claimed.

### Source manifest verification

- 710 source entries.
- 0 missing source entries.
- 0 source hash mismatches.
- Source aggregate matched independently recalculated digest.

### Archive verification

- Archive entries: 2596.
- ZIP CRC: passed.
- Raw archive SHA-256: `8b6470c8641654021989627e5df2170b13fe61816c08c12fa60c4bbeddf59bb5`.

## 10. Provenance limitations

- Original project Git provenance was not recovered.
- No release branch, commit or remote is claimed.
- The historical campaign source revision `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba` is present in run summaries and should be read from those exact run artifacts.
- The historical campaign source hash mapping to a Git commit remains unresolved.
- The new source-tree digest and archive hash do not claim to reconstruct or match the historical campaign source snapshot.
- Protocol v2.0 and original experiment outputs were preserved and not rerun or regenerated.
- C2 downstream accuracy was not measured.
- Cross-platform or cross-GPU reproducibility is not claimed.
- No license file was supplied or invented.
- `FINAL_RESEARCH_PAPER.md` and `FINAL_TEST_REPORT.md` remain absent from the source project and are disclosed as missing in the release documentation.

## 11. Deviations from Phase 7

- No raw MNIST dataset bytes were packaged.
- The frontend build remained blocked because dependencies were absent.
- No campaign source/Git mapping was found.
- Source manifest scope includes 710 source/document/config/test entries rather than an archive-wide artifact digest.
- Historical backup directories were excluded rather than included; they were not needed for the content-addressed research evidence release.
- The 54 C1/C2 run directories are accompanied by a separate `manifests/` directory, so directory counting was reported exactly rather than calling every directory a run.

## 12. Remaining blockers

- Frontend build remains blocked until dependencies are approved and installed.
- Campaign-environment exact numerical reruns remain blocked by unavailable GPU/CUDA/Python 3.12 campaign environment.
- Historical source-to-Git mapping remains unresolved.
- Missing `FINAL_RESEARCH_PAPER.md` and `FINAL_TEST_REPORT.md` remain release documentation gaps.
- License status remains unspecified unless the releasing party supplies it.

## 13. Files created

### Project report

- `docs/PHASE8_RELEASE_EXECUTION_REPORT.md`

### External staging and release outputs

- `C:\Users\samik\Downloads\SecureFLResearch-v0.3.0-release-20261208`
- `C:\Users\samik\Downloads\SecureFLResearch-v0.3.0-content-snapshot-20261208.zip`
- `C:\Users\samik\Downloads\SecureFLResearch-v0.3.0-content-snapshot-20261208.sha256.txt`

## 14. Files modified

No original project source, protocol, configuration, result, manifest, figure or historical report was modified. The only project file created for Phase 8 is `docs/PHASE8_RELEASE_EXECUTION_REPORT.md`.
