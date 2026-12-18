# SecureFLResearch — Phase 4: Manuscript Evidence Freeze and Claim Audit

**Audit date:** 2026-12-08  
**Scope:** Publication-oriented evidence freeze for Protocol v2.0  
**Change mode:** Read-only claim audit

## 1. Executive summary

Protocol v2.0 has sufficient internally verified evidence for a cautious empirical manuscript restricted to the tested MNIST IID environment and fixed configuration. The 12 confirmatory accuracy comparisons and run-level evidence are internally consistent. Statistical reproducibility and source-manifest provenance are separate from Git/release provenance and remain incomplete.

**Defensible contribution:** an empirical, methodological and implementation contribution: a fixed-parameter comparative evaluation of FedAvg, Krum and Multi-Krum under three explicit attacks, with seed-paired statistical analysis, run-level provenance, per-round diagnostics, counterfactual C1/C2 shadow records and a reproducibility check.

This work does **not** establish a novel aggregation algorithm. FedAvg, Krum and Multi-Krum are standard baselines/rules. The evidence supports comparative behavior under this MNIST simulation, not universal Byzantine robustness.

**Claims audited:** 18  
**Evidence category counts:**

- CONFIRMATORY: 6
- EXPLORATORY: 4
- LIMITED: 5
- UNSUPPORTED: 2
- UNMEASURED: 1

**Overall publication readiness:** NOT READY

The central scientific and statistical findings are ready for cautious drafting, but the manuscript should not be submitted or finalized until Git/release provenance and the exact final test/paper documents are resolved or explicitly recorded. A complete paper cannot claim final test-suite acceptance until `FINAL_TEST_REPORT.md` is restored or its absence is addressed.

## 2. Evidence hierarchy

| Rank | Evidence type | Status in this freeze |
|---:|---|---|
| 1 | Raw Protocol-v2 run summaries, metrics, round diagnostics and pair records | Highest primary evidence; source of truth for run-level values |
| 2 | Frozen Protocol v2.0 configurations and configuration/source/dataset manifests | Governs intended settings and provenance; source-manifest/Git limitations remain |
| 3 | Independently recalculated statistical results from raw summaries | Established in Phase 3; 12 comparisons, Holm, dz and t intervals |
| 4 | Project-generated analysis reports and CSV summaries | Useful and consistent, but secondary to raw results |
| 5 | Historical pilots, four-seed outputs and exploratory E5/E7 evidence | Historical/descriptive or exploratory; cannot support confirmatory claims |

Where project-generated summaries disagree with raw evidence, raw summaries and independently recalculated values govern. No discrepancy was found for the frozen main IID numerical results.

## 3. Frozen confirmatory evidence

### 3.1 Protocol and experiment ID

- Protocol: `EXPERIMENTAL_PROTOCOL.md` v2.0.
- Confirmatory family: E1–E4, IID, seeds 43–52.
- Unit of analysis: seed.
- Pairing: A – B within the same seed, attack and IID partition structure.
- Primary endpoint: final round test accuracy.
- Secondary endpoint: final macro-F1 and other metrics.
- Statistical family: exactly 12 paired contrasts.
- Correction: Holm across exactly the 12 contrasts at α=0.05.
- Exact test: two-sided paired sign-flip permutation test, 2^10 sign assignments.
- Effect estimate: mean paired difference in percentage points.
- Bootstrap: paired seed resampling, 10,000 resamples, `numpy.default_rng(0)`, 95% percentile interval.
- Paired t interval: df=9 for n=10.
- Cohen's dz: mean paired difference divided by sample SD of differences.

The exact permutation convention is the implementation in `scripts/analyze_protocol_v2.py`: count sign assignments satisfying

`abs(mean(sign_j × d_j)) >= abs(mean(d)) - 1e-12`

and divide by 1024. The disputed label-flip/Multi-Krum–FedAvg p-value is 276/1024 = 0.26953125. It remains nonsignificant after Holm correction.

### 3.2 Main IID cell results

| Aggregator | Clean | Scaling ×10 | Sign-flip | Label-flip |
|---|---:|---:|---:|---:|
| FedAvg | 94.58 ± 0.26 | 29.91 ± 11.47 | 92.89 ± 0.34 | 94.46 ± 0.32 |
| Krum | 93.68 ± 0.51 | 93.82 ± 0.37 | 93.82 ± 0.37 | 93.82 ± 0.37 |
| Multi-Krum | 94.48 ± 0.28 | 94.51 ± 0.29 | 94.51 ± 0.29 | 94.51 ± 0.29 |

Values are mean ± sample SD, percentage accuracy over 10 seeds. These are additive percentage points, not relative percentage changes.

### 3.3 Confirmatory paired results

| Attack | Contrast | Mean difference, pp | Raw exact p | Holm p | Significant |
|---|---|---:|---:|---:|---|
| Scaling | Krum − FedAvg | +63.903 | 0.001953125 | 0.0234375 | yes |
| Scaling | Multi-Krum − FedAvg | +64.594 | 0.001953125 | 0.0234375 | yes |
| Scaling | Multi-Krum − Krum | +0.691 | 0.001953125 | 0.0234375 | yes |
| Sign-flip | Krum − FedAvg | +0.924 | 0.00390625 | 0.0234375 | yes |
| Sign-flip | Multi-Krum − FedAvg | +1.615 | 0.001953125 | 0.0234375 | yes |
| Sign-flip | Multi-Krum − Krum | +0.691 | 0.001953125 | 0.0234375 | yes |
| Label-flip | Krum − FedAvg | -0.640 | 0.001953125 | 0.0234375 | yes |
| Label-flip | Multi-Krum − FedAvg | +0.051 | 0.26953125 | 0.26953125 | no |
| Label-flip | Multi-Krum − Krum | +0.691 | 0.001953125 | 0.0234375 | yes |
| Clean | Krum − FedAvg | -0.904 | 0.001953125 | 0.0234375 | yes |
| Clean | Multi-Krum − FedAvg | -0.105 | 0.017578125 | 0.03515625 | yes |
| Clean | Multi-Krum − Krum | +0.799 | 0.001953125 | 0.0234375 | yes |

Eleven of twelve contrasts are significant after Holm correction. Statistical significance does not imply practical importance for every small difference.

## 4. Claim-to-evidence matrix

| Claim ID | Proposed manuscript statement | Evidence category | Experiment/seeds | Supporting artifacts | Statistical evidence | Limitations | Safe manuscript wording | Wording to avoid |
|---|---|---|---|---|---|---|---|---|
| C01 | FedAvg's final accuracy collapses under 10× model scaling in the tested IID MNIST federation. | CONFIRMATORY | E1–E4, IID, seeds 43–52 | `cell_summary.csv`, raw FedAvg scale summaries, `metrics.csv`, `RESULTS_ANALYSIS.md` | Clean 94.58%; scale 29.91%; attack impact approximately -64.67 pp | One MNIST dataset, 10 rounds, 20% malicious fraction, fixed scale implementation | “In this fixed IID MNIST protocol, FedAvg mean final accuracy fell from 94.58% to 29.91% under scaling.” | “FedAvg always collapses”; “universally vulnerable” |
| C02 | Krum and Multi-Krum remain highly accurate under the same scaling attack. | CONFIRMATORY | E1–E4, IID, seeds 43–52 | `cell_summary.csv`, raw Krum/Multi-Krum summaries | Krum 93.82%; Multi-Krum 94.51%; differences over FedAvg +63.903 and +64.594 pp | One dataset/configuration; tested non-adaptive attacks | “Under the Protocol-v2 scaling condition, both robust rules remained above 93.8% mean accuracy.” | “Krum/Multi-Krum guarantee Byzantine robustness” |
| C03 | Krum and Multi-Krum outperform FedAvg under sign flip in this confirmatory IID setting. | CONFIRMATORY | E1–E4, IID, seeds 43–52 | `confirmatory_tests.csv`, raw paired summaries | Krum +0.924 pp, p_holm=.0234; Multi-Krum +1.615 pp, p_holm=.0234 | Effect is small; sign-flip implementation fixed | “Both robust rules had small but significant mean advantages over FedAvg under sign flip.” | “Sign flip is neutralized”; “eliminates attack effect” |
| C04 | Label flipping produced small overall-accuracy differences. | CONFIRMATORY | E1–E4, IID, seeds 43–52 | `cell_summary.csv`, `confirmatory_tests.csv` | Krum–FedAvg -0.640 pp significant; MK–FedAvg +0.051 pp nonsignificant; MK–Krum +0.691 pp significant | Overall accuracy is a limited endpoint for targeted poisoning | “Overall accuracy differences were at or below 0.69 pp; MK–FedAvg was nonsignificant.” | “Label flipping had no effect”; “all aggregators are equivalent” |
| C05 | FedAvg showed a small descriptive increase in targeted 1→7 misclassification under label flip. | LIMITED | E1–E4, IID, seeds 43–52 | `attack_impact.csv`, targeted-flip fields in run summaries | FedAvg targeted flip rate approximately 0.57% versus 0.08% clean; descriptive | Secondary endpoint, no paired Holm family | “FedAvg showed a descriptive increase in targeted 1→7 confusion, while robust-rule counts showed little change.” | “Label flip was cured”; “targeted effect proves general robustness” |
| C06 | Clean Krum incurs a larger accuracy cost than Multi-Krum. | CONFIRMATORY | E1–E4, IID, clean arms, seeds 43–52 | `confirmatory_tests.csv`, `cell_summary.csv` | Krum -0.904 pp; MK -0.105 pp vs FedAvg; MK +0.799 pp vs Krum | Small practical clean-cost differences; fixed 10-round/10-client setting | “Clean Krum showed a mean 0.904 pp cost, while MK's mean cost was 0.105 pp versus FedAvg.” | “This ratio generalizes”; “Multi-Krum is always less costly” |
| C07 | Multi-Krum differed from Krum by positive accuracy in every tested attack and clean condition. | CONFIRMATORY | E1–E4, IID, seeds 43–52 | `confirmatory_tests.csv` | Differences: clean 0.799 pp, scaling 0.691 pp, sign-flip 0.691 pp, label-flip 0.691 pp | Differences were within ~1 pp; non-IID behavior may differ | “In the fixed IID confirmatory conditions, Multi-Krum exceeded Krum by 0.691–0.799 pp.” | “Multi-Krum dominates Krum generally” |
| C08 | IID Krum and Multi-Krum did not select designated malicious updates. | LIMITED | E1–E4, IID, 43–52 | `selection_summary.csv`, per-round `round_diagnostics.jsonl`, raw selection fields | 100/100 Krum and 600/600 MK selections clean/attacked; zero malicious selections in main IID | Mechanism only observed in IID fixed attacks and 10-round setting | “Across the IID main matrix, no designated malicious update was selected in the recorded diagnostics.” | “Never susceptible”; “universal Byzantine exclusion” |
| C09 | Under IID scaling/sign/label attacks, attack conditions produced identical Krum/Multi-Krum selections or model hashes. | LIMITED | IID, seeds 43–52 for attack-arm comparisons | `krum_identical_selection_check.csv`, round diagnostics | Several Krum/MK attack-arm comparisons have identical selections and final hashes | Identical selections/hashes do not prove universal algorithm equivalence; clean differed | “For the tested attack arms, several run pairs had identical recorded selections/final hashes.” | “The algorithms produce the same result under every attack” |
| C10 | Non-IID Dirichlet results differ from IID and should remain exploratory. | EXPLORATORY | E5, seeds 43–47 | `exploratory_noniid_tests.csv`, E5 summaries, selection_summary | 5 seeds; no Holm correction | Small n, predeclared exploratory matrix, data heterogeneity | “The 5-seed non-IID matrix is exploratory and showed different selection and accuracy behavior.” | “Confirmatory across heterogeneity”; “robustness established non-IID” |
| C11 | Non-IID Multi-Krum selected malicious updates for sign-flip and label-flip. | EXPLORATORY | E5, 43–47 | `selection_summary.csv`, selection diagnostics | 47/300 label-flip selections and 5/300 sign-flip selections malicious; 39/50 label-flip rounds and 5/50 sign-flip rounds | Five seeds, descriptive selection shares, no confirmatory multiplicity | “In the exploratory non-IID matrix, recorded malicious selections occurred in label-flip and sign-flip.” | “Multi-Krum is unreliable universally” |
| C12 | Malicious-fraction sensitivity effects vary at 10%, 20% and 30% designs. | EXPLORATORY | E7a, seeds 43–45 | `selection_summary.csv`, sensitivity summaries | 54 runs; fractions 0.1/0.3 and corresponding m/f | Three seeds, exploratory only | “The limited fraction-sensitivity matrix is exploratory and does not establish a general threshold.” | “The specified fraction guarantees failure/success” |
| C13 | Multi-Krum m sensitivity differs for m=2 and m=4. | EXPLORATORY | E7b, seeds 43–45 | sensitivity summaries and diagnostics | 24 runs; m=2 and m=4 | Three seeds, exploratory fixed-IID design | “The 24-run m-sensitivity matrix is exploratory and should not establish optimal m.” | “m=6 is proven optimal”; “m is validated universally” |
| C14 | C1/C2 shadow aggregates differ from C1 aggregates. | LIMITED | E6, pairs 43–45 | `pairs_summary.csv`, C1/C2 summary JSON and `counterfactual.jsonl` | 27 pairs; 54 runs; pair records marked artifact-valid | C1/C2 is per-round shadow evidence; no C2 downstream accuracy | “For the 27 matched pairs, shadow aggregates differed at round aggregate and selection diagnostics in the recorded evidence.” | “C2 resulted in better/worse accuracy” |
| C15 | C2 retraining improves or worsens final accuracy. | UNMEASURED | E6 | No C2 evaluated model-accuracy artifact | C2 shadow aggregate never loaded or evaluated | Accuracy remains unmeasured | “C2 downstream accuracy was not measured.” | “C2 improves”; “C2 degrades”; “C1/C2 proves net attack impact” |
| C16 | Repeated executions reproduce the campaign bitwise/numerically. | LIMITED | FedAvg label-flip s44; MK scale s43 | `reproducibility_check.csv`, original/repeat result directories | Round hashes and metrics identical; final accuracy exact for two repeats | Same-environment GPU reruns only | “Two same-environment reruns reproduced round hashes and final metrics exactly.” | “Cross-platform reproducibility”; “fully universal reproducibility” |
| C17 | Standard FedAvg/Krum/Multi-Krum implementations are a novel defense contribution. | UNSUPPORTED | N/A | Existing implementation and protocol | No novel defense algorithm established | These are standard comparative baselines/rules | “The contribution is an empirical and methodological evaluation platform.” | “Novel Byzantine defense”; “proposed robust algorithm” |
| C18 | Tested evidence proves general Byzantine robustness or universal attack resistance. | UNSUPPORTED | All | Protocol threat model, 12 confirmatory results, exploratory diagnostics | Evidence limited to fixed attacks, MNIST, 10 clients, 20% main fraction | Non-adaptive fixed attacks; no adaptive or formal guarantee | “The evidence demonstrates behavior in the specified MNIST simulation only.” | “Byzantine-robust”; “universal security”; “guarantees protection” |

## 5. Research contribution

### Empirical contribution

A seed-aligned, fixed-parameter comparison of FedAvg, Krum and Multi-Krum across clean, model-scaling, sign-flipping and label-flipping conditions in a 10-client MNIST federation.

### Methodological contribution

A frozen protocol defining:

- fixed train/validation/test split;
- fixed IID and exploratory non-IID partitions;
- paired seed analysis;
- exact sign-flip permutation tests;
- Holm correction;
- percentile bootstrap and paired-t intervals;
- C1/C2 counterfactual execution records;
- explicit source, dataset, configuration and run provenance fields.

### Implementation and diagnostic contribution

The available code implements run provenance, per-round diagnostics, configuration validation, source/dataset manifests and reproducibility checks. These are engineering and diagnostic capabilities. They should not be conflated with a novel cryptographic or Byzantine-resilient algorithm.

## 6. Manuscript limitations

The manuscript must include the following limitations, not as generic future work but in the main Limitations section:

1. **Dataset scope:** only MNIST.
2. **Model scope:** one small CNN and one fixed training budget.
3. **Federation scope:** 10 clients, synchronous full participation and 10 rounds.
4. **Attack scope:** non-adaptive model scaling by ×10, sign flip and label flip 1→7.
5. **Malicious fraction:** main confirmatory fraction 20%; 10% and 30% are exploratory sensitivity analyses.
6. **Confirmatory/exploratory separation:** IID E1–E4 seeds 43–52 are confirmatory; E5/E7 are exploratory.
7. **No fixed equivalence margin:** protocol v2.0 does not predeclare an equivalence margin.
8. **No adaptive malicious-client behavior:** the threat model is fixed and non-colluding beyond shared attack rules.
9. **No secure aggregation, privacy or formal defense guarantee:** protocol scope is simulation and diagnostics only.
10. **C2 downstream accuracy:** C2 shadow aggregate accuracy is unmeasured.
11. **Reproducibility:** only two same-environment reruns; no cross-platform claim.
12. **Krum/Multi-Krum equivalence:** identical selection/hash observations are limited to the tested attack arms and rounds.
13. **Git provenance:** no genuine project checkout or release commit was found; exact Git branch, HEAD and baseline ancestry remain unavailable.
14. **Missing documents:** `FINAL_RESEARCH_PAPER.md` and `FINAL_TEST_REPORT.md` are absent from the supplied release; available manuscripts/reports are historical or incomplete alternatives.
15. **Source manifest scope:** source-manifest hashes are content fingerprints and are not Git commit identity; the run source hash could not be linked to a verified campaign checkout commit.
16. **Single GPU:** campaign hardware and software details are fixed to the recorded environment; cross-hardware numerical identity is not claimed.

## 7. Recommended manuscript structure

### Title

Propose: **A Comparative Empirical Study of FedAvg, Krum, and Multi-Krum under Scaling, Sign-Flipping, and Label-Flipping Attacks in an MNIST Federation**

Avoid: “SecureFL”, “Byzantine robust”, or “defensive guarantees” in the title.

### 1. Abstract

Required evidence:

- MNIST, 10 clients, 10 rounds, IID seed 43–52.
- Three aggregators and three attacks plus clean.
- One key result: scaling separates FedAvg (29.91%) from Krum (93.82%) and Multi-Krum (94.51%).
- One key sign-flip result and one key label-flip result.
- Exact 11/12 Holm outcome.
- Explicit limitation that this is a fixed simulation and does not establish general robustness.

### 2. Introduction

Evidence:

- motivation for comparative robustness evaluation;
- no claim of a novel defense;
- research question and contribution statements.

### 3. Related Work

Evidence:

- use only verified bibliography entries available in `research/REFERENCES.bib` or other locally verified references.
- do not invent or add citations in this freeze.
- distinguish historical code/method precedents from this evaluation.

### 4. Problem Formulation and Threat Model

Evidence:

- 10 clients, 20% malicious main fraction, non-adaptive fixed attacks;
- honest server; no secure aggregation or privacy guarantee;
- sign, scaling and label transformations exactly as Protocol v2.0;
- full participation and assumed Byzantine count f=2.

### 5. Methodology

Evidence:

- train/validation/test split;
- MNISTCNN architecture;
- SGD, lr=.01, batch 64, 1 local epoch, 10 rounds;
- IID and exploratory non-IID partition definitions;
- per-round diagnostics and counterfactual implementation.

### 6. Experimental Protocol

Evidence:

- frozen v2.0 parameters;
- main IID 120 runs, seeds 43–52;
- E5/E7 exploratory counts;
- C1/C2 pair design and its 54 C1/C2 run roots;
- reproducibility reruns;
- no equivalence margin;
- no post hoc exclusions.

### 7. Results

Required evidence:

- cell summary table;
- scaling/sign/label/clean paired contrasts;
- macro-F1 as secondary endpoint;
- selection evidence;
- C1/C2 aggregate findings without C2 accuracy claims;
- exploratory non-IID/sensitivity results clearly separated.

### 8. Statistical Analysis

Required evidence:

- exact sign-flip permutation convention and 276/1024 disputed p-value;
- all 12 comparisons and Holm correction;
- Cohen's dz;
- paired t intervals;
- bootstrap count/seed/percentile method;
- significance versus practical effect explanation.

### 9. Discussion

Required evidence:

- mechanism suggested by raw update norm/distance and selection diagnostics;
- limits of identical attack-arm selections/hashes;
- label-flip distinction: overall accuracy versus targeted confusion;
- no generalization beyond fixed experiment.

### 10. Limitations

Use all limitations listed in Section 6. Place provenance limitations directly in the main limitations, not only as future work.

### 11. Reproducibility and Availability

Evidence:

- run directories and diagnostics;
- configuration manifest;
- dataset/source manifest fields;
- two same-environment reruns;
- missing Git checkout and final report documents.

Avoid claiming bitwise cross-platform reproducibility.

### 12. Conclusion

Safe conclusion:

> In a fixed 10-client MNIST IID simulation, Krum and Multi-Krum showed measured advantages over FedAvg under scaling and sign-flipping attacks and maintained recorded malicious-exclusion behavior. These findings describe the tested configuration only and do not establish universal Byzantine robustness or generalization to other datasets and attacks.

### 13. References

Use locally verified bibliography only. Do not fabricate references.

## 8. Publication readiness assessment

| Area | Status | Rationale |
|---|---|---|
| Scientific result readiness | READY WITH LIMITATIONS | Raw data and independent recalculation support a cautious core empirical result. Scope and C2/exploratory limits remain explicit. |
| Statistical verification readiness | READY WITH LIMITATIONS | All 12 paired tests, Holm, dz and t intervals are verified. Bootstrap is reproducible from implementation and protocol. The disputed p convention is fully documented. |
| Methodological clarity | READY WITH LIMITATIONS | Protocol v2.0 is explicit. Source/release identity and missing final report documents prevent full release confidence. |
| Reproducibility readiness | READY WITH LIMITATIONS | Two same-environment repeats and run hashes are established; cross-platform reproducibility is not. |
| Source/release provenance readiness | BLOCKED | No project Git checkout or release commit; final Git identity and run source hash mapping remain unavailable. |
| Manuscript readiness | NOT READY | The exact final paper and test report are missing, and provenance limitations remain unresolved. A complete paper draft may still be prepared only as a clearly qualified draft. |
| Overall publication readiness | NOT READY | Central evidence is strong enough for drafting, but unresolved Git identity and missing release documents prevent final publication submission. |

## 9. Discrepancy and wording freeze

No meaningful numerical discrepancy was found between raw summaries and project-generated confirmatory tables.

Required wording distinctions:

- report differences in percentage points, not relative percent changes;
- report `n=10` paired sign-flip permutation tests and Holm correction across exactly 12 comparisons;
- report exact p=0.26953125 for label-flip/Multi-Krum–FedAvg rather than silently changing conventions;
- use “under the fixed IID MNIST configuration” for robustness claims;
- use “malicious update was not selected in recorded runs” rather than “malicious client cannot be selected”;
- use “C1/C2 shadow aggregate differences” rather than “C2 accuracy improvement”; 
- use “same-environment reproducibility” rather than “cross-platform reproducibility”;
- use “empirical/methodological implementation evaluation” as the defensible contribution.

## 10. Change-control confirmation

- Protocol v2.0 was not modified.
- Source code and experiment configurations were not modified.
- No experiment was rerun.
- No original output or report was regenerated.
- No historical report was overwritten.
- No package was installed or environment changed.
- No commit or push was performed.
- No missing source history or paper document was invented or replaced.

**Phase 4 report path:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release\docs\PHASE4_MANUSCRIPT_EVIDENCE_FREEZE.md`
