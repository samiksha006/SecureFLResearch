# SecureFLResearch — Phase 6: Targeted Remediation Assessment

**Audit date:** 2026-12-08  
**Scope:** Minimum safe work required for a documented research release  
**Change mode:** Read-only assessment

## 1. Executive summary

The remaining work divides cleanly into provenance/documentation blockers and environment-only verification tasks.

- **Source recovery feasibility:** PARTIALLY RECOVERABLE.
- **Content snapshot release feasibility:** FEASIBLE WITH LIMITATIONS.
- **Python test execution feasibility:** FEASIBLE WITH LIMITATIONS. An existing Python 3.11 environment is usable for tests but is not the Protocol-v2 campaign environment.
- **Frontend build feasibility:** FEASIBLE WITH LIMITATIONS. Exact package-lock pins and build scripts exist; dependencies are not installed in this checkout.
- **Historical Git provenance recovery:** NOT FEASIBLE in the current local evidence.
- **Manuscript preparation feasibility:** FEASIBLE WITH LIMITATIONS. Core claims are frozen; the exact missing final paper/report can remain explicitly unresolved only if the release is not described as containing those documents.
- **Overall research release feasibility:** FEASIBLE WITH LIMITATIONS. A documented content-addressed research release is possible, but it should not claim recovery or reconstruction of original Git history.

## 2. Source recovery feasibility

### 2.1 Searches performed

Reasonable relevant locations inspected:

- The supplied release directory and parent.
- `C:\Users\samik\Downloads` for directories named SecureFLResearch or securefl.
- `C:\Users\samik\OneDrive\Attachments`, `C:\Users\samik\OneDrive\Desktop`, and `C:\Users\samik\Documents` for project-named directories.
- Supplied project backups and source-manifest snapshots.
- Parent and project virtual-environment locations.
- Project and nearby Git metadata.

The only SecureFLResearch-named source copy found was:

`C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release`

### 2.2 What is available

- Complete source tree snapshot.
- Protocol-v2 configuration manifest with 314 entries.
- Current source manifest with 547 listed source/config/document/test entries.
- Multiple archived source-manifest snapshots.
- Complete run summaries and diagnostics.
- Historical reports that state expected old working paths and commit claims.
- The run-time source hash `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba`.
- A source-manifest hash `5354e2b4e9dadd82be3f3aecacd75c8e12f3bb568c1f39e452c06967ea0fc3f9` recorded in run summaries.

### 2.3 What is not available

- A SecureFLResearch `.git` directory.
- The original campaign Git worktree.
- Git object database.
- `completion/research-release` branch.
- Verified `6f74a1c`, `f322b4b`, `1ace30f`, `4a8d453`, `d3f4304`, or `6b0ab0` Git objects.
- Preserved source manifest file bytes matching `5354e2b4...`.
- A source snapshot whose current aggregate matches `6b0ab0...`.
- The original `D:\SecureFLResearch_v2` or `D:\SecureFLResearch_recovered_20261128` worktrees.

### 2.4 Classification

**PARTIALLY RECOVERABLE**.

The source snapshot is recoverable as the current content-addressed tree and is internally documented. Original Git history and the exact campaign source checkout are not recoverable from available local evidence.

## 3. Python environment remediation plan

### 3.1 Interpreters discovered

- Python 3.13.0: available, but no pytest/torch/torchvision and mismatched scientific package versions.
- Python 3.11.9: available, with pytest and core dependencies. This is the most usable compatibility interpreter for test verification.
- No Python 3.12.13 executable was found.

The campaign used Python 3.12.13. Therefore, Python 3.11 can test code compatibility but cannot establish exact campaign numerical behavior.

### 3.2 Lockfile completeness

`requirements.lock.protocol_v2.txt` is a complete-looking pinned Python package lock for the campaign environment:

- pinned torch 2.11.0+cu128;
- pinned torchvision 0.26.0+cu128;
- pinned NumPy 2.5.4 and scientific stack;
- pinned pytest 9.2.0;
- pinned web and analysis packages.

Limitations:

- it does not include a platform-specific wheel provenance record;
- it may not be installable on every future interpreter/platform;
- it contains no separate CUDA toolkit/driver package record;
- the campaign-specific Windows/Python 3.12/CUDA/GPU combination remains required for exact reconstruction.
- `requirements.lock.txt` is a baseline lock and pins torch 2.15.0; it must not be used for Protocol-v2 reproduction.

### 3.3 Installability assessment

In principle, `requirements.lock.protocol_v2.txt` may be installable under Python 3.12.13 on Windows if the pinned wheels remain published by the package index and the CUDA 12.8 torch build remains available.

This has not been verified against an index or installation, and no package install was attempted.

### 3.4 Test status already established

Existing Python 3.11 environment result:

- Command: `C:/Users/samik/AppData/Local/Programs/Python/Python311/python.exe -m pytest -q`
- Interpreter: Python 3.11.9.
- pytest: 9.1.1.
- torch: 2.14.0+cpu.
- torchvision: 0.29.0+cpu.
- CUDA unavailable.
- Result: **370 passed**, 0 failed, 0 skipped, 2 warnings.
- Exit status: 0.
- Runtime: 58.88 seconds.

This establishes test compatibility, not campaign-environment or GPU reproducibility.

### 3.5 Proposed later-approved command sequence

After explicit approval:

1. Install or locate Python 3.12.13 compatible with Windows.
2. Create an isolated environment:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.lock.protocol_v2.txt
python -m pip install -e .
```

3. Verify versions:

```powershell
python --version
python -m pip show torch torchvision numpy scipy pandas scikit-learn pytest
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available(), torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU')"
```

4. Run the source-verification gate first:

```powershell
python scripts/create_source_manifest.py --verify
```

5. Run tests:

```powershell
python -m pytest -q
```

Do not run the campaign.

### 3.6 Disk and risk estimate

Approximate requirements cannot be exact without installing. A reasonable planning estimate is:

- isolated Python environment: 3–8 GB with CUDA-enabled torch and scientific packages;
- raw MNIST cache, if unavailable: approximately 60 MB official raw files plus processed cache;
- test/build temporary files: additional 0.5–2 GB;
- frontend dependencies: 0.3–0.7 GB.

Risk:

- torch/torchvision wheel availability may differ on the selected interpreter or index.
- CUDA and GPU driver compatibility may prevent exact reproduction.
- Installing exact 2026 package versions on the local host may conflict with existing environments; use an isolated `.venv`.

## 4. Frontend remediation plan

### 4.1 Environment found

- Node.js: 24.8.0 local.
- npm: 11.6.0 local.
- Recorded campaign Node/npm: 25.9.0 / 11.12.1.
- `frontend/package.json` defines `npm run build` as `tsc -b && vite build`.
- `frontend/package-lock.json` is lockfileVersion 3 and pins exact package resolutions.
- `frontend/node_modules` is absent.
- No existing build output directory was found in this audit.

### 4.2 Reproducibility assessment

The package lock is sufficient to request exact pinned package resolutions, but exact Node/npm toolchain parity is not the same as campaign runtime parity. The frontend may be reproducible from the lock, but the current Node/npm versions differ from recorded values.

### 4.3 Safe later-approved build sequence

1. Explicitly approve dependency installation for this frontend only.
2. Preferred exact command:

```powershell
cd frontend
npm ci
npm run build
```

3. Record:

```powershell
node --version
npm --version
```

4. Verify `frontend/dist` was generated and inspect output size and build warnings.

Do not run `npm install`, `npm update`, or change `package.json` or `package-lock.json` during verification.

Risk: lower than experiment reproduction; the main concern is package registry availability and Node-major compatibility.

## 5. Release strategy comparison

| Dimension | A: Historical Git release recovery | B: Content-addressed snapshot release |
|---|---|---|
| Original branch/commit | Required and unavailable | Not required |
| Source provenance | Strong if actual checkout is found | Medium; content fingerprint only |
| Historical lineage | Preserved | Not claimed |
| Test and run traceability | Strong if Git mapping exists | Depends on preserved manifests and source snapshot |
| Implementation effort | Limited if Git objects are recovered, otherwise blocked | Medium; generate and document a manifest |
| Scientific release integrity | Strongest route | Defensible if limitations are explicit |
| Current feasibility | NOT FEASIBLE | FEASIBLE WITH LIMITATIONS |

## 6. Content-addressed snapshot release procedure

Strategy B is the viable safe route only if clearly labeled as a snapshot release.

### 6.1 Exact source hashing procedure

Use the existing implementation as the procedure definition:

- normalize text files by replacing CRLF with LF;
- hash each included file using SHA-256;
- sort relative POSIX paths;
- aggregate entries by hashing `path + NUL + per-file SHA-256 + LF` for each sorted entry;
- include the aggregate hash in a top-level source manifest;
- include a manifest schema version and UTC creation timestamp;
- include the exact implementation/tool version used to compute it;
- keep the prior source manifests as historical evidence rather than overwrite them.

### 6.2 Exclusion rules

Preserve or follow the existing exclusions for:

- `.git` and editor/cache/build directories;
- virtual environments and dependency directories;
- `node_modules`, `dist`, coverage and build outputs;
- result and backup trees;
- raw and processed datasets;
- secrets and machine-local files;
- historical source-manifest snapshots;
- dataset/source manifests that are explicitly separately identified;
- self-referential Phase reports and generated report artifacts, if the manifest scope declares that exclusion.

A final snapshot release should document that audit reports created after the source campaign are excluded or have a separate audit-manifest scope.

### 6.3 Generated-file handling

Keep experiment outputs and reports as a separate release inventory, not as the source hash set. The run artifacts should carry their own config, dataset, source-manifest and source-revision hashes.

Do not hash generated files into the source identity unless they are intentionally frozen under a separate artifact manifest.

### 6.4 Dependency manifest requirements

The release should include:

- `pyproject.toml`;
- `requirements.lock.protocol_v2.txt`;
- `requirements.txt`;
- Node.js/npm versions and `frontend/package-lock.json`;
- OS, Python, torch, torchvision, CUDA, GPU and driver information;
- a statement that lock files are reconstruction targets, not guarantees of cross-platform identity.

### 6.5 Dataset references

Include:

- local MNIST raw/gz artifact hashes;
- dataset split hashes;
- validation split hash;
- validation holdout index hash;
- partition identity algorithm and seed behavior;
- raw MNIST acquisition limitation: official URL and acquisition method should be documented, but missing URL/bytes are not invented.

### 6.6 Protocol references

Include:

- frozen `EXPERIMENTAL_PROTOCOL.md`;
- all 314 configuration files;
- `configs/protocol_v2/manifest.json`;
- exact run log and result directory inventory.

### 6.7 Provenance limitation disclosure

The release must state explicitly:

- no original Git history or campaign checkout identity was recovered;
- the source manifest identifies content, not a Git commit;
- run source hash `6b0ab0...` was recorded by the campaign but is not mapped to a preserved source snapshot or local Git commit;
- exact cross-platform or cross-GPU numerical identity is not guaranteed;
- missing `FINAL_TEST_REPORT.md` and `FINAL_RESEARCH_PAPER.md` are disclosed as missing release documents.

## 7. Research and manuscript risk assessment

### Safe claims

- 10-seed fixed IID MNIST accuracy comparisons.
- Scaling attack: 29.91% FedAvg versus 93.82% Krum and 94.51% Multi-Krum.
- Sign-flip advantages: +0.924 pp Krum–FedAvg and +1.615 pp Multi-Krum–FedAvg.
- Eleven-of-twelve Holm-significant confirmatory comparisons.
- Label-flip overall accuracy differences are small, with MK–FedAvg nonsignificant.
- Recorded IID malicious updates were not selected in the tested main IID matrix.
- C1/C2 shadow aggregate differences were measured, but C2 accuracy was not.
- Same-environment reruns matched round hashes and metrics in two repeated runs.

### Claims requiring qualification

- practical importance of small clean-cost or sign-flip differences;
- identical attack-arm selections/hashes as mechanism evidence;
- non-IID observations;
- malicious-fraction and m-sensitivity observations;
- label-flip targeted effect as descriptive secondary evidence;
- robustness wording.

### Unsupported claims to exclude

- universal or guaranteed Byzantine robustness;
- a novel Byzantine-resistant aggregation algorithm;
- that Krum/Multi-Krum exclude malicious updates universally;
- that C2 improves or worsens final accuracy;
- cross-platform/cross-GPU bitwise reproducibility;
- non-IID confirmatory or Holm-significant claims;
- generalization beyond MNIST/fixed 10-client/10-round/three-attack settings.

### Unmeasured outcomes

- C2 downstream accuracy;
- adaptive attack results;
- additional datasets/models;
- independent-GPU/cross-platform reruns;
- exact source-to-Git commit mapping.

### Limitations to state explicitly

- MNIST-only, one model, 10 clients, 10 rounds;
- 20% malicious fraction confirmatory; 10/30% exploratory;
- fixed non-adaptive attacks;
- no secure aggregation, formal security or privacy claim;
- C2 no downstream accuracy;
- only two same-environment reruns;
- missing Git and final named reports;
- small exploratory n=3–5 non-IID/sensitivity groups.

## 8. Minimum remediation plan

### Essential release blockers

| Priority | Issue addressed | Exact proposed action | Expected evidence | Dependencies | Risk | Approval required |
|---:|---|---|---|---|---|---|
| 1 | Missing Git source identity | Ask for or locate the original Git repository/object database or explicitly choose snapshot Strategy B | Branch/commit evidence or documented snapshot decision | User-provided checkout/archive or approval to publish snapshot | High | Yes |
| 2 | Missing final release documents | Restore or recreate a clearly labeled test report/paper from recoverable evidence, or disclose they are unavailable | Exact source documents or an explicit missing-document notice | Historical source copy or approved drafting | High | Yes |
| 3 | Dependency/test verification | Approve an isolated Python 3.12 environment and install the protocol lock; run pytest | Version report and exact passed/failed/skipped counts | Approved network/package availability | Medium | Yes |
| 4 | Frontend build verification | Approve `npm ci` and `npm run build` | Build exit status and `frontend/dist` inventory | Node/npm access and registry availability | Low/Medium | Yes |
| 5 | Snapshot provenance | Generate a documented content-manifest and preservation index without overwriting originals | Aggregate hash, file list and exclusion scope | Source tree completeness; explicit strategy | Medium | Yes |
| 6 | Release disclosure | Add explicit provenance, environment and limitation notes to release README/documentation | Updated release documentation | Strategy 1–5 | Medium | Yes |

### Optional enhancements

| Priority | Issue | Proposed action | Approval |
|---:|---|---|---|
| 7 | Cross-environment reproducibility | Rerun a small subset on another GPU/platform | Yes |
| 8 | C2 accuracy | Execute C2 as a future, clearly labeled experiment | Yes |
| 9 | Expanded attacks/datasets | Add after a new protocol and freeze | Yes |
| 10 | Browser testing | Install approved frontend dependencies and run browser tests | Yes |

Do not pursue source recovery by fetching or assuming GitHub state without explicit approval. Do not create an original-identity claim from a content snapshot.

## 9. Final decisions

| Area | Decision |
|---|---|
| Historical provenance recovery | **NOT FEASIBLE** in the current evidence, unless the original checkout, archive or Git object database is supplied. |
| Source snapshot release feasibility | **FEASIBLE WITH LIMITATIONS**. |
| Python test execution feasibility | **FEASIBLE WITH LIMITATIONS**. A Python 3.11 environment ran 370 tests successfully; exact campaign environment remains unavailable. |
| Frontend build feasibility | **FEASIBLE WITH LIMITATIONS**. Lock and scripts exist; dependencies must be approved/installed. |
| Manuscript preparation feasibility | **FEASIBLE WITH LIMITATIONS**. Core claims can be drafted; missing Git identity and named report/paper must be disclosed. |
| Overall research release feasibility | **FEASIBLE WITH LIMITATIONS**. It should be labeled a content-addressed snapshot release, not a recovered Git-history release. |

## 10. Change-control confirmation

- No source, protocol or configuration file was modified.
- No experiment was run or rerun.
- No result artifact was regenerated.
- No dependency was installed or updated.
- No package lock or frontend lock was modified.
- No Git branch, commit, reset or push operation was performed.
- No existing report was overwritten.
- Only `docs/PHASE6_TARGETED_REMEDIATION_ASSESSMENT.md` was created.

**Phase 6 report path:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release\docs\PHASE6_TARGETED_REMEDIATION_ASSESSMENT.md`
