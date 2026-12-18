# SecureFLResearch — Phase 10: Final Research Publication Readiness Review

**Review date:** 2026-12-08  
**Reviewed draft:** `docs/FINAL_RESEARCH_PAPER.md`  
**Reviewed final copy:** `docs/FINAL_RESEARCH_PAPER_v1.0.md`  
**Scope:** Publication-critical scientific, bibliographic, artifact, and claim review

## 1. Executive summary

The manuscript is internally consistent with the verified Protocol-v2 evidence and is suitable for external academic review with disclosed limitations. Corrections were needed in the draft for citation consistency and the partially verified Holm reference. These corrections were made only in `docs/FINAL_RESEARCH_PAPER_v1.0.md`; the original manuscript draft was preserved.

No numerical discrepancy was found in the main IID accuracy, macro-F1, 12 paired contrasts, Holm decisions, p=0.26953125 disputed result, exploratory summaries or diagnostic counts.

## 2. Final statuses

| Area | Status | Basis |
|---|---|---|
| A. Numerical evidence consistency | PASS | Main IID accuracy/F1 and paired values match raw Protocol-v2 CSV and summary evidence. |
| B. Statistical correctness | PASS WITH LIMITATIONS | All 12 tests, Holm correction and 11/12 decision are reconciled. Exact permutation convention and p-value floor are explicit. |
| C. Bibliographic verification | PASS WITH LIMITATIONS | The core 10 references are consistent with available bibliography verification. Holm [11] was resolved with stable JSTOR 4615733 and no DOI. |
| D. Methodological clarity | PASS | Protocol, endpoint, unit of analysis, test family and exploratory separation are explicit. |
| E. Claim defensibility | PASS WITH LIMITATIONS | Novelty and robustness claims are appropriately limited to the tested simulation. |
| F. Artifact and reproducibility disclosure | PASS WITH LIMITATIONS | C2, same-environment repeats, missing Git identity and blocked frontend build are explicitly disclosed. |
| G. Manuscript completeness | PASS WITH LIMITATIONS | All 22 requested primary sections are present. Missing exact original reports remain disclosed. |
| H. Overall academic-review readiness | PASS WITH LIMITATIONS | The paper is suitable for review, subject to the explicit evidence and provenance limitations. |

## 3. Holm reference resolution

The partial reference is:

> Holm, Sture. “A Simple Sequentially Rejective Multiple Test Procedure.” *Scandinavian Journal of Statistics*, 6(2):65–70, 1979.

This bibliographic information is supported by the reference record in `research/REFERENCE_VERIFICATION_2026-12-06.md` and by Crossref's reference index, which explicitly cites Holm 1979 in volume 6, pages 65–70. No DOI is recorded for the Holm paper in the available verification sources. Its stable identifier is JSTOR 4615733:

- JSTOR: `4615733`
- DOI: not verified; not supplied.

It is an appropriate reference for the Holm step-down family-wise error control method used in the manuscript. The reviewed manuscript includes it as reference [11].

## 4. Numerical evidence consistency

### 4.1 Main IID values

The raw `cell_summary.csv` and run summaries agree with:

- FedAvg clean accuracy 94.580%, scaling 29.914%, sign flip 92.893%, label flip 94.457%.
- Krum clean 93.676%, scaling/sign flip/label flip 93.817%.
- Multi-Krum clean 94.475%, scaling/sign flip/label flip 94.508%.
- Macro-F1 values match the corresponding raw summary fields.

### 4.2 Paired comparisons

All 12 rows in `confirmatory_tests.csv` match the manuscript values:

- scaling: 63.903, 64.594 and 0.691 percentage points;
- sign flip: 0.924, 1.615 and 0.691 percentage points;
- label flip: -0.640, 0.051 and 0.691 percentage points;
- clean: -0.904, -0.105 and 0.799 percentage points.

Eleven of 12 Holm decisions are significant. The label-flip/Multi-Krum-minus-FedAvg raw and Holm-adjusted p-value is exactly 0.26953125 under the source implementation's `1e-12` sign-comparison convention.

### 4.3 Exploratory values

The non-IID table and sensitivity prose values agree with the exploratory reports:

- E5 n=5, 60 runs, no Holm correction;
- E7a n=3, 54 runs;
- E7b n=3, 24 runs.

No confirmatory interpretation was assigned to these experiments.

### 4.4 Diagnostic counts

The manuscript states and the artifacts support that no designated malicious update was selected in the main IID matrix in the recorded 100 Krum slots and 600 Multi-Krum slots.

The C1/C2 pair report's mean aggregate-change shares and pair count agree with `pairs_summary.csv`: 27 completed pairs and 54 run directories. C2 downstream accuracy is not claimed.

### 4.5 Reproducibility

The release and manuscript correctly state that two same-environment reruns showed identical round hashes and non-timing metrics. They do not claim cross-platform or cross-GPU reproducibility.

## 5. Bibliographic review

### 5.1 Core 10 references

The v1.0 manuscript uses numbered citations consistently. The 10 core references correspond to:

1. McMahan et al.
2. Li et al.
3. Blanchard et al.
4. Yin et al.
5. Baruch et al.
6. Xie et al.
7. Fang et al.
8. El Mhamdi et al.
9. Kairouz et al.
10. Tolpegin et al.

The original and verified bibliography records support these 10 entries. The reviewed copy normalizes in-text citations to numbered references.

### 5.2 Corrected citation

The Holm reference was added as [11] with author, title, journal, volume, issue, pages, year and stable JSTOR identifier. No unsupported DOI was invented.

## 6. Figures and tables

### Figures

All referenced existing paths exist:

- `reports/figures/protocol_v2/fig1_accuracy.png`
- `reports/figures/protocol_v2/fig5_iid_vs_noniid.png`
- `reports/figures/protocol_v2/fig8_malicious_influence.png`

Captions accurately describe the figures as main IID, IID/non-IID or malicious influence diagnostics. No original figure was altered or recreated.

### Tables

The following primary tables are consistent with underlying data:

- Table 1: main IID accuracy and macro-F1.
- Table 2: all 12 paired confirmatory contrasts, exact p, Holm p and Cohen's dz.
- The attack-definition table.
- The dataset/configuration table.

The exploratory non-IID and sensitivity results are presented in tables or structured lists and remain clearly labeled exploratory.

## 7. Manuscript corrections made

The original `docs/FINAL_RESEARCH_PAPER.md` was preserved. A reviewed copy was created at:

`docs/FINAL_RESEARCH_PAPER_v1.0.md`

Corrections include:

1. Replacing bibliography-key-style citations with consistent numbered references.
2. Resolving and adding the Holm reference [11].
3. Removing the unresolved-Holm statement from the reviewed copy.
4. Adding Table 2 containing all 12 confirmatory paired contrasts.
5. Preserving all experimental, provenance and limitation language unchanged except for the citation corrections and the new statistical table.

No original draft section was scientifically rewritten beyond citation formatting and reference resolution.

## 8. Remaining limitations

- Historical Git provenance and campaign source-to-Git mapping remain unresolved.
- The original campaign source hash and new source-tree digest are distinct identifiers.
- C2 downstream accuracy remains unmeasured.
- Non-IID and sensitivity analyses remain exploratory.
- Two same-environment reruns do not establish cross-platform reproducibility.
- The frontend build remains blocked because `frontend/node_modules` was absent.
- The release status is VERIFIED WITH LIMITATIONS.
- `FINAL_RESEARCH_PAPER.md` and `FINAL_TEST_REPORT.md` were not reconstructed from missing evidence.
- Cross-platform and cross-dataset generalization cannot be claimed.

## 9. Change control

No project source, configuration, result, protocol, figure or historical report was modified. The original manuscript draft was preserved. The only manuscript correction file created is:

`docs/FINAL_RESEARCH_PAPER_v1.0.md`

The only review report created is:

`docs/PHASE10_FINAL_RESEARCH_REVIEW.md`

No release archive or source artifact was changed.

## 10. Numerical discrepancy register

No numerical discrepancy was found in the publication-critical values. The original draft and reviewed copy agree on main IID accuracy, macro-F1, sign/scale/label paired contrasts, Holm decisions, the disputed p-value and exploratory/reproducibility scope.

## 11. Final academic-review readiness

**Overall academic-review readiness: PASS WITH LIMITATIONS**.

The paper is internally consistent and scientifically defensible for external academic review within the disclosed scope. It should not be described as journal acceptance-ready in a stronger sense until the unresolved Git/source identity, missing exact named reports and cross-platform/frontend verification items are resolved or explicitly accepted as limitations.
