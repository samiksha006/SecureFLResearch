# SecureFLResearch — Phase 3: Independent Statistical Evidence Reconciliation

**Audit date:** 2026-12-08  
**Scope:** Protocol v2.0 confirmatory IID statistical analysis  
**Change mode:** Read-only audit and reconciliation

## 1. Executive summary

**Overall status: VERIFIED WITH LIMITATIONS**.

- All 12 confirmatory paired comparisons were independently reproduced from raw `summary.json` files using seed alignment 43–52.
- Every 12-result mean paired difference, sample SD, Cohen's dz, paired t interval, bootstrap interval and Holm-adjusted p-value matched the existing `confirmatory_tests.csv` at the displayed precision.
- The exact sign-flip permutation convention used by `scripts/analyze_protocol_v2.py` is established and reproduced. For label-flip, Multi-Krum minus FedAvg, the implementation result is **276/1024 = 0.26953125**.
- Holm correction matched every result: 11 of 12 contrasts were significant at familywise α=0.05.
- Bootstrap intervals are reproducible from the documented implementation: seed-paired resampling of 10 paired seed differences, 10,000 resamples, NumPy `default_rng(0)`, percentile 2.5th/97.5th percentiles.
- The only limitation is that the run-level source/Git identity remains outside this statistical reconciliation, as documented in the Phase 2 report.

## 2. Exact input files and data sources

Primary source documents:

- `EXPERIMENTAL_PROTOCOL.md`
- `RESULTS_ANALYSIS.md`
- `docs/FINAL_RESEARCH_EVIDENCE_AUDIT.md`
- `reports/protocol_v2/confirmatory_tests.csv`
- `reports/protocol_v2/cell_summary.csv`
- `scripts/analyze_protocol_v2.py`

Raw source of truth:

- 120 main IID run summaries under `results_v2/`
- each summary's `final_metrics.accuracy`
- seed set 43–52

The paired observations were formed only from runs with matching aggregator, attack and seed. No missing-value fill, missing-run substitution or exploratory row was used.

## 3. Statistical conventions and formulas

### 3.1 Paired difference

For aggregator A, aggregator B and seed s:

`d_s = 100 × (accuracy(A,s) − accuracy(B,s))`

This expresses the paired difference in percentage points.

The confirmatory family contains:

- four attack conditions: clean, scaling, sign-flip, label-flip;
- three contrasts per condition: Krum–FedAvg, Multi-Krum–FedAvg, Multi-Krum–Krum;
- 12 contrasts total;
- 10 paired observations per contrast.

### 3.2 Exact sign-flip permutation test

Under the null hypothesis, each paired difference is exchangeable in sign. Equivalently, for the null distribution, each observed difference has the same probability of being multiplied by +1 or -1.

The test statistic is:

`T(signs) = abs(mean(sign_j × d_j))`

The observed statistic is:

`T_obs = abs(mean(d))`

There are 2^10 = 1,024 assignments: all combinations of +1 and -1.

The implementation used by `scripts/analyze_protocol_v2.py` counts an assignment when:

`abs(mean(sign_j × d_j)) >= T_obs - 1e-12`

The two-sided exact p-value is:

`p = count / 1024`

The `1e-12` subtraction avoids floating-point boundary artifacts for assignments with a statistic numerically equal to the observed statistic. Ties or exact-zero differences are included in the null-distribution extreme count rather than dropped. With no normality assumption, the minimum two-sided p-value is 2/1024 = 0.001953125. This is the permutation-test floor for 10 observations.

### 3.3 Holm correction

Given raw p-values, comparisons are sorted ascending. At rank i, starting at zero:

`q_i = max(previous_running_value, (12 - i) × p_i)`

The adjusted values are capped at 1 and enforced monotonically. The implementation sets:

`p_holm = min(1, running_value)`

Significance is `p_holm < 0.05`.

### 3.4 Paired mean, SD, effect size and t interval

For paired differences d with n=10:

- mean `d_bar = sum(d)/n`
- sample SD `s_d = sqrt(sum((d-d_bar)^2)/(n-1))`
- Cohen's dz `d_bar/s_d`
- degrees of freedom `n-1 = 9`
- paired t interval `d_bar ± t(0.975,9) × s_d/sqrt(n)`

`scipy.stats.t.ppf(0.975,9)` was used by the source implementation. The independently reproduced critical value was 2.262157162798205.

### 3.5 Bootstrap

The implementation is explicit in `scripts/analyze_protocol_v2.py`:

- resampling unit: paired seed difference observations;
- resampling method: sampling rows with replacement;
- replicates: 10,000;
- random seed: 0;
- RNG: `numpy.random.default_rng(0)`;
- method: percentile bootstrap;
- confidence level: 95%, with 2.5th and 97.5th percentiles.

## 4. All 12 independently reproduced permutation tests

| Attack | Contrast | Mean diff (pp) | Raw p | Holm p | Holm decision | Cohen dz |
|---|---|---:|---:|---:|---|---:|
| Scaling | Krum − FedAvg | 63.903 | 0.001953125 | 0.0234375 | Significant | 5.611849 |
| Scaling | Multi-Krum − FedAvg | 64.594 | 0.001953125 | 0.0234375 | Significant | 5.632814 |
| Scaling | Multi-Krum − Krum | 0.691 | 0.001953125 | 0.0234375 | Significant | 1.649352 |
| Sign-flip | Krum − FedAvg | 0.924 | 0.00390625 | 0.0234375 | Significant | 2.126627 |
| Sign-flip | Multi-Krum − FedAvg | 1.615 | 0.001953125 | 0.0234375 | Significant | 8.131095 |
| Sign-flip | Multi-Krum − Krum | 0.691 | 0.001953125 | 0.0234375 | Significant | 1.649352 |
| Label-flip | Krum − FedAvg | -0.640 | 0.001953125 | 0.0234375 | Significant | -1.396594 |
| Label-flip | Multi-Krum − FedAvg | 0.051 | 0.26953125 | 0.26953125 | Not significant | 0.368391 |
| Label-flip | Multi-Krum − Krum | 0.691 | 0.001953125 | 0.0234375 | Significant | 1.649352 |
| Clean | Krum − FedAvg | -0.904 | 0.001953125 | 0.0234375 | Significant | -2.067496 |
| Clean | Multi-Krum − FedAvg | -0.105 | 0.017578125 | 0.03515625 | Significant | -1.001895 |
| Clean | Multi-Krum − Krum | 0.799 | 0.001953125 | 0.0234375 | Significant | 1.926504 |

## 5. Holm correction verification

The independent 12-p-value family was sorted and adjusted with the step-down method. The smallest raw p-values were 0.001953125 and 0.00390625. The largest raw p-value was 0.26953125. After Holm adjustment:

- 11 of 12 adjusted p-values were below 0.05.
- `label_flip, Multi-Krum − FedAvg` remained 0.26953125.
- Adjusted p-values were monotonic.
- Capping never removed the monotonic structure.
- Every raw p, adjusted p and significance result matched `reports/protocol_v2/confirmatory_tests.csv`.

The Holm family consisted of all 12 confirmatory IID comparisons. No exploratory non-IID or sensitivity comparison was included.

## 6. Paired effect-size and confidence-interval verification

| Attack | Contrast | Mean diff (pp) | SD diff | Cohen dz | 95% paired-t interval | 95% bootstrap interval |
|---|---|---:|---:|---:|---|---|
| Scaling | Krum − FedAvg | 63.903 | 11.387156 | 5.611849 | [55.757120, 72.048880] | [57.064825, 70.386175] |
| Scaling | Multi-Krum − FedAvg | 64.594 | 11.467447 | 5.632814 | [56.390683, 72.797317] | [57.734000, 71.181200] |
| Scaling | Multi-Krum − Krum | 0.691 | 0.418952 | 1.649352 | [0.391300, 0.990700] | [0.455000, 0.947000] |
| Sign-flip | Krum − FedAvg | 0.924 | 0.434491 | 2.126627 | [0.613184, 1.234816] | [0.649000, 1.155025] |
| Sign-flip | Multi-Krum − FedAvg | 1.615 | 0.198620 | 8.131095 | [1.472916, 1.757085] | [1.498000, 1.729000] |
| Sign-flip | Multi-Krum − Krum | 0.691 | 0.418952 | 1.649352 | [0.391300, 0.990700] | [0.455000, 0.947000] |
| Label-flip | Krum − FedAvg | -0.640 | 0.458258 | -1.396594 | [-0.967818, -0.312182] | [-0.926000, -0.393000] |
| Label-flip | Multi-Krum − FedAvg | 0.051 | 0.138440 | 0.368391 | [-0.048034, 0.150034] | [-0.032000, 0.127000] |
| Label-flip | Multi-Krum − Krum | 0.691 | 0.418952 | 1.649352 | [0.391300, 0.990700] | [0.455000, 0.947000] |
| Clean | Krum − FedAvg | -0.904 | 0.437244 | -2.067496 | [-1.216785, -0.591214] | [-1.178000, -0.670000] |
| Clean | Multi-Krum − FedAvg | -0.105 | 0.104801 | -1.001895 | [-0.179970, -0.030030] | [-0.165000, -0.043999] |
| Clean | Multi-Krum − Krum | 0.799 | 0.414741 | 1.926504 | [0.502312, 1.095688] | [0.570000, 1.053025] |

The independent recalculation matched all 12 displayed values in `confirmatory_tests.csv`:

- paired mean differences: exact match;
- paired sample SDs: exact match to double precision;
- Cohen's dz: exact match to at least six decimal places;
- paired t intervals: exact match to the displayed precision;
- bootstrap intervals: exact match to the displayed precision for seed 0 and 10,000 resamples.

## 7. Bootstrap reproducibility assessment

**Status: VERIFIED**.

The bootstrap settings are fully available in `scripts/analyze_protocol_v2.py` and `EXPERIMENTAL_PROTOCOL.md §10`. Independent recalculation reproduced all 12 bootstrap intervals exactly.

No bootstrap modifications or sensitivity reruns were needed. The bootstrap is a percentile interval over resamples of the 10 paired seed differences. It does not increase the permutation-test evidence and should not be described as a new independent statistical family.

## 8. Detailed explanation of the disputed p-value

The disputed comparison is label-flip, Multi-Krum minus FedAvg.

The ten paired percentage-point differences, in seed 43–52 order, are:

`[0.19, 0.16, 0.15, -0.16, 0.13, 0.08, 0.15, 0.08, -0.13, -0.14]`

Mean difference: 0.051 percentage points.

The exact source implementation is:

- compute `observed = abs(diffs.mean())`;
- enumerate all 1,024 sign assignments;
- compute `abs((diffs × signs).mean())`;
- count if the result is at least `observed - 1e-12`;
- divide by 1,024.

Using this implementation, the count is 276, giving:

**276/1024 = 0.26953125**.

This is the value in `confirmatory_tests.csv` and is therefore the declared implementation convention.

A second convention that computes `abs(sum(sign_j × d_j)) >= abs(sum(d_j))` without the epsilon and uses strict floating-point equality yielded 272/1024 = 0.265625 in this independent run. That convention is not the source implementation. It was not used to replace the original result.

The approximate earlier 0.2617–0.2695 range can arise from a different sign-enumeration boundary condition or floating-point/statistical-package implementation. It is not the convention implemented in `scripts/analyze_protocol_v2.py`; no exact alternative convention was needed to reconcile the primary result. At the 12-family α=0.05 level, the result remains nonsignificant in the 276/1024 and nearby convention variants.

## 9. Scientific interpretation and hypothesis assessment

### H1: model-poisoning robustness

**Supported for this IID MNIST, 10-seed tested setting.**

- Scaling: Krum–FedAvg +63.903 pp and Multi-Krum–FedAvg +64.594 pp, both highly significant.
- Sign-flip: Krum–FedAvg +0.924 pp and Multi-Krum–FedAvg +1.615 pp, both significant.
- Multi-Krum–Krum differences were also significant, but this is not evidence that either aggregator is uniformly superior outside the tested setting.

### H2: clean cost

**Supported.**

- Krum–FedAvg is -0.904 pp; this small but statistically significant cost is consistent with selecting one update.
- Multi-Krum–FedAvg is -0.105 pp, also significant but much smaller than Krum's cost.
- Practical interpretation is stronger for scaling than for the small clean difference.

### H3: targeted label flip

**Partially supported.**

- Multi-Krum–FedAvg is only +0.051 pp and is not significant; its t interval and bootstrap interval include 0.
- Krum–FedAvg is -0.640 pp and is significant; this is still a modest mean difference in the metric scale.
- Multi-Krum–Krum is +0.691 pp and significant, but this should not be described as universal robustness.
- The targeted source-class recall/flip rate should remain descriptive and was not a confirmatory 12-comparison endpoint.

### Statistical versus practical significance

A significant permutation result with a very small observed difference may have limited practical impact. Conversely, a nonsignificant result does not establish equivalence. The 63.903 and 64.594 percentage-point scaling effects are both practically and statistically large. The 0.051 percentage-point label-flip effect is small and inconclusive. The clean -0.105 percentage-point Multi-Krum effect is small despite statistical significance. Cohen's dz must be interpreted cautiously because paired dz is standardized to within-seed variability and can be very large in low-variance paired observations.

## 10. Discrepancy register

| ID | Severity | Description | Status | Resolution |
|---|---|---|---|---|
| S-01 | Medium | Label-flip/Multi-Krum–FedAvg p-value discrepancy discussed in prior audit | **VERIFIED** | Source convention enumerates 1,024 sign assignments with `observed - 1e-12`, yielding 276/1024 = 0.26953125. |
| S-02 | Low | Bootstrap settings could appear undocumented | **VERIFIED** | Settings are explicit in protocol and implementation; 10,000 resamples, seed 0, percentile 95%. |
| S-03 | Low | Alternative approximate permutation results | **UNRESOLVED** | The source convention is established, but a 0.2617-style implementation cannot be mapped to a preserved historical script or separate evidence. It does not change the primary source result or significance decision. |
| S-04 | Medium | Statistical reproducibility cannot establish source/Git provenance | **UNRESOLVED** | This is separate from Phase 2 and remains unresolved as release/Git provenance. |

## 11. Change-control confirmation

- Protocol v2.0 was not modified.
- Existing configurations were not modified.
- No experiment was rerun.
- No result directory was regenerated.
- No existing CSV, JSON, YAML, manifest, figure or report was overwritten.
- No source or analysis script was modified.
- No package or environment was installed or changed.
- No Git operation that changes repository state was performed.
- The temporary independent calculation used only session-state temporary storage and did not replace project artifacts.

**Phase 3 report path:** `C:\Users\samik\Downloads\SecureFLResearch-1-completion-research-release\SecureFLResearch-1-completion-research-release\docs\PHASE3_STATISTICAL_RECONCILIATION.md`
