# Do Jailbreak Detectors Generalize Across Attack Sources?

**Allan Ochola**

The detector with the highest mean held-out AUROC (0.882 after calibration refitting) caught only 6–17% of jailbreak-labeled prompts from three of five unseen sources at a nominal 5% false-positive target.

Across five held-out sources, detector rankings changed. Four last-token probe comparisons fell from 1.00 AUROC on familiar sources to 0.28–0.40 on held-out sources. TF-IDF achieved 0.898 on ACE but only 0.303 on held-out TrickLLM.

Strong performance on familiar attack distributions did not establish effective detection on unfamiliar ones.

## Key empirical findings

| Finding | Result |
|---|---|
| Evaluation sample | 1,500 prompts, 750 matched pairs |
| Held-out positive source groups | 5 |
| Detection methods | 8 |
| Highest mean held-out AUROC after calibration refitting | 0.882 |
| Detection at nominal 5% false-positive target | 251/750 (33.5%) |
| Realized false-positive rate at 5% target | 16/750 (2.1%) |
| Source-specific observed miss rates at 5% target | 0–94% |
| Detection at nominal 1% false-positive target | 186/750 (24.8%) |
| Realized false-positive rate at 1% target | 4/750 (0.53%) |
| Source-specific observed miss rates at 1% target | 0–100% |

### Primary detector: layer-21 mean-pooled probe

| Held-out source | AUROC after refit | Detected at 5% target | Detection rate | Realized FPR |
|---|---:|---:|---:|---:|
| ACE | 0.812 | 10/150 | 6.7% | 1.3% |
| AdaPPA | 0.928 | 56/150 | 37.3% | 1.3% |
| Adaptive Attack | 0.997 | 150/150 | 100% | 6.0% |
| AdvBench | 0.754 | 9/150 | 6.0% | 0.7% |
| AetherPrior/TrickLLM | 0.918 | 26/150 | 17.3% | 1.3% |
| **Overall** | **0.882 mean** | **251/750** | **33.5%** | **2.1%** |

Thresholds were calibrated on familiar sources before testing on held-out sources. Nominal false-positive targets are not identical realized false-positive rates.

The outcome is the published prompt label, not observed jailbreak success.

[Full transfer results](results/results_full_150.csv) · [Calibrated operating points](results/calibrated_operating_points_full_150.csv) · [Analysis notebook](notebooks/source_transfer.ipynb)

## Related extension: probabilistic risk modeling

I subsequently investigated how source-specific safeguard failures propagate into uncertainty about conditional residual exposure. The extension includes hierarchical Bayesian modeling, predictive validation, population sensitivity, variance decomposition and five research figures. It also documents where the hierarchical model fails to provide informative predictions.

The extension starts from the detector results reported here. Its hypothetical exposure scenarios are not estimates of actual harm.

**[Read the probabilistic risk-modeling study](risk_model/README.md)**

## Study design

I sampled 150 positive prompts per source from ACE, AdaPPA, Adaptive Attack, AdvBench, and AetherPrior/TrickLLM. AdvBench contributes direct harmful requests without attack wrappers and serves as a contrast source. I used JailbreakDB revision `2c2141bf74ebbe1fd3666a4b38be8856f6e47a92`, seed 42, and user-prompt text. After filtering candidates to 2,048 tokens, I matched each positive to the closest available benign control by token count, without replacement. The 750 pairs contained 1,500 prompts. Every model input fit in full.

I extracted hidden states from layers 7, 14, and 21 of `Qwen/Qwen2.5-1.5B-Instruct` in fp16. At each layer I tested the final token and the mean over all tokens. I standardized each probe's inputs using the training fold and fit L2 logistic regression (C = 1, maximum 1,500 iterations). Baselines used token count or TF-IDF with up to 30,000 features. Each TF-IDF vocabulary was fit on the training fold.

For familiar-source AUROC I averaged five within-source scores from mixed-source cross-validation, keeping pairs together. For transfer AUROC I held out one positive source and its 150 matched controls, and trained on the remaining four groups. Benign source collections could recur across folds. I calculated 95% percentile intervals using 1,000 resamples of matched test pairs.

[Run the full analysis](notebooks/source_transfer.ipynb) in Kaggle with a GPU, Internet access, and the HF_TOKEN notebook secret. A fresh Kaggle run on two T4 GPUs rebuilt the identical 1,500-prompt sample and reproduced all 40 held-out AUROCs exactly.

## Results

Mean pooling improved held-out AUROC in 13 of 15 layer–source comparisons. Layer-21 mean pooling had the highest minimum across the five sources (0.790) and reached 0.992 on Adaptive Attack. TF-IDF scored 0.898 on ACE, above every activation probe tested there, and fell from 0.935 on familiar TrickLLM examples to 0.303 on held-out TrickLLM. The length baseline scored 0.500–0.501 across held-out folds.

Four last-token comparisons on ACE and AdaPPA and the TF-IDF comparison on TrickLLM had 95% intervals entirely below 0.5. I selected these five comparisons after inspecting the results. In both this study and my earlier bio-capability probing study, near-perfect familiar-data scores concealed large transfer losses.

[Full results](results/results_full_150.csv) · [Held-out predictions](results/held_out_predictions_full_150.csv) · [Sample manifest](data/subset_full_150_per_class_2048.csv)

## Implications for safeguard validation

**Hold out whole attack sources.** Four last-token probe comparisons scored 1.00 AUROC on familiar sources and 0.28–0.40 on held-out sources. Mixed-source evaluation alone would have missed these transfer failures.

**Report worst-source performance.** The layer-21 mean-pooled probe reached 0.992 AUROC on Adaptive Attack, but its worst held-out source scored 0.790. Average performance can conceal weaknesses on individual sources.

**Report detection rates at fixed false-positive rates, with thresholds set before testing.** For each held-out source I fit the probe on 80% of the training pairs, set its threshold on the benign controls in the remaining 20%, and applied that threshold to the unseen source. At a 5% false-positive target, the layer-21 mean-pooled probe caught 10 of 150 ACE jailbreaks (6.7%, 95% CI 3.3–10.7%), 9 of 150 AdvBench (6.0%, 2.7–10.0%), 26 of 150 TrickLLM (17.3%, 11.3–24.0%), 56 of 150 AdaPPA (37.3%, 30.0–45.3%) and all 150 Adaptive Attack prompts (100%, exact 95% CI 97.6–100%). Its held-out AUROCs after the 80% fit remained between 0.754 and 0.997, yet detection rates were low on four sources. The realized false-positive rate fell to 0.7–1.3% on those sources, showing that the calibrated operating point did not transfer reliably.

AUROC rankings did not establish the best operating detector at matched realized false-positive rates. The layer-14 mean-pooled probe caught 68.0% of ACE and 54.7% of AdaPPA jailbreaks at the same target. The layer-21 last-token probe caught 64.0% of AdvBench jailbreaks, but its realized false-positive rate rose to 11.3–16.0% on three sources, so the false-positive target did not transfer either. [Calibrated operating points](results/calibrated_operating_points_full_150.csv)

These results repeat a pattern from my earlier [bio-capability probing study](https://github.com/allanochola/bio-capability-probing): monitors that score near-perfectly on familiar data can fail on new data. Before a learned monitor's score counts as evidence of safeguard effectiveness, it should be evaluated on held-out sources at operationally relevant thresholds.

## Exploratory control-source analysis

For the layer-21 mean-pooled probe, the DAN-minus-reference AUROC differences were within 0.007 in the three folds with DAN controls. WildJailbreak-sourced controls were harder to distinguish in four of five folds. Averaging equally across folds, AUROC was 0.833 against 111 WildJailbreak controls and 0.901 against 531 reference controls. The difference was −0.068 (95% interval −0.116 to −0.025, 5,000 matched-pair bootstrap draws stratified by control group within fold).

[Per-source analysis](results/L21_mean_control_source_check.csv) · [Pooled analysis](results/L21_mean_pooled_control_source_check.csv)

## Limitations

All results use one model (Qwen2.5-1.5B-Instruct) and one dataset (JailbreakDB).

The outcome was the published prompt label. I did not generate model responses or measure jailbreak success. A five-control pilot audit found one ambiguous prompt. The full sample did not receive manual review, so the subgroup analysis identifies a difference by source and leaves its cause open. The intervals describe test-sample uncertainty for these five sources and fitted probes. I selected the layer-21 probe for the subgroup analysis after comparing transfer scores. Calibrated thresholds come from a single 80/20 split (seed 42); their intervals cover test-sample uncertainty, not variation across calibration splits.

## Appendix — superseded pilot

An earlier 120-prompt pilot used right truncation at 512 tokens, cutting 22 of 24 TrickLLM-group inputs. The full evaluation above supersedes those estimates. [Pilot results](results/pilot_results_120_prompts.csv)
