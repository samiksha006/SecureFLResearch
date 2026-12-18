# SecureFLResearch — Phase 5: Reproducibility and Release Readiness Audit

**Audit date:** 2026-12-08  
**Scope:** Protocol v2.0 source, environment, tests, frontend, artifacts and release readiness  
**Change mode:** Controlled read-only audit

## 1. Executive summary

- **Original Git provenance recovered:** No.
- **Recorded source snapshot hash verified:** No. The run-level source hash `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba` is not matched to a preserved source snapshot or verified Git object in the available copy.
- **Environment reconstruction:** BLOCKED/PARTIAL. A protocol-v2 lock file exists, but the available Python/Node environments do not match the recorded campaign environment and critical packages are absent.
- **Test suite:** BLOCKED. Neither the system Python nor the available project `.venv` has pytest. No tests passed, failed or skipped in this audit.
- **Frontend build:** BLOCKED. `frontend/node_modules` is absent and no build was run.
- **Artifact completeness:** READY WITH LIMITATIONS. Core configs, run summaries, metrics, diagnostics, pair records, statistical CSVs, manifests and figures are present, although release identity and some named reports remain missing.
- **Overall release readiness:** NOT READY.

## 2. Source provenance

### Git discovery

No SecureFLResearch-owned Git repository was found.

The only relevant repository metadata found by recursive search was:

- `C:\Users\samik\.git` — enclosing, unrelated worktree on unborn `master` with no HEAD or remote section.
- `C:\Users\samik\CrisisMesh-Server\.git` — unrelated project.

No `.git` directory exists inside:

- `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release`
- `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release`

No branch, commit, remote, baseline ancestor or release ref can be established.

### Candidate source comparison

The available source tree is the only SecureFLResearch-named copy found. It cannot be compared against an original checkout by Git because no source commit object database or release checkout is available.

The supplied directory is consistent with an extracted/released source snapshot, but extraction origin is not independently proven.

### Source snapshot hash

Protocol-v2 run summaries record:

- `source_revision_sha256 = 6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba`
- `source_manifest_sha256 = 5354e2b4e9dadd82be3f3aecacd75c8e12f3bb568c1f39e452c06967ea0fc3f9`.

No archive copy of the manifest hashing to `5354e2b4…` was found. The implementation maps `source_revision_sha256` to the source-manifest aggregate, not to a Git SHA.

The current source manifest is:

- Aggregate `fee9fd5c9cbaf317fde8db85347697d3129454c0ae619c02b05e0b72b2a6d5be`.
- Manifest SHA-256 `5d5fb03482acf9b4be4d0322fc9d2c1ae201714fee2cf88aa37292a5e1169b6a` is the current byte hash recorded in read-only verification.
- 547 entries in the manifest snapshot.

A read-only source-manifest verification after the audit reports were created reported no missing or changed listed files, but it found the new audit report as an unexpected source file. This is because the manifest predates the audit reports and is not a campaign rerun artifact.

The run source hash `6b0ab0...` does not match the current source aggregate `fee9fd5...`, and no exact historical source snapshot establishes a direct mapping.

### Defensible release strategy

Because original Git identity is unavailable, a source-snapshot release should:

1. Freeze the complete source tree and compute a documented aggregate manifest.
2. Publish the exact source manifest, dataset manifest, lock files, configs, run summaries and tool/script versions.
3. Preserve the 2026-12-06 campaign snapshot and historical provenance records without rewriting them.
4. Clearly label the release as a content snapshot, not as a Git-derived bit-identical release checkout.
5. State that a 6b0ab0… to Git-commit mapping is unavailable until an original Git object database or explicit archive manifest is provided.

## 3. Environment reconstruction

### 3.1 Recorded campaign environment

The reproducibility guide records:

| Component | Recorded value |
|---|---|
| OS | Windows 11 |
| Python | 3.12.13 |
| torch | 2.11.0+cu128 |
| torchvision | 0.26.0+cu128 |
| GPU | NVIDIA GeForce RTX 5050 Laptop GPU |
| GPU driver | 592.27 |
| CUDA build | 12.8 |
| Node.js | 25.9.0 |
| npm | 11.12.1 |
| NumPy | 2.5.4 |
| pandas | 3.1.2 |
| scipy | 1.18.1 |
| scikit-learn | 1.9.1 |
| PyYAML | 6.0.4 |
| pytest | 9.2.0 |

The frozen package list is `requirements.lock.protocol_v2.txt`.

### 3.2 Available environment

| Detail | Available result | Recorded result | Classification |
|---|---|---|---|
| System Python | 3.13.0 | 3.12.13 | PARTIALLY VERIFIED / mismatch |
| pytest | Missing in system and available project/parent `.venv` | 9.2.0 lock | MISSING |
| torch | Missing | 2.11.0+cu128 | MISSING |
| torchvision | Missing | 0.26.0+cu128 | MISSING |
| CUDA runtime | Not available from torch; `nvidia-smi` unavailable | CUDA 12.8 | UNVERIFIED |
| GPU model | Not locally verified | RTX 5050 Laptop GPU | UNVERIFIED |
| GPU driver | Not locally verified | 592.27 | UNVERIFIED |
| NumPy | 2.1.3 system | 2.5.4 lock | UNVERIFIED/mismatch |
| pandas | 2.2.3 system | 3.1.2 lock | UNVERIFIED/mismatch |
| SciPy | 1.17.0 system | 1.18.1 lock | UNVERIFIED/mismatch |
| scikit-learn | 1.8.0 system | 1.9.1 lock | UNVERIFIED/mismatch |
| PyYAML | 6.0.3 system | 6.0.4 lock | UNVERIFIED/mismatch |
| FastAPI | 0.136.0 system | 0.165.2 lock | UNVERIFIED/mismatch |
| httpx | 0.28.1 system | 0.29.0 lock | UNVERIFIED/mismatch |
| matplotlib | 3.9.2 system | 3.11.2 lock | UNVERIFIED/mismatch |
| Node.js | 24.8.0 | 25.9.0 | PARTIALLY VERIFIED/mismatch |
| npm | 11.6.0 | 11.12.1 | PARTIALLY VERIFIED/mismatch |
| Protocol lock file | Present | Protocol lock present | VERIFIED |
| Frontend lock file | Present | Exact package pins present | VERIFIED |
| pyproject package constraints | Present | Baseline constraints | VERIFIED |

The lock files provide a declared reconstruction target, not proof that the available machine can execute it. No dependency installation or environment modification was performed.

## 4. Test verification

### Commands attempted

1. System Python:

`C:/Users/samik/AppData/Local/Programs/Python/Python313/python.exe -m pytest -q`

Result: `No module named pytest`, exit status 1.

2. Available parent project `.venv`:

`C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\.venv\Scripts\python.exe -m pytest --version`

Result: `No module named pytest`, exit status 1.

The parent `.venv` contained only `pip==24.2` among the inspected package inventory.

### Test result

| Field | Result |
|---|---|
| Test command | `python -m pytest -q` |
| Interpreter | Python 3.13.0 system and available `.venv` |
| pytest | Missing; no version |
| Passed | 0 |
| Failed | 0 |
| Skipped | 0 |
| Warnings | 0 executed |
| Exit status | 1 due to missing pytest |
| Status | BLOCKED |

Historical test reports are not counted as current test execution evidence.

## 5. Frontend build verification

- Node.js: 24.8.0.
- npm: 11.6.0.
- Package lock: `frontend/package-lock.json` present, lockfileVersion 3.
- Frontend dependencies: `frontend/node_modules` absent.
- Build command: `npm run build` (also defined as `tsc -b && vite build`).
- Attempt result: `BLOCKED: frontend/node_modules absent`.
- Exit status: no build process was started; block status 0 at wrapper level.
- Generated output directory: none in this audit.
- Warnings/errors: none because compilation was not started.

No `npm install`, `npm ci` or `npm update` was performed.

## 6. Artifact and release structure

### Artifact index

| Major component | Path | Purpose/status |
|---|---|---|
| Frozen protocol | `EXPERIMENTAL_PROTOCOL.md` | 55k/5k/10k split and fixed 12-comparison design; present |
| Protocol config manifest | `configs/protocol_v2/manifest.json` | 314 listed configs with SHA-256 entries; present |
| Protocol configs | `configs/protocol_v2/` | main IID, non-IID, pairs, sensitivity and repro configs; present |
| Run log | `reports/protocol_v2/run_log.csv` | 287 work-item rows; present |
| Cell results | `reports/protocol_v2/cell_summary.csv` | 59 experiment summary rows; present |
| Confirmatory statistics | `reports/protocol_v2/confirmatory_tests.csv` | 12 comparison rows; present |
| Paired pair summaries | `reports/protocol_v2/pairs_summary.csv` | 27 pair rows; present |
| Reproducibility summary | `reports/protocol_v2/reproducibility_check.csv` | Two repeated configurations; present |
| Source manifest | `reports/SOURCE_REVISION_MANIFEST.json` | 547 entries and aggregate fingerprint; present |
| Dataset manifest | `data/manifest.json` | MNIST raw/gz artifact inventory; present |
| Run summaries | `results_v2/` | 180 run directories; core files present |
| Pair run directories | `results_v2_pairs/` | 54 C1/C2 run directories and 27 pair manifests; present |
| Sensitivity runs | `results_v2_sensitivity/` | 78 run directories; present |
| Reproducibility runs | `results_v2_repro/` | 2 repeated run directories; present |
| Round metrics | Each run `metrics.csv` | Per-round final metrics; present where core run dirs exist |
| Round diagnostics | Each run `round_diagnostics.jsonl` | Selection, norms, hashes and round outcomes; present |
| Figures | `reports/figures/protocol_v2/` | 21 PNG/PDF files/directories; present |
| Statistical figures/tables | `reports/protocol_v2/` | 59 CSV/JSON summary files and analysis artifacts; present |
| Reproducibility guide | `REPRODUCIBILITY_GUIDE.md` | Setup and reproduction levels; present |
| Phase 1 audit | `docs/FINAL_RESEARCH_EVIDENCE_AUDIT.md` | First independent evidence audit; present |
| Phase 2 report | `docs/PHASE2_RELEASE_PROVENANCE_REPORT.md` | Git and source provenance investigation; present |
| Phase 3 report | `docs/PHASE3_STATISTICAL_RECONCILIATION.md` | Statistical reconciliation; present |
| Phase 4 report | `docs/PHASE4_MANUSCRIPT_EVIDENCE_FREEZE.md` | Claim and manuscript freeze; present |
| Missing final report | `FINAL_TEST_REPORT.md` | Referenced but absent |
| Missing paper | `FINAL_RESEARCH_PAPER.md` | Referenced but absent |

### Integrity observations

- Configuration manifest: 314 entries, with actual file-byte matches verified in the earlier audit.
- Main run root: 180 directories.
- Pair root: 54 run directories plus a `manifests/` directory.
- Sensitivity root: 78 directories.
- Repro root: 2 directories.
- Total actual protocol run directories: 314.
- Core run artifacts were complete in the earlier audit.
- Two run-log IDs are deliberately repeated for reproducibility runs: 287 work-item rows and 285 unique IDs.
- All 314 manifest entries correspond to 314 run work items in the protocol inventory.

## 7. Reproducibility classification

| Area | Classification | Evidence |
|---|---|---|
| Configuration reproducibility | VERIFIED WITH LIMITATIONS | 314 configs exist and manifest SHA-256 values match actual bytes. Git context is not available to prove config provenance to a commit. |
| Data identity reproducibility | VERIFIED WITH LIMITATIONS | Dataset manifest and artifact inventory exist; acquisition URL is incomplete and raw files are absent from the snapshot. |
| Source reproducibility | UNVERIFIED | Run source hash differs from current aggregate and no run-time manifest or Git commit mapping is preserved. |
| Numerical reproducibility | VERIFIED WITH LIMITATIONS | Raw summaries independently reproduce cell values and Phase 3 matches confirmatory statistics. |
| Same-environment bitwise reproducibility | VERIFIED WITH LIMITATIONS | Two reruns show identical round hashes and metrics excluding timing in `reproducibility_check.csv`; both on the recorded one-GPU campaign environment. |
| Cross-environment reproducibility | UNVERIFIED | No independent platform, GPU or driver rerun is available. |
| Statistical-analysis reproducibility | VERIFIED | 12 exact permutation tests, Holm values, paired t intervals, Cohen dz and bootstrap settings/intervals were independently reconciled. |

## 8. Release-readiness assessment

| Area | Status | Basis |
|---|---|---|
| Source identity | BLOCKED | No original Git checkout, branch, HEAD or release commit. |
| Dependency reproducibility | NOT READY | Exact protocol lock exists, but current environment lacks key packages and mismatches Python/Node/tool versions. |
| Experiment reproducibility | READY WITH LIMITATIONS | Config and run artifacts are complete, but source checkout and exact environment are not reconstructed. |
| Statistical reproducibility | READY | Raw values and Phase 3 independent recalculation agree. |
| Test verification | BLOCKED | pytest unavailable in all inspected approved/current environments. |
| Frontend build verification | BLOCKED | node_modules absent and no build dependencies were installed. |
| Artifact completeness | READY WITH LIMITATIONS | Core experiment artifacts are complete; exact final test/paper documents are missing. |
| Documentation completeness | NOT READY | Audit and frozen evidence documents exist, but named release test report/paper are absent. |
| Overall release readiness | NOT READY | The evidence campaign is substantial, but source identity, package reconstruction, tests and named release documents prevent final research release. |

## 9. Discrepancy register

| ID | Severity | Description | Status |
|---|---|---|---|
| R-01 | Critical | Original SecureFLResearch Git checkout and release commit unavailable | UNRESOLVED |
| R-02 | High | Run source hash cannot be linked to a preserved source snapshot or Git commit | UNRESOLVED |
| R-03 | High | Exact Protocol-v2 environment cannot be reconstructed in the available machine | BLOCKED |
| R-04 | High | `FINAL_TEST_REPORT.md` absent | UNRESOLVED |
| R-05 | High | `FINAL_RESEARCH_PAPER.md` absent | UNRESOLVED |
| R-06 | Medium | pytest missing; test suite not executed | BLOCKED |
| R-07 | Medium | frontend dependencies absent; build not executed | BLOCKED |
| R-08 | Medium | only two same-environment reproducibility reruns | VERIFIED WITH LIMITATIONS |
| R-09 | Low | Node/npm versions differ from recorded campaign environment | MISSING/UNVERIFIED |

## 10. Change-control confirmation

- Protocol v2.0 was not modified.
- Research source code was not modified.
- Experiment configurations were not modified.
- No experiment was rerun.
- No result artifact was regenerated or overwritten.
- No dependencies were installed or updated.
- No Git commit or push was performed.
- No existing audit report was overwritten.
- No original statistical evidence was modified.
- Only `docs/PHASE5_REPRODUCIBILITY_RELEASE_AUDIT.md` was created for this phase.

**Phase 5 report path:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release\docs\PHASE5_REPRODUCIBILITY_RELEASE_AUDIT.md`
