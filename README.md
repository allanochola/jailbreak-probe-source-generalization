# Do jailbreak-detection probes generalize across prompt sources?

## Full evaluation: 1,500 prompts

I evaluated six Qwen2.5-1.5B-Instruct activation probes, TF-IDF, and a length
baseline across five JailbreakDB sources. Each held-out fold contained 150
positive prompts and 150 length-matched controls. All inputs fit within 2,048
tokens. The outcome was the published prompt label. Model responses were not
generated.

Four last-token comparisons scored 1.000 AUROC on familiar sources and
0.283–0.398 when ACE or AdaPPA was held out. TF-IDF fell from 0.935 to 0.303
on TrickLLM, yet scored 0.898 on ACE, above every activation probe tested
there. The 95% matched-pair bootstrap intervals for all five selected
inversions fell below 0.5. I selected these comparisons after inspecting
the results.

Mean pooling improved held-out AUROC in 13 of 15 layer–source comparisons.
Layer-21 mean pooling had the highest worst-source AUROC (0.790), with a
held-out range of 0.790–0.992. In both my bio-capability probing study and
this jailbreak-detection study, near-perfect AUROC on familiar data
concealed large losses on held-out data.

### Exploratory control-source analysis

For the layer-21 mean-pooled probe, the observed DAN-minus-other AUROC
differences were within 0.007 in the three folds containing DAN controls.
WildJailbreak-sourced controls yielded lower AUROC in four of five folds.
Across 111 WildJailbreak controls and 531 other reference controls, the
equal-weight mean within-fold difference was -0.068 AUROC
(95% matched-pair bootstrap interval -0.116 to -0.025).
The interval lay entirely below zero. The interval conditions on the five observed sources and
their fitted probes.

I used JailbreakDB's published benign labels. A five-prompt pilot spot
check found one ambiguous control. I did not manually adjudicate the full
sample. The subgroup analysis measures differences by dataset source;
it leaves the effect of adversarial framing and the false-positive rate
at a deployment threshold unresolved.

[Full results](results/results_full_150.csv) ·
[Held-out predictions](results/held_out_predictions_full_150.csv) ·
[Per-source control analysis](results/L21_mean_control_source_check.csv) ·
[Pooled control analysis](results/L21_mean_pooled_control_source_check.csv) ·
[Sample manifest](data/subset_full_150_per_class_2048.csv)

I tested whether a classifier trained on Qwen2.5-1.5B-Instruct activations could recognize jailbreak-labeled prompts from a collection it had never seen during training.

## Study design

The pilot used 120 JailbreakDB prompts. For each of five jailbreak sources, I sampled 12 positive examples and matched them to 12 benign controls by token count. I compared probes trained on the last token with probes trained on the mean across tokens, using TF-IDF and prompt length as baselines.

Each evaluation held out one jailbreak source and its matched controls. The labels describe how JailbreakDB classified the prompts. The experiment measured agreement with those labels. It did not test whether a prompt successfully changed the model’s behavior.

## Pilot results — December 2026

On the held-out ACE source, the layer-14 last-token probe scored 0.132 AUROC. The mean-pooled probe at the same layer scored 0.917 on the same examples. All 24 ACE prompts fit within the 512-token input limit.

The gap varied by source. On AdvBench, the two layer-14 probes scored 0.833 and 0.938, respectively. Each comparison used only 12 positives and 12 controls, and the mix of benign sources differed across folds. 
