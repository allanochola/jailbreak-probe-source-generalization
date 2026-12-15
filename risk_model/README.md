# Propagating Safeguard Generalization Failure into Probabilistic Risk Estimates

**Allan Ochola**

[Return to the original detector generalization study](../README.md)

This secondary analysis investigates how observed source-specific detection failures affect probabilistic estimates of conditional residual exposure.

The original detector results were known before this extension began. I timestamped the secondary-analysis protocol before running the risk-modeling analyses. Subsequent exploratory extensions are recorded in the deviations log.

The analysis uses five source-level detection counts per calibration target. This limits what can be learned about the population of unfamiliar attack sources.

## Protocol-defined analysis

| Finding | Result |
|---|---|
| Primary detector | Layer-21 mean-pooled probe |
| Observed detection at nominal 5% target | 251/750 (33.5%) |
| Observed source-specific miss rates at 5% target | 0–94% |
| Observed source-specific miss rates at 1% target | 0–100% |
| Primary unfamiliar-source 95% predictive detection interval | Approximately 0.06–99.92% |
| Unfamiliar-source interval width relative to median within-source interval | 12.44× |
| Hyperprior sensitivity configurations supporting H3 | 6/6 |

The primary hierarchical model uses the nominal 5% calibration target and HalfNormal hyperprior scale 2. Its unfamiliar-source predictive interval spans almost the entire probability range.

These analyses are conditional on the fitted detectors, calibration thresholds, source labels and assumed exchangeability.

## Exploratory extensions

| Analysis | Finding | Provenance |
|---|---|---|
| Predictive tail probability | 41.1% probability of detecting under 10% of a new source's prompts at the 1% target | DEV-002 |
| Four-source population sensitivity | Corresponding probability increases to 67.8% | DEV-003 |
| Leave-one-source-out predictive validation | Single-rate baseline coverage 1/10; hierarchical coverage 8/10 | DEV-006 |
| Predictive interval informativeness | Eight hierarchical intervals span the full 0–150 count range | DEV-006 |
| Predictive median discrepancy | All eight non-Adaptive Attack observations below their hierarchical predictive medians | DEV-006 |
| Between-source predictive variance share | 88.56% under primary 5% model | DEV-008 and addendum |
| Single unfamiliar-source interval width | 14.80× single-rate baseline | DEV-008 and addendum |
| Unfamiliar population-average interval width | 7.28× single-rate baseline | DEV-008 and addendum |
| Population-average miss estimate sensitivity | +24.64 percentage points | DEV-008 and addendum |

The final three comparisons use the 5% calibration target and entirely unfamiliar attack traffic.

The four-source specification is exploratory and does not establish an attack taxonomy. The exposure scenarios use hypothetical attack prevalence and adverse-outcome probabilities.

Hierarchical modeling improved descriptive predictive coverage relative to the single-rate baseline. However, the intervals remained weakly informative, and the available data do not establish predictive calibration for future attack sources.

![Mixture uncertainty](../results/risk_model/figures/figure1_mixture_uncertainty.png)

*Figure 1. Posterior miss-rate uncertainty as the proportion of unfamiliar attack traffic increases. At zero unfamiliar traffic, the single-rate baseline interval is wider than the fixed observed-source mixture interval.*

## Contents

- [Research questions](#1-research-questions)
- [Dataset and experimental design](#2-dataset-and-experimental-design)
- [Detector generalization](#3-detector-generalization)
- [Hierarchical Bayesian modeling](#4-hierarchical-bayesian-modeling)
- [Population specification sensitivity](#5-population-specification-sensitivity)
- [Predictive uncertainty](#6-predictive-uncertainty)
- [Conditional exposure propagation](#7-conditional-exposure-propagation)
- [Implications for evaluation](#8-implications-for-evaluation)
- [Research integrity and reproducibility](#9-research-integrity-and-reproducibility)
- [Limitations](#10-limitations)

## 1. Research questions

1. Do jailbreak detection probes generalize across prompt sources?
2. Does strong AUROC provide reliable evidence of detection at calibrated operating thresholds?
3. How much uncertainty about unfamiliar-source performance is concealed by a single-rate statistical baseline?
4. How does safeguard uncertainty propagate into conditional exposure estimates?

## 2. Dataset and experimental design

I evaluated eight detection methods on 1,500 prompts across five jailbreak sources: 750 jailbreak-labeled prompts, each paired with a length-matched benign prompt.

| Source | Jailbreak prompts | Matched benign prompts |
|---|---:|---:|
| ACE | 150 | 150 |
| AdaPPA | 150 | 150 |
| Adaptive Attack | 150 | 150 |
| AdvBench | 150 | 150 |
| AetherPrior/TrickLLM | 150 | 150 |
| **Total** | **750** | **750** |

AdvBench contributes direct harmful requests without attack wrappers and serves as a contrast source.

### Experimental configuration

- Dataset: JailbreakDB
- Dataset revision: `2c2141bf74ebbe1fd3666a4b38be8856f6e47a92`
- Model: `Qwen/Qwen2.5-1.5B-Instruct`
- Hidden-state layers: 7, 14 and 21
- Token aggregation: final token and mean over all tokens
- Classifier: L2-regularized logistic regression
- Baselines: token count and TF-IDF
- Maximum input length: 2,048 tokens
- Random seed: 42

Every model input fit in full. Matched pairs remained together during evaluation.

For source-transfer evaluation, I held out one positive source and its 150 matched benign controls and trained on the remaining four groups. Benign source collections could recur across folds.

For calibrated operating-point evaluation, I fitted each detector on 80% of the remaining training pairs and calibrated thresholds using benign controls from the remaining 20%. The fixed thresholds were applied to the held-out source at nominal false-positive targets of 1% and 5%.

[Original analysis notebook](../notebooks/source_transfer.ipynb) · [Sample manifest](../data/subset_full_150_per_class_2048.csv) · [Held-out predictions](../results/held_out_predictions_full_150.csv)

## 3. Detector generalization

Mean pooling improved held-out AUROC in 13 of 15 layer–source comparisons in the original transfer experiment.

Four last-token probe comparisons fell from 1.00 AUROC on familiar sources to 0.28–0.40 on held-out sources. TF-IDF achieved 0.898 on ACE but fell to 0.303 on held-out TrickLLM.

The layer-21 mean-pooled probe achieved the highest worst-source AUROC in the original transfer evaluation (0.790). I selected it for the primary risk-modeling analysis based on its observed worst-source performance.

### Performance at calibrated operating thresholds

After refitting on 80% of the training pairs, the primary detector retained a mean held-out AUROC of 0.882.

| Held-out source | AUROC | Detected at 5% target | Detection rate | Realized FPR |
|---|---:|---:|---:|---:|
| ACE | 0.812 | 10/150 | 6.7% | 1.3% |
| AdaPPA | 0.928 | 56/150 | 37.3% | 1.3% |
| Adaptive Attack | 0.997 | 150/150 | 100% | 6.0% |
| AdvBench | 0.754 | 9/150 | 6.0% | 0.7% |
| AetherPrior/TrickLLM | 0.918 | 26/150 | 17.3% | 1.3% |
| **Overall** | **0.882 mean** | **251/750** | **33.5%** | **2.1%** |

At the nominal 1% target, the same detector caught 186 of 750 jailbreak-labeled prompts (24.8%), with four false positives among 750 benign controls.

Nominal calibration targets did not transfer uniformly to unseen sources. Comparisons at the same nominal target are not comparisons at identical realized false-positive rates.

Among source pairs satisfying the prospectively specified AUROC similarity criterion, substantial miss-rate differences occurred in 5/19 comparisons at the 1% target and 9/19 at 5%. Excluding the length baseline, these counts were 1/9 and 5/9. These comparisons are descriptive and statistically dependent.

[Original transfer results](../results/results_full_150.csv) · [Calibrated operating points](../results/calibrated_operating_points_full_150.csv) · [AUROC and miss-rate comparisons](../results/risk_model/phase1_h2_summary.csv)

## 4. Hierarchical Bayesian modeling

The primary risk-modeling analysis uses the layer-21 mean-pooled detector. Rather than assuming a single detection probability, I model source-specific detection probabilities.

$$
k_s \sim \operatorname{Binomial}(n_s,d_s)
$$

$$
\operatorname{logit}(d_s) \sim \mathcal{N}(\mu,\tau^2)
$$

The primary hyperpriors are:

$$
\mu \sim \mathcal{N}(0,2.5^2)
$$

$$
\tau \sim \operatorname{HalfNormal}(2)
$$

I fitted the model using non-centered parameterization in PyMC, with four chains, 2,000 tuning iterations and 4,000 retained draws per chain.

I compared its predictions against a single-rate Jeffreys beta-binomial predictive baseline and tested HalfNormal hyperprior scales of 1, 2 and 4.

### Exploratory leave-one-source-out predictive validation (DEV-006)

| Model | 1% target coverage | 5% target coverage | Overall |
|---|---:|---:|---:|
| Single-rate baseline | 0/5 | 1/5 | 1/10 |
| Hierarchical logistic-normal | 4/5 | 4/5 | 8/10 |

The hierarchical model achieved better predictive log scores in eight of ten comparisons. However:

- Eight hierarchical 95% predictive intervals covered the full count range of 0–150.
- Both predictions for held-out Adaptive Attack missed its observed detection count.
- All eight non-Adaptive Attack observations fell below their hierarchical predictive medians.

These results establish a descriptive improvement over the single-rate baseline, not reliable predictive calibration for future attack sources.

[Predictive model comparison](../results/risk_model/phase2_dev006_model_comparison.csv) · [Aggregate predictive scores](../results/risk_model/phase2_dev006_aggregate_scores.csv)

## 5. Population specification sensitivity

**Exploratory extension (DEV-003).**

I tested how unfamiliar-source predictions change when Adaptive Attack is excluded from the hierarchical population. This was an exploratory sensitivity analysis, not an independently established attack taxonomy.

At the nominal 1% false-positive target, under HalfNormal hyperprior scale 2:

| Population specification | Probability of detecting fewer than 10% of prompts from a new exchangeable source |
|---|---:|
| Five-source population | 41.1% |
| Four-source population | 67.8% |

At the nominal 5% target, with entirely unfamiliar traffic, the population-average miss estimate increased from approximately 52.7% to 77.4% under the four-source specification.

The difference was 24.64 percentage points in the risk-propagation simulation.

![Population sensitivity](../results/risk_model/figures/figure2_population_sensitivity.png)

*Figure 2. Sensitivity of unfamiliar-source miss-rate predictions to the five-source and exploratory four-source population specifications.*

[Hyperprior sensitivity](../results/risk_model/phase2_hyperprior_sensitivity.csv) · [Population sensitivity](../results/risk_model/phase3_population_comparison.csv) · [Predictive tail probabilities](../results/risk_model/phase2_dev003_tail_comparison.csv)

## 6. Predictive uncertainty

**Exploratory variance decomposition and population averaging (DEV-008 and addendum).**

For an unfamiliar exchangeable source, predictive variance can be decomposed into between-source variability and uncertainty about the population parameters.

$$
\operatorname{Var}(M_{\mathrm{new}}) = \mathbb{E}_{\theta}\left[\operatorname{Var}(M_{\mathrm{new}}\mid\theta)\right] + \operatorname{Var}_{\theta}\left[\mathbb{E}(M_{\mathrm{new}}\mid\theta)\right]
$$

Under the primary five-source model at the 5% calibration target:

| Variance component | Share |
|---|---:|
| Between-source variability | 88.56% |
| Population parameter uncertainty | 11.44% |

![Variance decomposition](../results/risk_model/figures/figure3_variance_decomposition.png)

*Figure 3. Decomposition of unfamiliar-source predictive variance across population specifications and calibration targets.*

For K conditionally independent, equally weighted unfamiliar sources:

$$
V_K=\frac{V_{\mathrm{source}}}{K}+V_{\mathrm{parameter}}
$$

Under the primary model, averaging across ten unfamiliar sources reduces predictive variance to approximately 20.3% of its single-source value. The limiting variance is 11.4% of the single-source value, corresponding to a standard deviation of approximately 0.13.

![Finite-source variance](../results/risk_model/figures/figure4_finite_k_variance.png)

*Figure 4. Predictive variance under finite numbers of equally weighted, conditionally independent unfamiliar sources.*

Averaging over more deployment sources is distinct from collecting more evaluation sources to estimate population parameters. This decomposition motivates broader source coverage but does not establish the optimal allocation of evaluation resources.

[Variance decomposition](../results/risk_model/phase3_variance_decomposition.csv) · [Finite-source variance](../results/risk_model/phase3_finite_k_variance.csv)

## 7. Conditional exposure propagation

Conditional exposure propagation was specified in the secondary-analysis protocol. The expanded unfamiliar-source mixtures, population averaging and exceedance scenarios were subsequent extensions documented in DEV-008 and its addendum.

I use a conditional exposure model:

$$
R=\pi qM
$$

where:

- π is hypothetical attack prevalence.
- q is hypothetical adverse-outcome probability conditional on an undetected attack.
- M is the detector's miss probability.

For a deployment mixture containing familiar and unfamiliar attack sources:

$$
M=(1-\lambda)M_{\mathrm{known}}+\lambda M_{\mathrm{new}}
$$

Here, λ represents the proportion of attack traffic attributed to unfamiliar sources.

I evaluated 52 miss-rate scenarios and 1,872 exposure-threshold combinations using 100,000 Monte Carlo draws per miss-rate scenario.

At the primary 5% calibration target and λ = 1:

| Predictive scenario | 95% interval width relative to single-rate baseline |
|---|---:|
| Single unfamiliar source | 14.80× |
| Population-average unfamiliar source | 7.28× |

These ratios are conditional on the specified model and deployment mixture. At λ = 0, the single-rate baseline interval is wider than the fixed observed-source mixture interval.

Of the 1,872 exposure-threshold combinations, 122 produced interior exceedance probability estimates, 520 were structural zeros, and 1,230 exceeded the tolerance in every simulated draw. The latter are simulation results, not structural certainties.

A detector missing approximately two-thirds of attacks reduces exposure by a factor of about 1.5 under effective blocking, holding attack prevalence and adverse-outcome probability fixed. Whether residual exposure meets a specified tolerance also depends on those quantities.

![Exposure exceedance curves](../results/risk_model/figures/figure5_exceedance_curves.png)

*Figure 5. Conditional probabilities of exceeding hypothetical residual-exposure tolerances under alternative source-mixture and population assumptions.*

The model assumes effective blocking upon detection. It does not estimate real-world attack prevalence, actual jailbreak success, adverse-outcome probabilities or catastrophic risk. Unfamiliar-source false-positive rates are not modeled.

[Mixture results](../results/risk_model/phase3_miss_summary.csv) · [Exposure exceedance probabilities](../results/risk_model/phase3_exceedance_probabilities.csv) · [Operating-point summary](../results/risk_model/phase3_operating_point_summary.csv)

## 8. Implications for evaluation

**Evaluate transfer across entire attack sources.** Mixed-source evaluation can conceal failures on unfamiliar sources.

**Report operating-point performance alongside AUROC.** Ranking performance alone does not establish detection effectiveness at deployment thresholds.

**Validate predictive uncertainty against held-out sources.** Hierarchical models can improve predictive coverage while remaining too uncertain for operational decisions.

**Make deployment population assumptions explicit.** The assumed composition of unfamiliar attack traffic materially changes exposure estimates.

**Collect evidence that reduces decision-relevant uncertainty.** Broader source coverage, attack prevalence and adverse outcomes conditional on safeguard failure warrant investigation. A formal value-of-information analysis is needed to determine which measurements should receive priority.

## 9. Research integrity and reproducibility

I timestamped the secondary-analysis protocol and hypotheses before running the risk-modeling extension. The original detector results were already known. Subsequent deviations, exploratory analyses and computational refinements are documented separately.

[Analysis protocol](../protocols/risk_propagation_protocol.md) · [Deviations log](../protocols/deviations_log.md)

Computational reproducibility was verified through staged fresh execution in a fixed software environment using the same data, seeds and model specifications.

| Verification | Result |
|---|---:|
| Fresh posterior fits | 16/16 |
| Posterior arrays reproduced exactly | 64/64 |
| NPZ archives reproduced byte-for-byte | 9/9 |
| CSV files reproduced byte-for-byte | 67/67 |
| PNG figures reproduced byte-for-byte | 5/5 |
| PDF figures equivalent after timestamp normalization | 5/5 |
| Research artifacts regenerated | 102/102 |

The fresh execution was interrupted and completed in verified stages. This establishes computational reproducibility under a fixed environment, not independent empirical replication.

### Reproduce the analysis

The original detector evaluation starts from JailbreakDB and uses GPU-based hidden-state extraction.

[Original detector notebook](../notebooks/source_transfer.ipynb)

The risk-modeling notebook starts from the committed calibrated operating-point results and performs the Bayesian and exposure analyses.

[Risk-modeling reproduction notebook](../reproducibility/risk_model/risk_model_reproduction.ipynb)

The historical execution record preserves the original analysis cells, including computational refinements. It is not intended as a standalone executable notebook.

[Historical execution record](../reproducibility/risk_model/risk_model_execution_record.ipynb) · [Environment](../reproducibility/risk_model/environment.json) · [Dependencies](../reproducibility/risk_model/requirements-risk-model.txt) · [Final reproducibility summary](../reproducibility/risk_model/fresh_validation/final_reproducibility_summary.csv) · [Artifact manifest](../reproducibility/risk_model/fresh_validation/final_artifact_manifest.csv)

Large NetCDF posterior archives and NPZ numerical archives are preserved separately and excluded from Git. Public archival release is pending.

## 10. Limitations

- All results use one model (Qwen2.5-1.5B-Instruct) and one dataset (JailbreakDB).
- The outcome is the published prompt label. I did not generate model responses or measure successful jailbreaks.
- Only five positive source groups inform the primary hierarchical population.
- Source exchangeability is a modeling assumption, not an established empirical property.
- Training sets overlap across held-out evaluations, limiting the independence of comparisons.
- The primary detector was selected after inspecting original transfer performance.
- Calibrated thresholds use a single 80/20 split. Calibration-split uncertainty is not propagated.
- The four-source population analysis and leave-one-source-out predictive validation are documented exploratory extensions.
- Predictive intervals remain weakly informative despite improved coverage relative to the single-rate baseline.
- The exposure model uses hypothetical prevalence and adverse-outcome probabilities.
- A five-control pilot audit found one ambiguous prompt. The complete sample did not receive manual review.

## Related research

[Bio-capability probing: evaluating transfer of learned monitors](https://github.com/allanochola/bio-capability-probing)

Both projects investigate whether learned safeguards retain their effectiveness outside the distributions used to develop them.

---

[Return to the original detector study](../README.md)
