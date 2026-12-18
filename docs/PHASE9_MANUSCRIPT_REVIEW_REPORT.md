# SecureFLResearch — Phase 9 Manuscript Review Report

**Review date:** 2026-12-08  
**Manuscript:** `docs/FINAL_RESEARCH_PAPER.md`  
**Scope:** Consistency, evidence, references and manuscript submission-readiness

## 1. Manuscript summary

The manuscript is a complete 22-section academic draft. It covers the problem, threat model, aggregation algorithms, frozen protocol, confirmatory and exploratory results, diagnostics, limitations, reproducibility, conclusion and references. It does not describe FedAvg, Krum or Multi-Krum as newly invented methods.

The manuscript is framed as an empirical, methodological and implementation-level evaluation of established aggregation rules in a simulated MNIST federation.

## 2. Word count and structure

- Approximate word count: 5,598 words.
- Required 22-section structure: complete.
- Abstract and keywords: present.
- Main title: present.
- References: present.
- Separate unresolved-verification note: present in the manuscript and summarized below.

## 3. Evidence consistency check

### 3.1 Confirmatory accuracy

The manuscript reports the verified IID means:

- FedAvg clean 94.580%, scaling 29.914%, sign flip 92.893%, label flip 94.457%.
- Krum clean 93.676%, scaling/sign/label 93.817%.
- Multi-Krum clean 94.475%, scaling/sign/label 94.508%.

Macro-F1 values were taken from `reports/protocol_v2/cell_summary.csv` and raw run summaries. No manual approximation was used.

### 3.2 Statistical claims

The manuscript reports all 12 paired contrasts and the exact label-flip/Multi-Krum–FedAvg p-value of 0.26953125 using the source implementation's 1e-12 sign-enumeration convention. Holm correction is described across exactly 12 comparisons. Eleven contrasts remain significant.

Paired t intervals and percentile bootstrap intervals are included in prose or tables only where they were independently verified in Phase 3. The disputed p-value convention is stated explicitly.

### 3.3 Exploratory studies

Non-IID and sensitivity results are labeled exploratory and are not folded into the Holm family. The manuscript reports that E5 used seeds 43–47, E7a/E7b used seeds 43–45, and no confirmatory equivalence or superiority claim is made from them.

### 3.4 Diagnostic claims

The manuscript states that designated malicious updates were not selected in the main IID matrix as an observation limited to that matrix. It also states that identical attack-arm final models do not prove identical selections or states generally, and that this is a weak overstatement risk to avoid.

### 3.5 C1/C2 claims

The manuscript states that C1/C2 pairs show aggregate or shadow-aggregate differences and that C2 downstream accuracy was not measured. It does not claim C2 accuracy improvement or degradation.

### 3.6 Reproducibility claims

The manuscript distinguishes two same-environment reruns from cross-platform reproducibility. It states that Git provenance was not recovered and that campaign and new snapshot source hashes are independent identifiers.

### 3.7 Release and build status

The manuscript records the release status as VERIFIED WITH LIMITATIONS. It records that the content-addressed snapshot was created and that the Phase 8 frontend build was blocked because `frontend/node_modules` was absent. It does not claim a successful frontend build or campaign rerun.

## 4. Tables and figures

### Tables

The manuscript includes:

- attack definition table;
- experimental configuration table;
- main IID accuracy and macro-F1 table;
- confirmatory paired-statistics table in prose/list form;
- exploratory non-IID table;
- sensitivity and m tables in prose;
- limitations and evidence tables in explanatory text;
- reproducibility and artifact information.

No table is based on guessed values.

### Figures

The manuscript references existing traceable project figures:

- `../reports/figures/protocol_v2/fig1_accuracy.png`;
- `../reports/figures/protocol_v2/fig5_iid_vs_noniid.png`;
- `../reports/figures/protocol_v2/fig8_malicious_influence.png`.

All figure paths point to existing files in the project. No figures were regenerated or modified.

## 5. Reference audit

### 5.1 Verified references used

10 references are verified from the project bibliography and reference-verification record:

1. McMahan et al., 2017.
2. Li et al., 2020.
3. Blanchard et al., 2017.
4. Yin et al., 2018.
5. Baruch et al., 2019.
6. Xie et al., 2020.
7. Fang et al., 2020.
8. El Mhamdi et al., 2018.
9. Kairouz et al., 2021.
10. Tolpegin et al., 2020.

The Kairouz reference includes the project-verified DOI and volume/page information. The El Mhamdi entry reflects the verified publication at ICML 2018 rather than the baseline BibTeX label as an arXiv preprint. The Xie entry reflects the verified UAI 2020 publication rather than the earlier bib entry's arXiv-only framing.

### 5.2 Unresolved or partly verified references

- Holm, 1979: the project verification record marks this reference only partly verified because direct JSTOR/Crossref access was not complete. The manuscript defines the correction from the project implementation and does not rely on that reference entry as a verified bibliography claim.
- Additional Bagdasaryan, Bhagoji, Cao and Hsu entries mentioned in broader literature records are not used as primary manuscript references.

**Unresolved reference count:** 1 unresolved verification item; no unresolved citation is required to support the manuscript's experimental claims.

## 6. Unsupported or unresolved claims

No invented experiment values or citations were introduced. Potentially unsupported claims are avoided as follows:

- No universal Byzantine-robustness claim.
- No claim that the system algorithms are novel.
- No C2 accuracy claim.
- No cross-platform reproducibility claim.
- No real-world institutional generalization claim.
- No claim that the current source snapshot reproduces the original campaign source checkout.
- No claim that `FINAL_RESEARCH_PAPER.md` or `FINAL_TEST_REPORT.md` was restored.
- No claim that frontend dependencies were built successfully.

## 7. Final consistency outcome

**Evidence consistency outcome:** PASS WITH LIMITATIONS.

The manuscript's numerical, statistical and experimental-scope claims reconcile with the raw summaries and reconciliation reports. The remaining limitations are explicitly methodological and provenance-based rather than silently hidden.

## 8. Change control

- `docs/FINAL_RESEARCH_PAPER.md` was created.
- `docs/PHASE9_MANUSCRIPT_REVIEW_REPORT.md` was created.
- No source code, protocol, configuration, result, figure, historical report or release archive was modified.
- No experiment was rerun.
- No package was installed or updated.
- No Git operation was performed.

## 9. Final response data

- Approximate manuscript word count: 5,598.
- Sections completed: 22 primary sections plus one unresolved-verification note.
- References verified: 10.
- Unresolved references: 1 verification item.
- Tables: 4 primary tables in the draft.
- Figures: 3 existing traceable figures referenced.
