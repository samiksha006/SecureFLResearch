# SecureFLResearch — Phase 7: Controlled Research Release Preparation

**Planning date:** 2026-12-08  
**Scope:** Specification for a new content-addressed Protocol v2.0 research snapshot  
**Change mode:** Planning only; no archive, source change or result modification

## 1. Executive summary

A controlled release should be prepared as a **content-addressed research snapshot**, not as a reconstructed Git release. The recommended identity is:

- **Human-readable name:** `SecureFLResearch 0.3.0 — Protocol v2.0 Research Snapshot`
- **Release identifier:** `secureflresearch-0.3.0-protocol-v2-content-snapshot-2026-12-08`
- **Archive name, after content is frozen:** `secureflresearch-0.3.0-protocol-v2-content-snapshot-2026-12-08.zip`
- **Git tag/branch:** none claimed.
- **Commit identity:** none claimed.

The archive must carry two separate hashes:

1. **Campaign source revision hash:** `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba`, only as recorded in Protocol-v2 run summaries.
2. **New snapshot source-tree hash:** to be computed only after the newly packaged source scope is frozen.

No statement may imply that the second hash reconstructs or reproduces the first historical hash. A third hash, the SHA-256 of the final archive bytes, identifies the delivered package and is independent of both source identities.

## 2. Release identity separation

| Identity | Meaning | Available status |
|---|---|---|
| Original Protocol-v2 campaign | Historical 287-work-item campaign, 314 run directories and source/config/dataset records | Preserved in this snapshot |
| Campaign source snapshot | Source content recorded by run summaries as `6b0ab0…6d9eba` | Recorded, but not mapped to a preserved Git checkout or source archive |
| Newly packaged source snapshot | A separately declared source scope for this new release package | Not created yet |
| Release metadata | New package name, archive hash, manifest, environment inventory and verification report | Not created yet |

The release metadata must distinguish “historical campaign source” from “new packaged source” in every README, manifest and release note.

## 3. Proposed release contents

### 3.1 Included source and executable content

| Area | Proposed path | Purpose |
|---|---|---|
| Python package | `src/securefl/` | Research simulator, provenance, API and statistical support code |
| Python entry scripts | `scripts/` | Protocol generation/run/analysis and manifest utilities |
| Tests | `tests/` | Unit and integration/API/analysis test suite |
| Frontend | `frontend/src/`, `frontend/package.json`, `frontend/package-lock.json`, `frontend/vite.config.ts`, `frontend/tsconfig.json`, `frontend/index.html` | Dashboard source and exact frontend dependency metadata |
| Python project metadata | `pyproject.toml`, `requirements.txt`, `requirements.lock.protocol_v2.txt` | Package constraints and Protocol-v2 pinned environment |
| Git context information | `.gitattributes`, no `.git` directory | Line-ending policy and no false Git checkout claim |

The baseline `requirements.lock.txt` is not Protocol-v2 campaign evidence. It may be included only as a clearly labeled historical/baseline lock and must not be presented as an accepted Protocol-v2 lock.

### 3.2 Frozen protocol and configuration evidence

Include:

- `EXPERIMENTAL_PROTOCOL.md`
- `configs/protocol_v2/` — all 314 generated configuration files
- `configs/protocol_v2/manifest.json`
- `scripts/run_protocol_v2.py`
- `scripts/analyze_protocol_v2.py`
- `MULTI_KRUM_PARAMETER_DECISION.md`
- `CHANGELOG.md`
- `REPRODUCIBILITY_GUIDE.md`

### 3.3 Experiment artifacts

| Artifact | Proposed path | Count/status |
|---|---|---|
| 287-work-item log | `reports/protocol_v2/run_log.csv` | 287 rows |
| Main IID and summary cells | `reports/protocol_v2/cell_summary.csv` | Main Protocol-v2 summaries |
| 12 confirmatory tests | `reports/protocol_v2/confirmatory_tests.csv` | Preserve exactly |
| Per-round summaries | `reports/protocol_v2/rounds_long.csv` | Preserve exactly |
| Final run table | `reports/protocol_v2/runs_final.csv` | Preserve exactly |
| Pair summary | `reports/protocol_v2/pairs_summary.csv` | 27 pairs |
| Reproducibility summary | `reports/protocol_v2/reproducibility_check.csv` | 2 reruns |
| Krum selection summary | `reports/protocol_v2/selection_summary.csv`, `selection_per_round.csv`, `krum_identical_selection_check.csv` | Preserve |
| Main run directories | `results_v2/` | 180 directories, including core run files |
| C1/C2 runs and manifests | `results_v2_pairs/` | 54 C1/C2 runs plus 27 pair manifests |
| Sensitivity/non-IID runs | `results_v2_sensitivity/`, `results_v2/` E5 entries as applicable | 78 sensitivity directories; non-IID main roots preserved |
| Reproducibility runs | `results_v2_repro/` | 2 repeated runs |
| Figures | `reports/figures/protocol_v2/` | 21 files/directories in the current inventory |

Every run directory should retain:

- `config.json`
- `run_status.json`
- `summary.json`
- `metrics.csv`
- `round_diagnostics.jsonl`
- `counterfactual.jsonl` and pair metadata where applicable

### 3.4 Data identity and documentation

Include:

- `data/README.md`
- `data/manifest.json`
- `reports/final_verified_dataset_manifest.json`, if preserved as a historical evidence manifest
- Protocol dataset/split descriptions
- Dataset acquisition limitation disclosures
- No raw MNIST byte redistribution unless the releasing party has an explicit redistribution authorization and the project policy permits it

### 3.5 Results and audit documentation

Include:

- `RESULTS_ANALYSIS.md`
- `REPRODUCIBILITY_GUIDE.md`
- `PROJECT_COMPLETION_AUDIT.md`
- `PROJECT_COMPLETION_TRACKER.md`
- `API_DOCUMENTATION.md`
- all relevant historical reports retained for provenance
- Phase 1–7 audit reports:
  - `docs/FINAL_RESEARCH_EVIDENCE_AUDIT.md`
  - `docs/PHASE2_RELEASE_PROVENANCE_REPORT.md`
  - `docs/PHASE3_STATISTICAL_RECONCILIATION.md`
  - `docs/PHASE4_MANUSCRIPT_EVIDENCE_FREEZE.md`
  - `docs/PHASE5_REPRODUCIBILITY_RELEASE_AUDIT.md`
  - `docs/PHASE6_TARGETED_REMEDIATION_ASSESSMENT.md`
  - `docs/PHASE7_RELEASE_PREPARATION_PLAN.md`

The release should preserve the distinction between historical reports, current audit findings and new release metadata.

### 3.6 Release metadata to create later

At approved execution, add only an explicit set of release documents:

- `RELEASE_METADATA.json`
- `RELEASE_PROVENANCE.md`
- `ENVIRONMENT_MANIFEST.json` / `.txt`
- `ARTIFACT_INDEX.json` / `.csv`
- `SOURCE_TREE_SHA256.txt`
- `ARCHIVE_SHA256.txt`
- `VERIFICATION_REPORT.md`

No such release metadata should modify or reinterpret original campaign artifacts.

### 3.7 README and license

- A new or reconciled `README.md` should describe the content snapshot, historical campaign, missing Git provenance and missing exact final paper/test report where applicable.
- A `LICENSE` file should be included only if the releasing party explicitly provides or approves a license. No license must be invented.
- Third-party copyright attributions and existing bibliography licenses should not be assumed.

### 3.8 Exclusions

Exclude:

- `.git/`, `.gitignore` state, Git refs and object databases;
- `.venv/`, `venv/`, `env/` and all virtual environments;
- `frontend/node_modules/`;
- `frontend/dist/` and other build outputs unless separately declared and needed;
- `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`, `.mypy_cache/`, coverage directories and tool caches;
- temporary files, `.tmp`, editor backups and logs unrelated to the campaign;
- `.env`, `.env.*`, credential, key, token, private certificate and secret-named files;
- `data/raw/` and `data/processed/` unless redistribution and access are explicitly approved;
- machine-local absolute paths, editor state, IDE configuration and personal workspace configuration;
- generated scratch reports not identified by the release index;
- stale backup trees unless deliberately included as historical evidence, with a clear label.

## 4. Deterministic source-tree SHA-256 specification

### 4.1 Scope model

The source snapshot manifest must explicitly include:

- source/config/test/documentation files;
- frontend source and lockfiles;
- frozen protocol and release manifests;
- audit reports only if the release scope declares them source-document artifacts;
- a separate artifact manifest for generated experiment outputs and figures.

No result tree should be silently folded into the source-tree identity. Historical run artifacts belong to `ARTIFACT_INDEX` and/or a separate `HISTORICAL_ARTIFACT_MANIFEST`.

### 4.2 Relative path normalization

- Resolve the release root to an absolute local path only for traversal.
- Represent every manifest path relative to the release root using `/`, never `\`.
- Reject absolute paths, `..` components, empty paths and duplicate normalized paths.
- Apply Unicode normalization consistently to NFC before sorting and hashing.
- Sort paths lexicographically by UTF-8 byte sequence.

### 4.3 File selection

Use an allowlist for source eligibility:

- extensions: `.py`, `.pyi`, `.js`, `.jsx`, `.ts`, `.tsx`, `.css`, `.html`, `.json`, `.yaml`, `.yml`, `.toml`, `.cfg`, `.ini`, `.md`, `.txt`, `.ps1`, `.sh`, `.lock`, `.c`, `.h` only if present and intended;
- exact lockfiles and `.gitattributes` even if extension or basename is otherwise excluded;
- no arbitrary binary or generated file in the source manifest unless explicitly listed.

Apply exclusions before hashing.

### 4.4 Byte and line-ending treatment

For text files:

- read raw bytes;
- interpret CRLF (`0D0A`) and CR (`0D`) as LF (`0A`) only for the cross-platform source hash;
- compute SHA-256 on the normalized LF byte stream;
- identify the normalized line-ending mode in the manifest as `CRLF-and-CR-to-LF`.

For binary files in the source scope:

- hash raw bytes without line-ending conversion;
- include an explicit binary-classification field or extension allowlist.

The audit reports and Markdown files should be normalized as text. The implementation must record whether a file was text or binary, even if manifest entries remain compact.

### 4.5 Per-file and aggregate hashing

For each selected file:

`per_file_sha256 = SHA256(normalized_bytes)`

Manifest entry:

```text
path + NUL + per_file_sha256
```

Then compute the source aggregate over sorted entries:

`aggregate = SHA256(entry1 + 0A + entry2 + 0A + ... + entryN + 0A)`

The existing implementation also documents a path/NUL/hash/LF serialization. The release procedure must use one exact serialization and publish it. It must not alternate between raw and normalized aggregate definitions.

### 4.6 Symlinks

- Reject symlinks in the source scope.
- Record the rejected or discovered symlink path and target in an error report.
- Do not follow a symlink outside or inside the source root.
- This makes the manifest deterministic and prevents accidental host-path inclusion.

### 4.7 Excluded and generated files

Apply exclusion patterns first:

- directories: `.git`, `.venv`, `venv`, `env`, `node_modules`, `.pytest_cache`, `.ruff_cache`, `__pycache__`, `build`, `dist`, `coverage`, `target`;
- top-level `results*`, `backups*`, `outputs/`, `data/raw/`, `data/processed/` unless included separately;
- secret names and suffixes;
- editor and IDE directories;
- source-manifest and release-metadata self-files.

Generated experiment artifacts and figures are assigned to separate artifact manifests rather than source files.

### 4.8 Manifest self-exclusion

The source manifest must not include itself. It should also exclude:

- `SOURCE_TREE_MANIFEST.json`;
- `ARCHIVE_MANIFEST.json`;
- `ARCHIVE_SHA256.txt`;
- `RELEASE_METADATA.json`;
- any preexisting or newly generated verification output named in the manifest exclusion list.

Audit reports may be included in source scope only if they are copied without being regenerated during hash verification.

### 4.9 Archive procedure

The proposed archive procedure is:

- deterministic ZIP format;
- paths use `/` separators;
- sort entries by UTF-8 path;
- fixed timestamp for all entries, such as `1980-01-01 00:00:00`;
- permissions fixed to a deterministic value;
- no host absolute paths;
- no extra fields containing local usernames or machine IDs;
- ZIP entries emitted once, with no duplicate names;
- compression method fixed and recorded;
- final raw archive bytes hashed with SHA-256.

The archive hash is a package hash. It is not a source-tree hash and not a campaign-source hash.

## 5. Environment manifest

The release metadata should contain two sections.

### 5.1 Historically recorded campaign environment

- OS: Windows 11.
- Python: 3.12.13.
- torch/torchvision: 2.11.0+cu128 / 0.26.0+cu128.
- GPU: NVIDIA GeForce RTX 5050 Laptop GPU.
- driver: 592.27.
- CUDA: 12.8 build context.
- NumPy: 2.5.4.
- pandas: 3.1.2.
- SciPy: 1.18.1.
- scikit-learn: 1.9.1.
- PyYAML: 6.0.4.
- pytest: 9.2.0.
- Node.js/npm: 25.9.0 / 11.12.1.
- source evidence: `REPRODUCIBILITY_GUIDE.md` and `requirements.lock.protocol_v2.txt`.

These values describe the recorded campaign and must not be rewritten as observed preparation values.

### 5.2 Newly observed or unverified preparation environment

Record later:

- exact OS build and architecture;
- exact Python executable and version;
- virtual-environment type and location class;
- torch, torchvision, NumPy, pandas, SciPy, scikit-learn and pytest versions;
- CUDA runtime and availability;
- GPU model and driver;
- exact Node.js and npm versions;
- frontend package versions resolved from the lock;
- test command, exit status, pass/fail/skip/warning counts;
- frontend build command, exit status and `dist` inventory;
- timestamps and UTC timezone.

If an environment item is not observed, write `UNVERIFIED` or `MISSING`, never infer it.

## 6. Provenance disclosure for the release

Suggested text:

> This package is a content-addressed research snapshot of SecureFLResearch, not a reconstructed Git-tagged or Git-commit-derived release. Original SecureFLResearch Git provenance could not be recovered in the supplied evidence: no project-owned Git checkout, release branch or campaign commit was available. The Protocol-v2 run summaries record a campaign source revision hash of `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba` and a source-manifest hash used during those runs. The newly packaged source snapshot receives an independent source-tree hash under the procedure documented here. These two source hashes must not be conflated. Protocol-v2 outputs are preserved historical experimental evidence; packaging them does not rerun, regenerate or establish additional experimental evidence. The source snapshot should not be described as bit-identical to the original campaign checkout until a valid mapping is established.

The release README should prominently repeat this limitation rather than placing it only in a generic future-work section.

## 7. Later approved verification plan

### 7.1 Source-tree manifest verification

Steps:

1. Freeze the source scope.
2. Traverse with the declared exclusions and symlink policy.
3. Generate the source manifest.
4. Run independent verification twice, once using the implementation and once by an independent script.
5. Store the aggregate and manifest SHA-256 values.

Failure conditions:

- missing or changed file;
- unexpected eligible file;
- invalid path or duplicate path;
- symlink discovered;
- aggregate mismatch;
- result artifact accidentally included in source scope.

Expected output:

- valid=true;
- exact file count;
- exact aggregate hash;
- exact manifest hash.

### 7.2 Archive hash verification

Steps:

1. Build the deterministic ZIP package.
2. Hash the raw archive bytes twice.
3. Extract with a fresh directory and reverify every archive path and file SHA-256.
4. Rebuild the archive from the same source scope and compare raw archive SHA-256.

Failure conditions:

- duplicate ZIP entry;
- absolute or `..` path;
- host metadata in the archive;
- rebuild hash differs;
- archive extraction leaves local symlinks or unexpected files.

### 7.3 Configuration-manifest verification

Steps:

- verify all 314 `configs/protocol_v2/manifest.json` entries exist;
- compare actual file SHA-256 to manifest values;
- verify no extra or missing Protocol-v2 config is present;
- preserve the dated erratum for 312 versus 314 inventory.

Failure conditions:

- manifest mismatch;
- missing config;
- extra config without manifest entry;
- config modified after freeze.

### 7.4 Dataset-manifest verification

Steps:

- verify `data/manifest.json` structure and artifact inventory;
- compare raw/gz MNIST artifact bytes when those authorized files are included;
- verify validation split and partition documentation;
- disclose missing acquisition provenance rather than infer an acquisition URL.

Failure conditions:

- dataset byte mismatch;
- missing authorized dataset artifact;
- validation or partition hash mismatch;
- raw dataset included without redistributive authorization.

### 7.5 Test execution

Later approved execution should:

- use an isolated approved environment;
- record Python/pytest/core package versions;
- execute `python -m pytest -q`;
- retain exact pass/fail/skip/warning counts and exit status;
- not install or change dependencies in the verification step;

Failure conditions:

- missing pytest;
- dependency mismatch preventing collection;
- test failure or skip count not explained;
- source changed during testing;
- environment lock no longer reconstructable.

### 7.6 Frontend build

Later approved execution should:

- use the lock and exact package pins;
- run Node/npm version capture;
- run `npm ci` only if explicitly approved;
- run `npm run build`;
- record `frontend/dist` contents and size;
- not change the package lock or source.

Failure conditions:

- package lock change;
- Node/npm resolution differs beyond recorded values;
- missing node_modules with no approved install;
- build error or generated source modification;
- network dependency introduced where a reproducible lock was not sufficient.

### 7.7 Audit/report presence

Required files:

- all six Phase 1–6 reports;
- this Phase 7 plan;
- source/archive manifests;
- environment manifest;
- artifact index;
- provenance disclosure;

Failure conditions:

- audit report missing;
- report contradicted by a later exact verification result;
- report overwritten instead of versioned.

### 7.8 Artifact-count verification

Expected:

- 287 run-log work-item rows;
- 260 run-kind rows and 27 pair-kind rows;
- 285 unique run-item IDs, with two reproducibility repeat IDs;
- 314 physical run directories:
  - 180 in `results_v2/`;
  - 54 in `results_v2_pairs/`;
  - 78 in `results_v2_sensitivity/`;
  - 2 in `results_v2_repro/`;
- 27 pair summaries and 27 pair manifests;
- 12 confirmatory test rows;
- 120 main IID results, seeds 43–52;
- 60 non-IID runs, 54 fraction-sensitivity runs and 24 m-sensitivity runs;
- 314 config manifest entries.

Failure conditions:

- duplicate or missing run directory;
- missing core run files;
- run count silently excluded;
- pair manifest missing;
- summary/report count differs without a documented reason.

### 7.9 Manuscript claim cross-check

Cross-check each Phase 4 claim against raw summary or diagnostic artifacts before submission. A mismatch must fail the release manuscript checklist and trigger a discrepancy report without silently rewriting evidence.

## 8. Manuscript plan

### 8.1 Proposed title

**A Comparative Empirical Study of FedAvg, Krum, and Multi-Krum under Scaling, Sign-Flipping, and Label-Flipping Attacks in an MNIST Federation**

Avoid a title that claims security guarantees or novelty.

### 8.2 Section plan

| Section | Evidence required | Classification |
|---|---|---|
| Abstract | Fixed MNIST 10-client/10-round protocol, confirmatory accuracy findings, 11/12 Holm result, scope limitation | CONFIRMATORY plus explicit LIMITATION |
| Introduction | Research question and defensive-evaluation motivation; no novel defense claim | LIMITED |
| Related Work | Locally verified references only; no fabricated citations | LIMITED |
| Problem Formulation/Threat Model | 10 clients, f=2, 20% main malicious fraction, fixed attacks, honest server | CONFIRMATORY |
| Methodology | 55k/5k/10k split, MNISTCNN, SGD settings, paired streams and diagnostics | CONFIRMATORY |
| Experimental Protocol | E1–E4 confirmatory, E5–E7 exploratory, C1/C2 design, fixed seeds | CONFIRMATORY/EXPLORATORY |
| Results | Main IID table, scaling/sign/label findings, macro-F1 and targeted label-flip secondary result | CONFIRMATORY/LIMITED |
| Statistical Analysis | 12 exact sign-flip permutation tests, 276/1024 disputed p convention, Holm, dz, t and bootstrap | CONFIRMATORY |
| Mechanism/Diagnostics | Malicious selection, update norms and identical-selection/hash observations | LIMITED |
| Discussion | Fixed tested behavior, clean trade-off and label-flip separation | CONFIRMATORY/LIMITED |
| Limitations | MNIST-only, fixed 10-client/10-round setting, C2 accuracy unmeasured, same-environment reruns, missing Git and missing final reports | REQUIRED |
| Reproducibility and Availability | Source snapshot, run manifests, environment lock, archive hash, release limitations | LIMITED/BLOCKED release provenance |
| Conclusion | Restricted empirical conclusion, no universal robustness | LIMITED |
| References | Verified local bibliography only | NOT YET COMPLETE |

### 8.3 Safe core statements

- FedAvg mean accuracy was 29.91% under scaling, versus 93.82% for Krum and 94.51% for Multi-Krum.
- The sign-flip paired advantages were +0.924 pp for Krum and +1.615 pp for Multi-Krum versus FedAvg.
- Overall label-flip accuracy differences were small; only the Krum–FedAvg and Multi-Krum–Krum contrasts were significant.
- In the IID main matrix, no designated malicious update was selected in the recorded diagnostics.
- C1/C2 evidence establishes aggregate differences, not C2 downstream accuracy.
- Exact source identity and cross-platform reproducibility remain limited.

### 8.4 Exclude or qualify

Exclude:

- universal Byzantine robustness;
- guaranteed malicious exclusion;
- novel defense algorithm claims;
- C2 accuracy improvement or degradation;
- confirmatory non-IID or sensitivity claims;
- cross-platform reproducibility claims;
- publication-ready language for a release that lacks source/release provenance.

## 9. Unresolved release blockers

1. No original project Git checkout or release commit.
2. No exact campaign source snapshot mapped to `6b0ab0…` or manifest `5354e2b4…`.
3. `FINAL_RESEARCH_PAPER.md` absent.
4. `FINAL_TEST_REPORT.md` absent.
5. Protocol-v2 campaign environment has not been reconstructed or rerun in this phase.
6. Existing test success used Python 3.11 CPU packages, not Python 3.12/CUDA campaign values.
7. Frontend build dependencies are absent; no build was executed.
8. Raw MNIST redistribution remains conditional on authorization and local files.
9. No source license was found or supplied.

## 10. Change-control confirmation

- No source file was modified.
- No frontend file was modified.
- No protocol or configuration was modified.
- No result artifact was modified or regenerated.
- No archive was created.
- No dependency was installed or updated.
- No experiment was run.
- No Git operation was performed.
- No existing report was overwritten.
- Exactly one file was created for this phase: `docs/PHASE7_RELEASE_PREPARATION_PLAN.md`.

**Phase 7 report path:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release\docs\PHASE7_RELEASE_PREPARATION_PLAN.md`
