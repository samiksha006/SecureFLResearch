# SecureFLResearch — Phase 2: Release Identity and Provenance Recovery

**Audit date:** 2026-12-08  
**Scope:** Resolution of F-01, F-02 and F-04 from `docs/FINAL_RESEARCH_EVIDENCE_AUDIT.md`  
**Change mode:** Read-only investigation and reporting

## 1. Executive summary

- **Genuine project Git checkout found:** No.
- **Exact project/release Git identity:** UNRESOLVED.
- **Missing exact documents recovered:** Neither `FINAL_TEST_REPORT.md` nor `FINAL_RESEARCH_PAPER.md` was recovered.
- **Source hash mapping established:** PARTIALLY. The meaning and relationship of the run-level `source_revision_sha256`, `source_manifest_sha256`, and source-manifest `aggregate_sha256` are established, but no available evidence links run source hash `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba` to a Git commit or to a preserved manifest copy.
- **F-01 status:** UNRESOLVED.
- **F-02 status:** PARTIALLY RESOLVED.
- **F-04 status:** PARTIALLY RESOLVED.

The supplied release directory is an extracted project directory, but no project-owned `.git` metadata or genuine SecureFLResearch checkout was found. It is located beneath an unrelated Git repository rooted at `C:\Users\samik`, whose branch is `master`, has no HEAD commit, has no configured remote in `.git/config`, and sees the project directory as ordinary untracked content. There is no verifiable baseline, release branch, commit ancestry or release commit in the available evidence.

## 2. Project-directory and Git-worktree discovery

### Direct project metadata checks

- Inspected project directory: `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release`
- No `.git` directory exists inside the project directory or the immediate parent release directory.
- `git rev-parse --show-toplevel` from the project directory returned `C:\Users\samik`.
- `git branch --show-current` returned `master`.
- `git rev-parse --verify HEAD` returned no HEAD commit.
- `git remote -v` returned no remote for the enclosing worktree.
- `.git/config` contains repository plumbing only and no remote section.
- The supplied project content is not tracked by this unborn enclosing repository.

### Repository boundaries

The `C:\Users\samik` repository is not a SecureFLResearch project checkout:

- It has no HEAD commit.
- It has no project commit history.
- It has no SecureFLResearch remote.
- The project directory is a nested untracked download/extracted-content area.
- It cannot provide baseline commit `6f74a1c`, release commit `completion/research-release`, or Protocol-v2 source ancestry.

### Parent-directory and archive-style checks

The release parent contains the extracted project directory and not an adjacent project-owned Git checkout. The directory name and nested layout are consistent with an extracted release/archive, but the absence of a ZIP file or Git metadata at the project root is not by itself archive provenance. No archive manifest was found that proves extraction origin.

### Reasonable copy/worktree search

Searched:

- The supplied release tree and parent directory for `.git` metadata.
- `C:\Users\samik\Downloads` for project-named or release-named directories.
- `C:\Users\samik` with a depth-limited directory search for names matching `SecureFLResearch*`.

The only SecureFLResearch-named project copy found was:

`C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release`

Other project directories such as `C:\Users\samik\CrisisMesh-Server` and `C:\Users\samik\DailyExpenseTracker` are unrelated and were not treated as candidate SecureFLResearch checkouts.

## 3. Verified Git identity, or why it remains unavailable

### What is verified

- The supplied project directory is not an independent Git repository.
- The only discovered `.git` metadata belongs to the enclosing `C:\Users\samik` worktree, not the SecureFLResearch project.
- The enclosing worktree is unborn and has no HEAD.
- There is no local remote, branch, tag or commit available for SecureFLResearch in that worktree.
- The documented baseline `6f74a1c` cannot be verified as present or an ancestor.
- The documented branch `completion/research-release` cannot be verified as present.
- The documented release commit and Protocol-v2 commits cannot be verified locally.

### What remains unavailable

- Original checkout path used for the 287-work-item campaign.
- Actual campaign source checkout commit.
- Baseline ancestry.
- Release publication status.
- Git remote contents or branch refs.
- Git-backed evidence that the supplied directory's tracked/untracked state matches a release commit.

No commit mapping was manufactured. No read operation was used to infer Git state from documentation or filenames.

## 4. Missing-document search results

### Exact-name search

Both exact files were absent from:

- The supplied release project directory.
- Its `docs/`, `reports/`, `research/`, and root directories.
- The adjacent `C:\Users\samik\Downloads` location searched for exact/project-adjacent matches.

The exact missing files are:

- `FINAL_TEST_REPORT.md`
- `FINAL_RESEARCH_PAPER.md`

### References to the exact filenames

The supplied project still references both exact filenames:

- `CHANGELOG.md` lists both documents as release documents.
- `README.md` links both filenames and describes the first as test results and the second as the paper.
- `PROJECT_COMPLETION_AUDIT.md` says test-suite results are in `FINAL_TEST_REPORT.md`.
- `REPRODUCIBILITY_GUIDE.md` says the release test result is in `FINAL_TEST_REPORT.md`.
- `src/securefl/api.py` registers both paths as API report identifiers.
- `research/REFERENCE_VERIFICATION_2026-12-06.md` refers to citations in `FINAL_RESEARCH_PAPER.md`.

These references establish that the documents were intended to exist, not that they were recoverable from this extracted release.

### Alternative documents found

The following documents do not have the exact requested names, but may partially substitute for the same subject matter:

- `research/MANUSCRIPT.md` — an explicitly incomplete and exploratory historical manuscript. It predates or remains separate from the final Protocol-v2 result presentation.
- `reports/TESTING_AND_REPRODUCIBILITY.md` — historical testing and reproducibility evidence for an earlier working copy and environment.
- `reports/MANUSCRIPT_READINESS.md` — manuscript-readiness gaps and required work, not a final paper.
- `reports/SecureFLResearch_Final_Report.md` — a different report name and different stage of the project.
- `reports/FINAL_ACCEPTANCE_REPORT.md` — acceptance status rather than the exact named final test report.

A generic `C:\Users\samik\Downloads\files\TEST_REPORT.md` and an unrelated `PromoLiftX` test report were not considered SecureFLResearch evidence.

### Most likely explanation

It is factually established that the exact files are absent and that other copies/names do not match them. The following is inference: they were likely omitted from the extracted/staged release or replaced with alternate report names before delivery. The available evidence does not identify which omission mechanism occurred.

## 5. Source hash and Git revision reconciliation

### Run-level source hash

Every parsed Protocol-v2 run summary and `runs_final.csv` records:

`source_revision_sha256 = 6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba`

The run implementation obtains this value from `verify_source_manifest(...)["source_revision_sha256"]`, and `source_revision_sha256` is explicitly set to `manifest.get("aggregate_sha256")` in `src/securefl/provenance.py`.

Therefore, in Protocol-v2 artifacts:

- `source_revision_sha256` is a content-aggregate hash over the source-manifest entry path/hash pairs.
- It is not a Git object hash.
- It is not proof that a Git commit exists or that the checkout exactly matches one commit.

### Manifest file hash

Every inspected run summary also records:

`source_manifest_sha256 = 5354e2b4e9dadd82be3f3aecacd75c8e12f3bb568c1f39e452c06967ea0fc3f9`

The implementation verifies that run summaries are bound to the manifest at execution time, but the run artifact does not preserve a mapping to a Git commit by itself.

No archived source manifest in `reports/SOURCE_REVISION_MANIFEST*.json` has raw or LF-normalized SHA-256 `5354e2b4...`.

### Current source manifest

The supplied current `reports/SOURCE_REVISION_MANIFEST.json` has:

- Aggregate SHA-256: `fee9fd5c9cbaf317fde8db85347697d3129454c0ae619c02b05e0b72b2a6d5be`
- Raw file SHA-256: `5d5fb03482acf9b4be4d0322fc9d2c1ae201714fee2cf88aa37292a5e1169b6a`
- 547 listed source files.
- Schema version 2.
- Informational `source_revision` text claiming a working tree based on Git commit `4a8d45337f1b2d526e28363a05bbe171c08ab347`, with uncommitted changes captured by per-file hashes.

The current 547-file manifest differs from run-time hash `6b0...` and run-time manifest hash `5354e2b4...`.

### Hash-generation implementation

The implementation in `src/securefl/provenance.py`:

- Defines schema 2 with CRLF-to-LF normalization for text files.
- Enumerates supported source/config/document/test files while excluding Git metadata, caches, virtual environments, result trees, raw/processed datasets and selected manifest/report snapshots.
- Hashes each included file and sorts relative POSIX paths.
- Computes `_aggregate_digest` by hashing `path + NUL + per-file SHA-256 + LF` sequentially.
- Sets `source_revision_sha256` equal to that aggregate digest.
- Verifies manifest entries and aggregate consistency without assuming that either aggregate or manifest hash is a Git commit.

### Git-to-source-hash evidence

Available evidence establishes only that:

1. The run-level source hash is the source-manifest aggregate hash.
2. The run-level manifest hash is the hash of the manifest bytes used at execution time.
3. A Git commit string may be recorded informationally in the manifest.
4. The current manifest's informational Git claim is `4a8d453...`.
5. The run-time source hash `6b0ab0...` and run-time manifest hash `5354e2b4...` are repeated consistently across run summaries.

Not established:

- Any cryptographic or historical mapping from `4a8d453...` to `5354e2b4...` or `6b0ab0...`.
- Any preserved copy of the manifest that hashes to `5354e2b4...`.
- Any source snapshot whose manifest aggregate hashes to `6b0ab0...`.
- Any Git object for `4a8d453...` in the available repository.
- That `4a8d453...` is the commit that produced the campaign source snapshot rather than a later or unrelated informational snapshot claim.

No content-hash-to-Git mapping can be established from the supplied files alone.

### Read-only manifest verification result

A read-only invocation of `scripts/create_source_manifest.py --verify` was executed after Phase 1. It reported:

- Valid: false.
- Manifest file hash: `5d5fb03482acf...`.
- Aggregate: `fee9fd5c9cbaf...`.
- 547 listed files.
- 1 unexpected file: `docs/FINAL_RESEARCH_EVIDENCE_AUDIT.md`.
- No missing or changed listed files.

The only unmanifested file is the Phase 1 audit report, which was newly created after the source manifest was built. This is a scope/version consequence of adding that report, not evidence that Protocol-v2 experiment source or historical result files changed. No source manifest was regenerated or overwritten by this Phase 2 work.

## 6. Finding-by-finding status

| Finding | Status | Result | Remaining evidence needed |
|---|---|---|---|
| F-01 — Git/release identity unavailable | **UNRESOLVED** | No project-owned Git checkout, HEAD, remote or commit exists in the supplied environment. | Publish or provide the original checkout/`.git` object database, or a release commit with provenance. |
| F-02 — Missing final test report and paper | **PARTIALLY RESOLVED** | Exact absence and references are established; one test/report substitute and an incomplete exploratory manuscript are identified. Neither exact document was recovered. | Restore the exact two files or their exact content from the release source. |
| F-04 — Source hash/Git revision reconciliation | **PARTIALLY RESOLVED** | Hash meanings and run-level consistency are established. No direct Git commit or archived campaign-manifest mapping is available. | Preserve the run-time manifest, or provide commit objects and source snapshot matching `5354e2b4...` / `6b0ab0...`. |

F-01 should remain unresolved rather than infer that the outer repository is the project repository.

F-02 is not fully resolved because `research/MANUSCRIPT.md` and `reports/TESTING_AND_REPRODUCIBILITY.md` are not substitutes for the named final report and paper.

F-04 is not fully resolved because a hash can identify content but cannot, without the Git object database or an explicit signed mapping, prove a campaign checkout commit.

## 7. Evidence limitations and unresolved questions

1. The original campaign working directory, such as `D:\SecureFLResearch-exp\data\raw` in run summaries, is not available, so exact runtime/source checkout state cannot be reconstructed.
2. The GitHub repository was not published or checked through an authenticated network operation in this phase.
3. The outer `C:\Users\samik` repository is unborn and unrelated to the supplied project evidence.
4. The `4a8d453...` string is informational text in the current manifest, not a verified local commit.
5. The exact `5354e2b4...` manifest file is not preserved in the current or archived source-manifest files.
6. The exact `6b0ab0...` aggregate source snapshot is not preserved as an identifiable aggregate in an archived manifest.
7. The exact final test report and paper may exist on a different host, release tag, Git object or artifact bundle not available locally.
8. No external fetch was performed.

## 8. Exact files inspected

Primary discovery and identity evidence:

- `C:\Users\samik\.git\config`
- Project and parent directory listings.
- `git rev-parse --show-toplevel`, branch, HEAD, remote and status checks.

Missing-document evidence:

- `CHANGELOG.md`
- `README.md`
- `PROJECT_COMPLETION_AUDIT.md`
- `REPRODUCIBILITY_GUIDE.md`
- `src/securefl/api.py`
- `research/REFERENCE_VERIFICATION_2026-12-06.md`
- `research/MANUSCRIPT.md`
- `reports/TESTING_AND_REPRODUCIBILITY.md`
- `reports/MANUSCRIPT_READINESS.md`
- `reports/SecureFLResearch_Final_Report.md`
- `reports/FINAL_ACCEPTANCE_REPORT.md`

Source provenance evidence:

- `reports/SOURCE_REVISION_MANIFEST.json`
- `reports/SOURCE_REVISION_MANIFEST_PRE_PROTOCOL_V2_2026-12-06.json`
- `reports/SOURCE_REVISION_MANIFEST_PRE_RECONCILIATION_2026-12-05.json`
- `reports/SOURCE_REVISION_MANIFEST_PRE_FINAL_EVIDENCE_2026-12-05.json`
- `reports/SOURCE_REVISION_MANIFEST_PRE_FINAL_DOCS_2026-12-05.json`
- `reports/SOURCE_REVISION_MANIFEST_PRE_SOURCE_FILTER_TESTS_2026-12-05.json`
- `src/securefl/provenance.py`
- `scripts/create_source_manifest.py`
- `scripts/reproduce_verified_analysis.py`
- `reports/protocol_v2/runs_final.csv`
- Representative run summaries under `results_v2/`, `results_v2_pairs/`, `results_v2_sensitivity/` and `results_v2_repro/`.
- `RESULTS_ANALYSIS.md`
- `GITHUB_FINAL_STAGING_AUDIT.md`
- `reports/SOURCE_DATASET_REPRODUCIBILITY_REPORT.md`

## 9. Change-control confirmation

- Protocol v2.0 was not modified.
- No source file was modified for this investigation.
- No frontend source file was modified.
- No experiment configuration was modified.
- No result directory was regenerated or overwritten.
- No CSV, JSON, YAML, manifest or figure was modified.
- No historical report was modified.
- No source manifest was regenerated or rewritten.
- No experiment was rerun.
- No Git branch was changed.
- No commit, reset, rebase, merge, checkout, fetch, pull or push was performed.
- No source or result artifact was deleted.
- The only project file created in this phase is `docs/PHASE2_RELEASE_PROVENANCE_REPORT.md`.

**Phase 2 report path:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release\docs\PHASE2_RELEASE_PROVENANCE_REPORT.md`
