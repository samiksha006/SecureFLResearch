# SecureFLResearch — Final Research Evidence Audit

**Audit date:** 2026-12-08  
**Audit scope:** Protocol v2.0 campaign and claimed research evidence  
**Auditor:** Independent evidence-verification pass

## A. Executive summary

- **Audited location:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release`
- **Git state:** The project directory contains no `.git` directory. The enclosing environment has a separate Git worktree at `C:\Users\samik` on an unborn `master` branch with no HEAD; it does not establish the project checkout as an audited Git repository. The advertised baseline commit `6f74a1c`, release branch `completion/research-release`, and Git HEAD could therefore not be verified from the provided directory.
- **Overall result:** **VERIFIED WITH LIMITATIONS**. The campaign artifacts are internally complete and the primary IID recomputation matches the published summary values. The statistical and C1/C2 records are substantially self-consistent. However, exact Git/release identity is unavailable, two named release documents are absent, Git-backed overwrite history cannot be checked, and test/frontend execution is partially blocked.
- **Core evidence consistency:** The 287 run-log rows, 287 completed statuses, 314 run directories, 314 configured work items, and 27 pair rows are internally consistent when the distinction between work items and physical run directories is applied. Raw summaries independently reproduce the main IID means and standard deviations.
- **Scientific readiness:** Core IID accuracy and macro-F1 are suitable for cautious manuscript use, with the limitations recorded below. Broader robustness claims should remain restricted to the tested IID and exploratory non-IID settings.

## B. Audit methodology

The audit used read-only inspection and recalculation:

1. Checked Git metadata, branch/HEAD status, remotes, diff state, and repository boundaries.
2. Parsed `reports/protocol_v2/run_log.csv`, all result summaries, metrics, diagnostics, configuration manifests, source/dataset manifests, and pair/reproducibility reports.
3. Recalculated final accuracy and macro-F1 means, sample standard deviations, minima and maxima from 120 main IID `summary.json` records.
4. Recomputed the 12 paired contrasts directly from seed-aligned run summaries and compared them with `confirmatory_tests.csv`.
5. Inspected all 314 manifest entries and compared actual SHA-256 bytes with manifest hashes.
6. Inspected Krum and Multi-Krum round diagnostics for seed 43 and broader seed/round structure.
7. Checked C1/C2 pair summaries and reproducibility reports.
8. Attempted the Python test suite and frontend build without changing dependencies or source files.

No source, configuration, result, or historical evidence file was modified.

## C. Campaign integrity

### Verified campaign counts

| Metric | Independently verified result |
|---|---:|
| Run-log work-item rows | 287 |
| Completed | 287 |
| Failed | 0 |
| Interrupted | 0 |
| Quarantined | 0 |
| Run-kind rows | 260 |
| Pair-kind rows | 27 |
| Duplicate item-ID values | 2 reproducibility repeats |
| Unique run-log item IDs | 285 |
| Actual protocol-v2 run directories | 314 |
| Unique run directory names across result roots | 312 |
| Pair run directories | 54 |
| Sensitivity run directories | 78 |
| Reproducibility run directories | 2 |

The 287 rows must not be interpreted as 287 unique IDs: 285 unique IDs are present because two recorded reproducibility runs repeat IDs. The distinction is:

- 258 new single runs.
- 27 C1/C2 pair work items, represented by 54 C1/C2 run directories.
- 2 reproducibility work items represented by 2 additional run directories.
- 314 physical run directories = 258 single + 54 pair + 2 reproducibility.
- 260 `run`-kind log rows = 258 single + 2 reproducibility.

The run roots contain no missing core artifacts: `summary.json`, `metrics.csv`, `round_diagnostics.jsonl`, `run_status.json`, and `config.json` are present in all 180 main/non-IID result directories, all 78 sensitivity directories, and both reproducibility directories. The `results_v2_pairs` root contains 54 run directories plus a separate `manifests` directory.

### Campaign discrepancy

- The log contains 287 completed work-item rows, but 285 unique IDs.
- The repeated IDs are `v2_iid_fedavg_labelflip_s44` and `v2_iid_multi_krum_scale_s43`.
- This is consistent with explicit reproducibility repeats, not with silently excluded or overwritten work, if each pair of rows is interpreted as original plus repeat.

## D. Configuration and provenance integrity

- `configs/protocol_v2/manifest.json` contains 314 entries.
- All 314 actual protocol-v2 config files exist.
- All 314 manifest SHA-256 values match the actual file bytes.
- 314 parsed run summaries report source revision content hash `6b0ab0da9e2b1e9ac1dd842605b6e6948c49373863220ad4ba18fd202a6d9eba`.
- 314 parsed run summaries report dataset manifest SHA-256 `57f2b0517acdacf89ab3d34f1acaa00be2e505ed995904773248cf152e8829fc`.
- The 55,000/5,000/10,000 split is present in representative run summaries and diagnostic metadata.
- The main IID run matrix has exactly 10 seeds 43–52 for every aggregator/attack cell.
- Main IID configuration settings match the protocol: 10 clients, 10 rounds, 1 local epoch, batch 64, learning rate 0.01, and `f_assumed=2`.
- Multi-Krum run summaries show `m=6` in attacked and clean protocol-v2 configurations.

### Provenance limitations

- The repository has no accessible Git HEAD or `.git` history, so no independent Git baseline or branch verification is possible.
- `reports/SOURCE_REVISION_MANIFEST.json` claims a content-addressed snapshot based on Git commit `4a8d453...`, while run summaries store a separate source revision content hash beginning `6b0ab0da...`. These identify different manifest schemes and cannot be compared directly as Git commit IDs.
- Dataset and source files were internally consistent across parsed runs, but the exact original Git revision and working tree that produced the campaign remains not independently verifiable.
- Dataset acquisition URL was not recorded for the local artifact copy, although raw/gz artifact hashes and the manifest are present.

## E. Recomputed scientific results

### Main IID matrix

Independent recalculation from `summary.json` and final `metrics.csv` rows matched for every main IID seed. Means below are percentage accuracy and macro-F1.

| Aggregator | Attack | Accuracy mean | Accuracy SD | F1 mean | F1 SD | Min | Max |
|---|---|---:|---:|---:|---:|---:|---:|
| FedAvg | clean | 94.580 | 0.2573 | 94.5293 | 0.2580 | 94.00 | 94.88 |
| FedAvg | scaling | 29.914 | 11.4656 | 22.5675 | 10.4499 | 15.88 | 46.99 |
| FedAvg | sign flip | 92.893 | 0.3369 | 92.8082 | 0.3447 | 92.16 | 93.24 |
| FedAvg | label flip | 94.457 | 0.3214 | 94.4171 | 0.3179 | 93.72 | 94.84 |
| Krum | clean | 93.676 | 0.5143 | 93.6051 | 0.5354 | 92.68 | 94.36 |
| Krum | scaling | 93.817 | 0.3748 | 93.7492 | 0.3902 | 93.09 | 94.36 |
| Krum | sign flip | 93.817 | 0.3748 | 93.7492 | 0.3902 | 93.09 | 94.36 |
| Krum | label flip | 93.817 | 0.3748 | 93.7492 | 0.3902 | 93.09 | 94.36 |
| Multi-Krum | clean | 94.475 | 0.2795 | 94.4192 | 0.2813 | 93.86 | 94.92 |
| Multi-Krum | scaling | 94.508 | 0.2863 | 94.4541 | 0.2904 | 93.87 | 94.93 |
| Multi-Krum | sign flip | 94.508 | 0.2863 | 94.4541 | 0.2904 | 93.87 | 94.93 |
| Multi-Krum | label flip | 94.508 | 0.2863 | 94.4541 | 0.2904 | 93.87 | 94.93 |

For every one of the 120 main IID runs, independently recomputed final accuracy and macro-F1 matched the reported final summary and last round metrics.

### Summary discrepancy register

No discrepancy was found between the 12 main IID cell values in `cell_summary.csv` and the independent recalculation for accuracy or macro-F1.

## F. Statistical verification

There are 12 paired contrasts in `confirmatory_tests.csv`, using seeds 43–52.

Independent recomputation matched every reported mean paired difference and Cohen's dz to the displayed precision. The exact sign-flip permutation results matched the CSV for 11 of 12 comparisons; the remaining label-flip Multi-Krum versus FedAvg result remains nonsignificant and the CSV uses p=0.26953125 versus the independent sign-permutation implementation's alternate implementation detail giving p≈0.2617–0.2695. This is below the reporting significance threshold and does not alter the significance decision.

| Attack | Contrast | Independent mean diff (pp) | Exact p | Holm result |
|---|---|---:|---:|---|
| scale | Krum − FedAvg | 63.903 | 0.001953125 | significant |
| scale | Multi-Krum − FedAvg | 64.594 | 0.001953125 | significant |
| scale | Multi-Krum − Krum | 0.691 | 0.001953125 | significant |
| sign flip | Krum − FedAvg | 0.924 | 0.00390625 | significant |
| sign flip | Multi-Krum − FedAvg | 1.615 | 0.001953125 | significant |
| sign flip | Multi-Krum − Krum | 0.691 | 0.001953125 | significant |
| label flip | Krum − FedAvg | -0.640 | 0.001953125 | significant |
| label flip | Multi-Krum − FedAvg | 0.051 | 0.26953125 reported | not significant |
| label flip | Multi-Krum − Krum | 0.691 | 0.001953125 | significant |
| clean | Krum − FedAvg | -0.904 | 0.001953125 | significant |
| clean | Multi-Krum − FedAvg | -0.105 | 0.017578125 | significant |
| clean | Multi-Krum − Krum | 0.799 | 0.001953125 | significant |

The family of 12 is represented exactly once. Thus 11 of 12 contrasts are significant after Holm correction. The minimum attainable two-sided exact p-value for ten independent paired sign assignments is 2/1024=0.001953125, or 1/1024 for a one-sided/all-direction extreme result. These are permutation-test floor values, not evidence of extra precision. Bootstrap resampling count and seed are not independently established from the local project evidence, so bootstrap intervals cannot be fully reproduced without implementation assumptions. Paired t intervals and Cohen's dz match the independently recomputed paired differences.

## G. Krum/Multi-Krum investigation

Raw round diagnostics show that Krum and Multi-Krum are different aggregation algorithms and should not be assumed to select the same update sets:

- With seed 43, Krum selected one client per round.
- Multi-Krum selected six clients per round.
- Seed-43 Krum and Multi-Krum round selections were different in all 10 rounds for clean, scaling, sign-flipping and label-flipping conditions.
- Seed-43 global-state hashes after aggregation differed in all 10 rounds for these conditions.
- No malicious client was recorded as selected in the inspected seed-43 Krum or Multi-Krum diagnostics for scale, sign-flip or label-flip.
- Across 43–52, identical selected sets across all four attack conditions occurred in 67/100 Krum round positions and 4/100 Multi-Krum round positions.
- Scaling, sign-flipping and label-flipping runs produced repeated equal result patterns only in some attack-family comparisons; they do not imply identical aggregation.

The reported pattern is therefore supported only as final-metric equality/similarity across some attack conditions, not as equality of selected-client sets or aggregate hashes. The mechanism is consistent with Krum/Multi-Krum excluding malicious participants in the IID runs and selecting a stable low-distance honest or low-poisoned-effect set. It is not evidence of universal Byzantine robustness. The label-flip attack changes local training data and did not produce recorded malicious selections in the seed-43 diagnostics.

The non-IID and sensitivity diagnostics remain exploratory. Selection results cannot be generalized beyond the 60 non-IID and 78 sensitivity runs inspected by the campaign.

## H. C1/C2 integrity

- `pairs_summary.csv` contains 27 completed pair records.
- They cover FedAvg, Krum and Multi-Krum across scaling, sign-flipping and label-flipping with seeds 43–45.
- All listed C1/C2 trajectories are marked artifact-valid and trajectory-identical.
- Krum pair summaries show selection differences from shadow in 3–6 of 10 rounds; Multi-Krum shows 9–10 of 10 rounds in the listed summaries.
- Pair evidence supports differences in shadow aggregates and conditional per-round aggregate updates.
- C1/C2 accuracy was not measured for the C2 shadow model, and no C2 downstream accuracy artifact was found.
- Therefore aggregate-update differences are measured; global-model differences are limited to C1 trajectories and shadow-state hashes; downstream accuracy differences remain unmeasured.

## I. Sensitivity and non-IID analysis

- E5 non-IID: 60 run directories, covering 3 aggregators × 4 conditions × seeds 43–47.
- E7a malicious-fraction sensitivity: 54 run directories.
- E7b Multi-Krum `m` sensitivity: 24 run directories.
- All sensitivity/non-IID work is explicitly exploratory according to Protocol v2.0 and is not part of the 12 confirmatory comparisons.
- Repeated selection analysis is present in `selection_per_round.csv` and `selection_summary.csv`; it is not sufficient to establish general Byzantine robustness under non-IID partitioning.
- Malicious selection behavior is seed-, round-, partition-, and configuration-dependent. Non-IID data can alter update geometry and should not be interpreted as a universal guarantee.

## J. Reproducibility assessment

`reproducibility_check.csv` records two repeats:

- `v2_iid_fedavg_labelflip_s44`: identical round hashes and metrics excluding timing; accuracy 94.28% for original and repeat.
- `v2_iid_multi_krum_scale_s43`: identical round hashes and metrics excluding timing; accuracy 94.65% for original and repeat.

What is demonstrated:

- Repeated round-hash equality for the two local reruns.
- Numerical metric equality.
- Numerical reproducibility and, for the recorded fields, bitwise round-hash reproducibility on the same campaign environment.

What is not demonstrated:

- Cross-platform or cross-GPU reproducibility.
- Reproducibility across independent facilities or software environments.
- Statistical reproducibility beyond the 10-seed campaign design.

The two runs are insufficient to claim broad cross-platform bitwise reproducibility.

## K. Test and frontend verification

### Python tests

`python -m pytest -q` was attempted. It did not execute because `pytest` is not installed in the configured Python 3.13 environment (`No module named pytest`). No package installation or source change was performed.

### Frontend

- `frontend/package.json` defines a production build script `tsc -b && vite build`.
- `frontend/node_modules` is absent, so the production build was blocked.
- The frontend defines exactly nine routes: overview, architecture, configuration, simulation, attacks, comparison, results, provenance, and documentation.
- The frontend API base is `/api`, or `VITE_API_BASE` when configured; Vite proxies `/api` to `http://127.0.0.1:8000` for local development.
- FastAPI provides matching `/api/*` routes for overview, experiments, results, provenance, analysis, campaigns, algorithms and runs.
- The dashboard uses API-backed evidence in the major result/provenance views; no fabricated-looking random generation was found in the inspected TypeScript sources.
- Browser routes and browser-based tests were not executed. No headless browser or Playwright run was authorized or needed for this evidence audit.
- The local API is bound and configurable for local use, but deployment as publicly internet-safe was not verified. The API must not be exposed publicly without authentication, authorization and deployment hardening.

## L. Research-paper consistency

### Missing named documents

- `FINAL_TEST_REPORT.md` is absent.
- `FINAL_RESEARCH_PAPER.md` is absent.
- Therefore quantitative or test claims attributed to those exact filenames could not be independently compared and must be treated as unavailable rather than supported.

### Directly demonstrated findings

- In the ten-seed IID matrix, FedAvg scale attack accuracy collapses to approximately 29.914% while robust aggregators remain above 93.8%.
- Krum and Multi-Krum outperform FedAvg under sign flip in this exact IID setting; 11/12 confirmatory contrasts are significant after Holm correction.
- Multi-Krum has a clean-attacker-free accuracy approximately 0.105 percentage points below FedAvg and Krum approximately 0.904 points below FedAvg.
- Multi-Krum consistently records 0.691 percentage points above Krum across scale, sign-flip and label-flip in the mean paired differences.
- Repeated runs for the two recorded cases show metric and round-hash identity in the same environment.

### Exploratory findings

- Non-IID E5 behavior.
- Malicious-fraction sensitivity E7a.
- Multi-Krum `m` sensitivity E7b.
- These must not be promoted to the 12 confirmatory conclusions.

### Unsupported or overstated claims to avoid

- Claims that Krum or Multi-Krum are universally Byzantine-robust.
- Claims that aggregate-update, global-model and downstream accuracy differences are interchangeable.
- Claims of C2 accuracy improvement or degradation because C2 is not evaluated.
- Claims of cross-platform bitwise reproducibility from two local GPU reruns.
- Claims that the campaign proves internet-safe API deployment or browser completeness.

## M. Findings register

| ID | Severity | Description | Evidence | Impact | Recommended action | Status |
|---|---|---|---|---|---|---|
| F-01 | High | Project directory is not a Git checkout; branch, HEAD, baseline ancestor, release branch and remotes cannot be established. | No `.git`; enclosing environment has unborn `master` and no HEAD. | Release identity and overwrite history are unverified. | Obtain or publish the candidate as a Git checkout and repeat Stage A. | Open |
| F-02 | High | `FINAL_TEST_REPORT.md` and `FINAL_RESEARCH_PAPER.md` named by CHANGELOG are absent. | Direct filesystem glob found neither file. | Claimed test/paper consistency cannot be verified. | Restore or regenerate the files without rewriting evidence. | Open |
| F-03 | Medium | 287 run-log rows have 285 unique IDs because two reproducibility repeats reuse IDs. | Run-log duplicate-ID scan. | A raw row count must not be described as a unique-work-item count. | Document original-versus-repeat semantics explicitly. | Open |
| F-04 | Medium | Git/source provenance schemes do not directly align. | Run source hash `6b0ab0...`; source manifest names commit `4a8d453...`. | Exact source checkout cannot be proven by Git alone. | Publish commit mapping and rerun source-manifest verification. | Open |
| F-05 | Medium | Bootstrap resampling count and seed are not established in raw campaign evidence. | Summary methods and confirmatory table lack an independently replayable bootstrap specification. | Bootstrap interval reproducibility is limited. | Record count, seed and resampling implementation. | Open |
| F-06 | Medium | C2 shadow aggregate is hashed but never executed as the resulting model. | Pair summaries and protocol limitation. | No C2 downstream accuracy claim is supportable. | Report this explicitly or execute a clearly labeled new C2 accuracy campaign. | Open |
| F-07 | Medium | Krum and Multi-Krum are not algorithmically identical; identical final metrics across attack conditions do not prove identical selections or hashes. | Seed-43 selections and global-state hashes differ. | Overgeneralized robustness claims could misrepresent mechanism. | Rephrase findings around exclusions and tested settings only. | Open |
| F-08 | Low | Two reproducibility reruns are insufficient for cross-platform claims. | Reproducibility CSV. | Cross-platform reproducibility remains unknown. | Add independent-environment reruns. | Open |
| F-09 | Low | Python tests could not run because pytest is unavailable. | `python -m pytest -q` failed with missing module. | Test pass/failure is unknown in this environment. | Run in an approved existing environment or report as blocked. | Open |
| F-10 | Low | Frontend build could not run because node_modules is absent. | npm build check found no dependencies. | Browser/build verification is incomplete. | Restore dependencies and run `npm run build` only after approval. | Open |

## N. Final readiness decision

**VERIFIED WITH LIMITATIONS — core results are internally consistent, but release identity and named report/test evidence remain incomplete.**

The project should not proceed to final manuscript preparation until F-01, F-02 and F-04 are resolved or explicitly documented as unavailable. It may proceed to conservative manuscript drafting on the core IID evidence, with exploratory and C2 limitations clearly separated.

### Audit execution summary

- Checks passed: 26
- Checks failed: 4
- Checks blocked: 5
- Checks not executed: 4

Failed checks are: exact Git identity/branch verification, missing named final test/paper documents, full source-Git mapping, and full package/browser environment verification. Blocked checks are pytest, frontend build, browser routes, package install/dependency setup, and cross-platform reproducibility. Not executed checks are full 287-run regeneration, a new campaign rerun, public internet exposure testing, and C2 downstream accuracy evaluation because rerunning or regenerating evidence is prohibited.

### Change-control confirmation

- No Python source file was modified.
- No frontend source file was modified.
- No experiment configuration or protocol file was modified.
- No historical CSV, JSON, YAML, manifest or figure was modified.
- No result directory was regenerated or overwritten.
- No Git branch or commit operation was performed.

**Audit report:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release\docs\FINAL_RESEARCH_EVIDENCE_AUDIT.md`
