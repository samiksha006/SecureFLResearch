# 1. Title

Evaluating FedAvg, Krum, and Multi-Krum under Model-Scaling, Sign-Flipping, and Label-Flipping Attacks in a Controlled MNIST Federation

**Research release:** SecureFLResearch v0.3.0, Protocol v2.0  
**Evidence status:** publication-oriented submission draft with explicit provenance and reproducibility limitations

## 2. Abstract

Federated learning enables multiple institutions to train a shared model without exchanging local training records, but its distributed nature also exposes the server to updates from faulty or malicious participants. Aggregation rules are therefore central to both optimization and adversarial resilience. This study evaluates FedAvg, Krum, and Multi-Krum in a fixed, synchronous ten-client MNIST federation under clean conditions and three explicitly defined update attacks: model scaling, sign flipping, and targeted label flipping. Protocol v2.0 was frozen before data collection and prespecifies a 55,000-image training pool, a 5,000-image validation split, a 10,000-image test set, ten communication rounds, one local epoch, a batch size of 64, learning rate 0.01, full participation, and seeds 43–52 for the confirmatory IID matrix. Paired accuracy differences were tested by exact sign-flip permutation tests, Holm-corrected across 12 confirmatory contrasts, and accompanied by paired effect sizes and percentile bootstrap and paired-t confidence intervals.

Across ten IID seeds, final test accuracy was 94.580% for FedAvg, 93.676% for Krum, and 94.475% for Multi-Krum when clean. Under 10× model scaling, FedAvg fell to 29.914%, while Krum and Multi-Krum remained at 93.817% and 94.508%, respectively. The paired scaling advantages were 63.903 percentage points for Krum minus FedAvg and 64.594 percentage points for Multi-Krum minus FedAvg. Sign-flip advantages were smaller but significant: +0.924 percentage points for Krum minus FedAvg and +1.615 percentage points for Multi-Krum minus FedAvg. Under label flip, Krum minus FedAvg was -0.640 percentage points and significant, while Multi-Krum minus FedAvg was +0.051 percentage points and nonsignificant (exact p = 0.26953125 with the source implementation's 1e-12 boundary convention). Eleven of 12 confirmatory contrasts remained significant after Holm correction.

Diagnostic evidence showed no recorded selection of designated malicious updates in the main IID matrix. The three attack types can nevertheless induce identical final models and client selections for some Krum and Multi-Krum runs because the attacks are excluded by the same distance-based selection process. This does not establish universal Byzantine robustness: the exploratory non-IID and sensitivity studies had different selection behavior, C1/C2 shadow aggregates were measured but C2 downstream accuracy was not, and only two same-environment reruns assessed reproducibility. The defensible contribution is an empirical, methodological, implementation-level, and diagnostic evaluation of established aggregation methods in a precisely defined and frozen simulation protocol, not a new aggregation algorithm or a claim of real-world security.

## 3. Keywords

federated learning; Byzantine robustness; FedAvg; Krum; Multi-Krum; model poisoning; sign flipping; label flipping; MNIST; permutation testing

## 4. Introduction

Federated learning permits several institutions to contribute to a shared model while retaining raw local records [1, 9]. The server combines locally trained updates rather than centrally pooling the institutions' data. This architecture can reduce data movement and create a basis for privacy-preserving collaboration, but it shifts operational risk to communication and aggregation. A participant may transmit an erroneous update because of hardware failure, a corrupt local process, heterogeneous data, or deliberate poisoning. Because the server generally cannot observe raw training data, aggregation can become the principal mechanism for separating useful and harmful updates.

Federated averaging (FedAvg) is a widely used baseline that calculates a sample-weighted mean of client updates [1]. It is simple and effective under ordinary heterogeneity, but a single extreme update can strongly influence the aggregate. Krum and Multi-Krum instead use pairwise update distances to select a representative or a set of representative updates [3]. These methods are attractive for adversarial evaluation because their behavior can be inspected through round-level selections and update norms.

The purpose of this study is not to introduce a new defense, claim formal Byzantine guarantees, or optimize a robust aggregator. Instead, it asks whether three established aggregators exhibit distinguishable empirical behavior under a fixed set of simulated attack conditions and whether that behavior is statistically reproducible within the frozen evaluation protocol. The project combines controlled MNIST training, matched partitions and seeds, explicit attack definitions, per-round diagnostics, and an independently reconciled statistical analysis. The resulting evidence is strong enough to support limited comparative conclusions about this simulation, but too narrow to establish real-world robustness across institutions, datasets, models, or adaptive adversaries.

## 5. Research Motivation and Problem Formulation

### 5.1 Secure multi-institution learning

A federated learning server receives model states or gradients from client participants. Let $w_t$ denote the global model at round $t$, and let $w_i^{t+1}$ denote the locally updated model submitted by client $i$. An update can be represented as

$$\Delta_i^{t+1}=w_i^{t+1}-w_t.$$

For honest clients, $w_i^{t+1}$ is obtained from local optimization over a local partition. The server constructs $w_{t+1}$ from the submitted updates. The desired behavior is for the aggregate to preserve a training signal while limiting the influence of malformed or adversarial submissions.

This problem is different from centralized learning in several respects:

1. the server does not inspect raw client records;
2. honest clients can differ substantially in data distributions;
3. update magnitudes and directions vary with the clients' local optimization trajectories;
4. malicious identities are generally not known to the server;
5. communication, partial participation and local nondeterminism can obscure measurement.

These constraints make controlled experimental evaluation important, but they also require conservative interpretation. A testbed can demonstrate what happened under specified attacks; it cannot establish an operational guarantee.

### 5.2 Adversarial update behavior

We evaluate three adversarial update transformations:

- **Model scaling** multiplies a malicious client's honest local update by 10 before applying it to the round-start model.
- **Sign flipping** reverses a malicious client's local update.
- **Label flipping** retains the local data features but changes class 1 labels to class 7 during local training.

These attacks have differing effects on update geometry and downstream decision behavior. Scaling produces large update norms. Sign flipping produces a reversed direction. Label flipping alters local empirical objectives and is therefore not an update-vector transformation independent of the data.

The threat model is fixed and non-adaptive. Malicious clients do not observe other clients' updates, they do not collude beyond sharing the same attack rule, and designated identities are fixed for the whole run. The server is honest and has no cryptographic secure aggregation or formal privacy mechanism. The experiment consequently measures aggregation behavior under specified simulation threats, not security in a deployed system.

## 6. Related Work

FedAvg introduced communication-efficient averaging of local model updates [1]. Subsequent work studied heterogeneous local objectives and showed that standard averaging can interact poorly with differing client optimization trajectories [2].

Distance-based Byzantine-robust optimization includes Krum and Multi-Krum [3]. Yin et al. described coordinate-wise robust estimators for distributed learning [4], and El Mhamdi, Guerraoui, and Rouault studied broader vulnerabilities of distributed learning [8]. These methods are grounded in assumptions about update distributions and bounds on Byzantine participants, so empirical behavior can differ substantially from assumptions under high heterogeneity or adaptive attacks.

Attack literature includes optimization-aware model poisoning and inner-product manipulation [5, 6], local model poisoning [7], and data poisoning [10]. The BIBLIOGRAPHY used here is limited to entries verifiably represented in the project bibliography and related-work material. The present study does not implement or claim to reproduce adaptive optimization-aware attacks.

A comprehensive survey by Kairouz and colleagues characterizes federated learning, heterogeneity, privacy and open problems [9]. The survey perspective reinforces why a narrow experimental campaign should not be generalized to every setting that uses federated learning.

## 7. Research Questions and Contributions

### 7.1 Research questions

The confirmatory IID research questions are:

1. How does final test accuracy differ among FedAvg, Krum and Multi-Krum under scaling, sign-flip and label-flip attacks?
2. What is the clean-condition cost of distance-based aggregation?
3. Are paired differences in accuracy consistent across seeds 43–52 after multiplicity correction?
4. Do Krum and Multi-Krum exclude designated malicious updates in the recorded IID diagnostics?
5. Do exploratory non-IID partitions and sensitivity conditions alter performance or selection behavior?

### 7.2 Contribution

The contribution is empirical, methodological and diagnostic:

- **Empirical:** it provides a fixed, ten-seed comparison of three established aggregation rules under a standardized model-poisoning matrix.
- **Methodological:** it freezes the data split, random streams, endpoint, attack definitions, 12-comparison confirmatory family and multiplicity correction before collecting the experimental conclusions.
- **Implementation:** it records source, dataset, configuration, per-round selection and model-state provenance in run-level artifacts.
- **Diagnostic:** it connects final accuracy, per-round Krum scores, selected client IDs, submitted update norms and C1/C2 shadow aggregates to understand where observed differences arise.

This work does not introduce a novel robust aggregation algorithm. It should not be cited as evidence of a universally secure implementation of FedAvg, Krum or Multi-Krum.

## 8. Background and Aggregation Algorithms

### 8.1 FedAvg

FedAvg computes a sample-count-weighted mean of submitted client models [1]. For local sample counts $n_i$, the aggregate is

$$w_{t+1}=\frac{\sum_i n_i w_i^{t+1}}{\sum_i n_i}.$$

FedAvg is therefore sensitive to an update whose model state or norm is sufficiently extreme. It provides no Byzantine guarantee and is included as the standard baseline.

### 8.2 Krum

For every submitted update $\Delta_i$, Krum calculates the sum of squared distances to the closest $n-f-2$ other updates. The update with the lowest score is selected:

$$\operatorname{Krum}(\{\Delta_i\})=\Delta_{i^*},$$

where

$$i^*=\arg\min_i \sum_{j\in N(i)}\lVert\Delta_i-\Delta_j\rVert^2.$$

In Protocol v2.0, $n=10$ and $f_{assumed}=2$, so $n-f-2=6$. Krum submits the selected client update as the update for the next global state.

### 8.3 Multi-Krum

Multi-Krum averages the $m$ lowest-scoring updates. The primary Protocol-v2 value is $m=6$. With $n=10$ and $f_{assumed}=2$, this satisfies the configured feasibility bound $1\le m\le n-f-2$.

Unlike Krum, Multi-Krum includes six updates rather than one. This can reduce the clean-condition cost of discarding honest participants, while the same distance-based assumptions determine which updates enter the mean.

## 9. Threat Model and Attack Definitions

The server is assumed honest. Every main IID run has ten participating clients and two designated malicious identities for attacked conditions. The server's assumed Byzantine count is $f_{assumed}=2$ in every condition, including clean conditions. Malicious identities are reproducibly sampled for the run seed and remain fixed across rounds.

### Attack definitions

| Attack | Malicious update | Intended effect |
|---|---|---|
| Clean | No malicious client | Measures aggregator cost and convergence in the honest federation |
| Scaling | $w_t+10\Delta_i$ | Boosts the magnitude of the submitted local update |
| Sign flip | $w_t-\Delta_i$ | Reverses the honest update direction |
| Label flip | Train locally after replacing class 1 labels with class 7 | Alters local training and the resulting model update |

The scaling factor is 10, and the label-flip source and target are classes 1 and 7, respectively.

Attack realizations are non-adaptive: attackers do not observe or optimize against the other clients' submitted updates during a round. They do not possess a cryptographic or server-side advantage. The experiments therefore test a specific, explicit update-poisoning threat model rather than adaptive state-of-the-art attacks.

## 10. Proposed Experimental Evaluation Framework

The Protocol-v2 framework combines a frozen matrix, per-run provenance and round diagnostics.

The main IID matrix contains 120 runs:

- 3 aggregators;
- 4 attack conditions;
- 10 seeds from 43 through 52.

Additional planned components include:

- E5: 60 non-IID runs with Dirichlet $\alpha=0.5$;
- E6: 27 C1/C2 counterfactual pairs, 54 run directories;
- E7a: 54 malicious-fraction sensitivity runs;
- E7b: 24 Multi-Krum $m$ sensitivity runs;
- 2 reproducibility reruns.

The experimental framework requires full participation in the main IID matrix. A run records the source hash, configuration hash, dataset and split identities, seed, attacker identities, round metrics, update norms, Krum scores, selected clients, malicious participation, global-state hashes and execution status.

## 11. Dataset and Experimental Configuration

MNIST was described as loaded through torchvision in the recorded protocol. The protocol specifies 55,000 training examples, 5,000 validation examples and 10,000 official test examples. The validation indices are selected with `numpy.random.default_rng(0)` and are fixed across runs. The protocol specifies that the test file is not used to tune or select a model. The release contains a dataset identity manifest and recorded hashes, but the corresponding MNIST artifact files were unavailable in the inspected environment, so the original dataset bytes could not be independently verified.

| Configuration item | Value |
|---|---|
| Data | MNIST |
| Training pool | 55,000 |
| Validation | 5,000 |
| Test | 10,000 |
| Clients | 10 |
| Participation | 10 of 10 |
| Rounds | 10 |
| Local epochs | 1 |
| Batch size | 64 |
| Optimizer | SGD |
| Learning rate | 0.01 |
| Momentum | 0 |
| Assumed Byzantine count | 2 |
| Multi-Krum m | 6 |
| IID seeds | 43–52 |
| Preprocessing | ToTensor + normalize by mean 0.1307 and standard deviation 0.3081 |

In IID conditions, the 55,000-image pool is divided into ten similarly sized shards. In the exploratory non-IID condition, a Dirichlet partition with $\alpha=0.5$ is used and every client has at least ten samples.

The main model is a small convolutional network for MNIST. Its exact recorded architecture and runtime settings are retained in the source and Protocol-v2 configuration artifacts. The model is sufficiently small for a controlled study, but it is not representative of every large-scale federated application.

## 12. Experimental Protocol

The protocol is frozen at v2.0 and contains a 12-comparison confirmatory family for E1–E4. The unit of analysis is the run seed. For each seed, the same seed fixes the model initialization stream, IID partition and attacker identities when paired across aggregators.

No run is excluded after its results are inspected. Historical and exploratory result roots are not pooled into the confirmatory family. C1/C2 pairs are matched by configuration, dataset, split, source record, round hash chain and execution identity.

The release campaign logs 287 work items, including 258 single runs, 27 C1/C2 pairs, and two reproducibility runs. A pair contributes two physical run directories, and a reproducibility rerun contributes an additional run directory. These distinctions produce 314 physical run directories, not 287 run directories.

## 13. Evaluation Metrics and Statistical Methodology

The primary endpoint is final test accuracy after round 10. Secondary endpoints include macro-F1, test loss, validation accuracy, validation macro-F1, validation loss, per-round trajectories and malicious-client selection fraction.

Macro-F1 is computed from the test confusion matrix. Targeted label-flip behavior is reported descriptively through the fraction of true class-1 test images predicted as class 7 and class-1 recall.

### Confirmatory tests

A paired difference for aggregator $A$ versus aggregator $B$ at seed $s$ is

$$d_s=100[\operatorname{accuracy}(A,s)-\operatorname{accuracy}(B,s)],$$

measured in percentage points.

The exact two-sided paired sign-flip permutation test enumerates all $2^{10}=1024$ sign assignments. For signs $s_j \in \{-1,+1\}$, the test statistic is

$$T(s)=\left|\frac{1}{10}\sum_j s_jd_j\right|.$$

The source implementation counts sign assignments for which $T(s)$ is at least the observed statistic minus $10^{-12}$, then divides the count by 1024. This convention preserves exact ties and corrects for floating-point boundary behavior.

The confirmatory family contains 12 contrasts:

- three aggregator contrasts for scale, sign flip and label flip;
- the same three contrasts for the clean condition.

Holm–Bonferroni correction [11] is applied across exactly these 12 p-values at familywise $\alpha=0.05$.  Cohen's $d_z$ is the mean paired difference divided by the sample standard deviation of paired differences. Paired-t intervals use 9 degrees of freedom. The bootstrap is a percentile bootstrap over 10 paired seed observations with 10,000 resamples and `numpy.random.default_rng(0)`.

A permutation p-value at the 10-observation floor of 0.001953125 indicates only that every sign assignment except the strongest two-sided extreme pattern was less extreme. Statistical significance should not be converted into a claim about the practical size of an effect.

## 14. Confirmatory IID Results

### 14.1 Final accuracy and macro-F1

Table 1 reports mean final test accuracy and macro-F1 over seeds 43–52.

| Aggregator | Clean accuracy | Clean macro-F1 | Scaling accuracy | Scaling macro-F1 | Sign-flip accuracy | Sign-flip macro-F1 | Label-flip accuracy | Label-flip macro-F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| FedAvg | 94.580% | 94.529% | 29.914% | 22.568% | 92.893% | 92.808% | 94.457% | 94.417% |
| Krum | 93.676% | 93.605% | 93.817% | 93.749% | 93.817% | 93.749% | 93.817% | 93.749% |
| Multi-Krum | 94.475% | 94.419% | 94.508% | 94.454% | 94.508% | 94.454% | 94.508% | 94.454% |

The raw accuracy SD values were 0.257 percentage points for FedAvg clean, 11.466 percentage points for FedAvg scaling, 0.337 percentage points for FedAvg sign flip and 0.321 percentage points for FedAvg label flip. Krum's IID accuracy SD was approximately 0.374–0.514 percentage points across conditions. Multi-Krum's IID accuracy SD was approximately 0.279–0.286 percentage points.

![Protocol-v2 final accuracy](../reports/figures/protocol_v2/fig1_accuracy.png)

*Figure 1: Final test accuracy across the main IID matrix. Exact values and seed-level summaries are in `reports/protocol_v2/cell_summary.csv`.*

### 14.2 Scaling

FedAvg's mean accuracy fell from 94.580% in the clean condition to 29.914% under scaling. The paired clean-minus-scaled attack impact was large and variable across seeds. Krum and Multi-Krum remained near 93.8% and 94.5%, respectively.

The independent paired estimates were:

- Krum minus FedAvg: +63.903 percentage points, Holm p = 0.0234375;
- Multi-Krum minus FedAvg: +64.594 percentage points, Holm p = 0.0234375;
- Multi-Krum minus Krum: +0.691 percentage points, Holm p = 0.0234375.

The Krum and Multi-Krum scaling gains are practically large. The +0.691 percentage-point Multi-Krum-minus-Krum result is small relative to the robust-vs-FedAvg effects, but it was statistically consistent in all ten seeds and has Cohen's $d_z=1.649$.

### 14.3 Sign flipping

FedAvg sign-flip accuracy was 92.893%. Krum was 93.817% and Multi-Krum was 94.508%.

The paired contrasts were:

- Krum minus FedAvg: +0.924 percentage points, Holm p = 0.0234375;
- Multi-Krum minus FedAvg: +1.615 percentage points, Holm p = 0.0234375;
- Multi-Krum minus Krum: +0.691 percentage points, Holm p = 0.0234375.

The sign-flip robustness advantages are statistically significant but much smaller than the scaling effect. Sign-flipped updates have a norm close to honest updates in the IID diagnostics, making norm filtering insufficient while distance scoring excludes them in this configuration.

### 14.4 Label flipping

FedAvg label-flip accuracy was 94.457%, Krum 93.817%, and Multi-Krum 94.508%. The overall accuracy differences were small.

The paired contrasts were:

- Krum minus FedAvg: -0.640 percentage points, Holm p = 0.0234375;
- Multi-Krum minus FedAvg: +0.051 percentage points, Holm p = 0.26953125;
- Multi-Krum minus Krum: +0.691 percentage points, Holm p = 0.0234375.

The nonsignificant Multi-Krum-minus-FedAvg contrast should not be interpreted as evidence that the two methods are equivalent. The paired bootstrap interval was [-0.032, 0.127] percentage points and the paired-t interval was [-0.048, 0.150] percentage points. Both intervals include zero, and a no-equivalence-margin rule was prespecified; the experiment does not establish equivalence.

FedAvg showed a descriptive increase in targeted class-1-to-class-7 test behavior, while Krum and Multi-Krum showed little change. Targeted label-flip metrics are secondary descriptive endpoints rather than members of the 12-comparison Holm family.

### 14.5 Clean-condition cost

The clean paired contrasts were:

- Krum minus FedAvg: -0.904 percentage points, Holm p = 0.0234375;
- Multi-Krum minus FedAvg: -0.105 percentage points, Holm p = 0.03515625;
- Multi-Krum minus Krum: +0.799 percentage points, Holm p = 0.0234375.

Krum's lower clean accuracy is explained only in part by the reduction to one submitted update. Multi-Krum loses little accuracy relative to FedAvg and remains above Krum in all paired seeds.

Eleven of 12 confirmatory contrasts are significant. Most p-values reach the exact test floor, and a low p-value should not be used to rank effect magnitude. Cohen's dz and confidence intervals must carry practical interpretation.

**Table 2: Confirmatory paired contrasts, seeds 43–52 (n = 10).**

| Condition | Contrast | Mean difference (percentage points) | Exact p | Holm-adjusted p | Significant at 0.05 | Cohen's dz |
|---|---|---:|---:|---:|---|---:|
| Scaling | Krum − FedAvg | +63.903 | 0.001953125 | 0.0234375 | Yes | 5.611849 |
| Scaling | Multi-Krum − FedAvg | +64.594 | 0.001953125 | 0.0234375 | Yes | 5.632814 |
| Scaling | Multi-Krum − Krum | +0.691 | 0.001953125 | 0.0234375 | Yes | 1.649352 |
| Sign flip | Krum − FedAvg | +0.924 | 0.00390625 | 0.0234375 | Yes | 2.126627 |
| Sign flip | Multi-Krum − FedAvg | +1.615 | 0.001953125 | 0.0234375 | Yes | 8.131095 |
| Sign flip | Multi-Krum − Krum | +0.691 | 0.001953125 | 0.0234375 | Yes | 1.649352 |
| Label flip | Krum − FedAvg | -0.640 | 0.001953125 | 0.0234375 | Yes | -1.396594 |
| Label flip | Multi-Krum − FedAvg | +0.051 | 0.26953125 | 0.26953125 | No | 0.368391 |
| Label flip | Multi-Krum − Krum | +0.691 | 0.001953125 | 0.0234375 | Yes | 1.649352 |
| Clean | Krum − FedAvg | -0.904 | 0.001953125 | 0.0234375 | Yes | -2.067496 |
| Clean | Multi-Krum − FedAvg | -0.105 | 0.017578125 | 0.03515625 | Yes | -1.001895 |
| Clean | Multi-Krum − Krum | +0.799 | 0.001953125 | 0.0234375 | Yes | 1.926504 |

## 15. Exploratory Non-IID and Sensitivity Results

### 15.1 Non-IID data

The E5 non-IID matrix uses Dirichlet $\alpha=0.5$, five seeds and 60 runs. It is exploratory. The main values are:

| Aggregator | Clean | Scaling | Sign flip | Label flip |
|---|---:|---:|---:|---:|
| FedAvg | 92.63% | 48.39% | 82.43% | 90.91% |
| Krum | 75.35% | 75.88% | 75.07% | 76.63% |
| Multi-Krum | 89.21% | 90.68% | 90.39% | 89.48% |

Heterogeneous client distributions change the behavior substantially. Krum has a large clean cost, and Multi-Krum selected malicious updates in some label-flip and sign-flip rounds: 47 of 300 Multi-Krum selections were malicious under label flip, and 5 of 300 under sign flip. Scaling produced no recorded malicious selections in this five-seed summary.

These counts establish heterogeneity-dependent selection behavior only in the exploratory setting. They do not establish a general failure probability or a confirmatory ranking.

### 15.2 Malicious-fraction sensitivity

E7a contains 54 IID sensitivity runs over one and three malicious clients (10% and 30%) with three seeds. It has no clean arm. The reported results show:

- At 10% malicious fraction, FedAvg scaling accuracy was 94.33%.
- At 30% malicious fraction, FedAvg scaling accuracy fell to 15.57%.
- Krum and Multi-Krum selected no malicious update in the E7a selection diagnostics.
- Krum and Multi-Krum accuracy was essentially stable across the recorded attack types.

These observations are exploratory and do not establish a threshold at which aggregation begins to fail.

### 15.3 Multi-Krum m sensitivity

E7b has 24 IID runs with $m=2$ and $m=4$, plus the clean and primary attack arms. Across three seeds, clean accuracy was 94.31% for $m=2$ and 94.42% for $m=4$. The exploratory attacked mean was 93.98% for $m=2$ and 94.55% for $m=4$. No malicious update was selected in the recorded m sensitivity diagnostics.

The $m=6$ primary setting cannot be called optimal from this exploratory comparison. It is the predeclared primary value, not a result selected from post hoc tuning.

![IID and non-IID comparison](../reports/figures/protocol_v2/fig5_iid_vs_noniid.png)

*Figure 2: IID and exploratory non-IID accuracy summaries. Non-IID and sensitivity results are not confirmatory.*

## 16. Diagnostic Analysis

### 16.1 Malicious-client selection

In the main IID matrix, Krum recorded 100 selections across 100 rounds and selected zero malicious updates. Multi-Krum recorded 600 selections across 100 rounds and also selected zero malicious updates. This was observed for scaling, sign flip and label flip with seeds 43–52.

The sign-flipped update had an average submitted norm of approximately 0.333, similar to the average honest norm of approximately 0.331, so an update-norm filter would not distinguish it reliably. The recorded distance scores separated sign-flipped and honest updates in this IID setting.

This observation applies to the fixed simulations and seeds. It does not show that Krum or Multi-Krum always exclude every attack, even under adaptive or heterogeneity-driven conditions.

### 16.2 Scaling and sign-flip geometry

Scaling produced the strongest final-accuracy difference for FedAvg. The malicious update norm was much larger than honest update norms in the scaling runs, allowing the sample-weighted mean to shift by many percentage points.

Sign flip had a lower effect on mean FedAvg accuracy but still produced a paired sign-flip advantage for the robust rules. The distance geometry, rather than norm thresholding alone, explains some of the sign-flip exclusion behavior.

### 16.3 Label-flip behavior

Label flipping changes local optimization data. It produced a larger targeted class-1-to-class-7 effect for FedAvg, while overall accuracy remained close to clean in the IID matrix. Krum and Multi-Krum showed low targeted confusion in the descriptive summary.

The distinction is important: an aggregate can maintain overall accuracy while still exhibiting a small targeted error, or can behave differently on secondary metrics despite close final accuracy.

### 16.4 C1/C2 counterfactual pairs

The 27 C1/C2 pairs validate the shadow aggregate design. C1 and C2 trajectories were reported as bitwise identical, and C1/C2 artifacts were bound to execution identities. Shadow aggregate differences were observed in 100% of FedAvg pair rounds, 40% of Krum pair rounds and 96.7% of Multi-Krum pair rounds in the pair summaries.

For Krum and Multi-Krum, a changed aggregate was tied to selection differences from the shadow. This demonstrates that the attacks could affect the aggregate by changing the submitted updates or available selections. It does not evaluate the shadow aggregate as a trained model.

**C2 downstream accuracy was not measured.** The result should not be described as an accuracy improvement, degradation or downstream attack impact.

![Malicious influence diagnostic](../reports/figures/protocol_v2/fig8_malicious_influence.png)

*Figure 3: Per-round malicious influence diagnostics for the tested IID counterfactual pairs. It is not an accuracy or causal downstream-effect estimate.*

### 16.5 Repeated executions

Two Protocol-v2 runs were repeated on the campaign environment: FedAvg label-flip seed 44 and Multi-Krum scaling seed 43. All round hashes and non-timing metrics matched, and final accuracy was identical.

This demonstrates same-environment numerical and round-hash reproducibility for two selected runs. It does not establish cross-GPU, cross-driver or cross-institution reproducibility.

## 17. Discussion

### 17.1 Empirical interpretation

The largest empirical effect is FedAvg's scaling failure. The robust rules maintained accuracy above 93.8% in the IID scaling condition. The result is internally consistent with model replacement attacks increasing update magnitude and with distance-based rules favoring a concentrated honest region.

The sign-flip advantage is meaningful but much smaller in practical percentage points. The label-flip result should be interpreted as limited overall accuracy separation. The observation that Krum is lower than FedAvg under label flip is not evidence of a general weakness; it is a fixed seed/partition/round-budget comparison.

The clean cost matters. Krum discards all but one update each round. In the IID setting, its mean cost was only 0.904 percentage points, but the design should not be extended to settings where one selected client is a poor representative. Multi-Krum offered a smaller clean cost and a six-update mean.

### 17.2 Mechanistic interpretation

The distance-based rules selected no designated malicious update in the main IID diagnostics. Perfect exclusion in a given run is a stronger explanation for identical attack-arm final models than accidental malicious toleration. However, the same final model does not prove universal equivalence of all three attacks. It shows, in these seeds and rounds, that the attacks did not alter submitted selections and consequently did not alter aggregate trajectories.

The non-IID result demonstrates that this explanation is conditional. Heterogeneous updates can change distance geometry and create malicious selections for Multi-Krum, particularly under label flip. No algorithm in this study therefore receives a universal robustness interpretation.

### 17.3 Practical implications

The study suggests a practical evaluation framework for robust aggregation:

1. report the primary endpoint and its uncertainty;
2. freeze attack and hyperparameter definitions before data collection;
3. test attacks pairwise over matched seeds;
4. preserve per-round selections and model-state hashes;
5. separate aggregate-update evidence from downstream accuracy evidence;
6. report exploratory heterogeneity and sensitivity data separately;
7. describe the threat model and hardware scope explicitly.

The contribution is useful for method evaluation, but it should not be treated as a basis for hospital, financial or industrial deployment without additional datasets, systems, attacks and governance controls.

## 18. Threats to Validity

### 18.1 Internal validity

Protocol v2.0 is predeclared and the confirmatory results use matched seeds. The exact permutation test and Holm family reconcile all 12 paired contrasts. Potential implementation issues remain a concern if source/Git provenance is incomplete, and the source snapshot mapping to an original campaign checkout cannot be established from the available repository evidence.

### 18.2 Construct validity

Accuracy and macro-F1 do not capture every risk. For label flip, targeted class confusion is a secondary but important behavior. Krum and Multi-Krum selection shares describe server selection, not formal guarantees. C1/C2 shadow aggregates measure one-step aggregate differences only.

### 18.3 External validity

The evidence is MNIST-only, uses a small CNN, 10 clients and full participation. Real federated networks can have partial participation, adaptive clients, system failures, encrypted communication, larger data heterogeneity and multiple institutions with different training schedules.

### 18.4 Statistical validity

Ten seeds support an exact permutation test but provide limited sampling breadth. Several confirmatory p-values fall at the permutation-test floor, and significance at the floor must be interpreted with effect size and confidence intervals. The test family is prespecified and excludes the non-IID and sensitivity experiments.

Bootstrap intervals use the seed as the resampling unit. They describe seed variability under the implementation, not cross-site deployment variability.

### 18.5 Reproducibility validity

Two same-environment reruns demonstrate numerical and round-hash identity for selected runs. They do not certify cross-GPU or cross-version reproducibility. The same-environment frontend build and exact campaign environment remain subject to their own package and hardware limitations.

## 19. Limitations

This study has the following explicit limitations:

1. The dataset is MNIST; performance on larger vision, language or institution-specific tasks is unknown.
2. The federation has ten participants and full synchronous participation.
3. The primary attacks are fixed, non-adaptive scaling, sign flipping and label flipping.
4. The confirmatory main fraction is 20%; 10% and 30% sensitivity studies are exploratory.
5. Non-IID E5 and sensitivity E7 results use three to five seeds and have no confirmatory multiplicity correction.
6. The training budget is fixed at ten rounds and one local epoch.
7. C2 honest-replay shadow aggregates are recorded but never loaded or evaluated for downstream accuracy.
8. Two reruns demonstrate only same-environment reproducibility.
9. The source manifest and campaign source hash are content fingerprints; they were not linked to a verified Git commit.
10. The original Git branch and release commit could not be recovered in the supplied environment.
11. The corresponding MNIST dataset artifact files were unavailable in the inspected release environment. A recorded dataset identity manifest and artifact hashes are preserved, but they do not independently verify the original MNIST bytes.
12. The original `FINAL_RESEARCH_PAPER.md` was preserved; the reviewed correction copy is `FINAL_RESEARCH_PAPER_v1.0.md`. `FINAL_TEST_REPORT.md` was absent from the supplied source snapshot and was not reconstructed.
13. The frontend build was blocked because `frontend/node_modules` was absent.
14. The release snapshot is a content-addressed artifact, not a verified reconstruction of the campaign's historical source checkout.
15. The study contains no cryptographic secure aggregation, differential privacy guarantee or formal Byzantine-robustness proof.

These limitations should not be hidden in a generic future-work statement. They determine the scope of every conclusion.

## 20. Reproducibility and Artifact Availability

The project preserves:

- Protocol-v2 configuration files and a configuration manifest;
- 287 work-item log entries and 314 physical run directories;
- 27 pair records and C1/C2 diagnostic artifacts;
- recorded source, dataset and split identities, with the MNIST dataset identity manifest preserved but independent byte-level verification unresolved because the corresponding local artifacts were unavailable;
- per-round metrics and round diagnostics;
- statistical analysis tables and figures;
- release and audit documentation.

The existing v0.3.0 content-addressed release has a new source-tree digest and an independent archive SHA-256. Historical campaign provenance, source hash mapping and exact Git identity remain unresolved.

The protocol's reproducibility guide defines setup for Python 3.12.13, torch 2.11.0+cu128 and the recorded RTX 5050 environment. Phase 8 verified Python tests through a newly observed Python 3.11 CPU environment: 370 passed with 2 warnings, but this is not the exact campaign environment and cannot certify campaign rerun identity. The frontend build remains blocked because dependencies were absent.

The release status is **VERIFIED WITH LIMITATIONS**. It is suitable for evidence inspection and cautious manuscript drafting, not for an unsupported claim of universal reproducibility or exact historical Git recovery.

## 21. Conclusion

This study compared FedAvg, Krum and Multi-Krum in a frozen ten-client MNIST federation under scaling, sign-flipping, label-flipping and clean conditions. Under model scaling, FedAvg's mean accuracy fell to 29.914%, whereas Krum and Multi-Krum remained above 93.8%. Sign-flip advantages were smaller but significant. Label-flip overall accuracy differences were small, with no significant Multi-Krum-minus-FedAvg contrast.

Eleven of the 12 prespecified confirmatory paired contrasts were significant after Holm correction. The 12-comparison permutation family and seed-paired confidence intervals support the fixed IID findings. They do not establish a general robustness ordering across datasets, models or adaptive attacks.

Under IID conditions, designated malicious updates were not selected in the main recorded diagnostic matrix. Under non-IID conditions, malicious selections occurred for Multi-Krum in exploratory sign-flip and label-flip runs. Thus, selection behavior is configuration-dependent.

The defensible contribution is an empirical, methodological and diagnostic evaluation of established federated aggregation rules in a controlled simulation. It adds a frozen protocol, matched statistical analysis, per-round provenance and C1/C2 shadow evidence. It does not present a new robust algorithm or a general security guarantee. Future work must address additional datasets and attacks, C2 downstream accuracy, partial participation, adaptive adversaries, independent cross-platform reruns and the unresolved original Git/source identity.

## 22. References

[1] McMahan, H. B., Moore, E., Ramage, D., Hampson, S., and Agüera y Arcas, B. "Communication-Efficient Learning of Deep Networks from Decentralized Data." *AISTATS*, 2017, PMLR 54:1273–1282.

[2] Li, T., Sahu, A. K., Zaheer, M., Sanjabi, M., Talwalkar, A., and Smith, V. "Federated Optimization in Heterogeneous Networks." *Proceedings of Machine Learning and Systems*, 2:429–450, 2020.

[3] Blanchard, P., El Mhamdi, E. M., Guerraoui, R., and Stainer, J. "Machine Learning with Adversaries: Byzantine Tolerant Gradient Descent." *NeurIPS*, 2017.

[4] Yin, D., Chen, Y., Ramchandran, K., and Bartlett, P. "Byzantine-Robust Distributed Learning: Towards Optimal Statistical Rates." *ICML*, 2018, PMLR 80:5650–5659.

[5] Baruch, M., Baruch, G., and Goldberg, Y. "A Little Is Enough: Circumventing Defenses for Distributed Learning." *NeurIPS*, 2019.

[6] Xie, C., Koyejo, S., and Gupta, I. "Fall of Empires: Breaking Byzantine-Tolerant SGD by Inner Product Manipulation." *UAI*, PMLR 115:261–270, 2020.

[7] Fang, M., Cao, X., Jia, J., and Gong, N. Z. "Local Model Poisoning Attacks to Byzantine-Robust Federated Learning." *USENIX Security*, 2020, pp. 1605–1622.

[8] El Mhamdi, E. M., Guerraoui, R., and Rouault, S. "The Hidden Vulnerability of Distributed Learning in Byzantium." *ICML*, 2018, PMLR 80:3521–3530.

[9] Kairouz, P., McMahan, H. B., et al. "Advances and Open Problems in Federated Learning." *Foundations and Trends in Machine Learning*, 14(1–2):1–210, 2021. DOI: 10.1561/2200000083.

[10] Tolpegin, V., Truex, S., Gursoy, M. E., and Liu, L. "Data Poisoning Attacks Against Federated Learning Systems." *European Symposium on Research in Computer Security (ESORICS)*, LNCS, pp. 480–501, 2020. DOI: 10.1007/978-3-030-58951-6_24.

[11] Holm, Sture. "A Simple Sequentially Rejective Multiple Test Procedure." *Scandinavian Journal of Statistics*, 6(2):65–70, 1979. Stable JSTOR identifier: 4615733.

## Unresolved and verification notes

- The exact protocol source-to-Git mapping remains unresolved.
- Independent byte-level verification of the original MNIST artifact files remains unresolved: the identity manifest and recorded hashes are present, but the corresponding local MNIST files were unavailable in the inspected release environment.
- `FINAL_TEST_REPORT.md` was absent from the supplied source snapshot and has not been silently recreated. The original `FINAL_RESEARCH_PAPER.md` was preserved; the reviewed correction copy is `FINAL_RESEARCH_PAPER_v1.0.md`.
- The Holm reference is verified through its published bibliographic details and a stable JSTOR identifier; no DOI was found in the available verification sources.
- Additional Bagdasaryan, Bhagoji, Cao and Hsu references appear in broader project literature records, but the final manuscript does not rely on them as primary evidence; they remain outside the verified 10-reference core used above.
