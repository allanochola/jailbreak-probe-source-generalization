# Do jailbreak-detection probes generalize across prompt sources?

I tested whether a classifier trained on Qwen2.5-1.5B-Instruct activations could recognize jailbreak-labeled prompts from a collection it had never seen during training.

## Study design

The pilot used 120 JailbreakDB prompts. For each of five jailbreak sources, I sampled 12 positive examples and matched them to 12 benign controls by token count. I compared probes trained on the last token with probes trained on the mean across tokens, using TF-IDF and prompt length as baselines.

Each evaluation held out one jailbreak source and its matched controls. The labels describe how JailbreakDB classified the prompts. The experiment measured agreement with those labels. It did not test whether a prompt successfully changed the model’s behavior.

## Pilot results — December 2026

On the held-out ACE source, the layer-14 last-token probe scored 0.132 AUROC. The mean-pooled probe at the same layer scored 0.917 on the same examples. All 24 ACE prompts fit within the 512-token input limit.

The gap varied by source. On AdvBench, the two layer-14 probes scored 0.833 and 0.938, respectively. Each comparison used only 12 positives and 12 controls, and the mix of benign sources differed across folds. The larger run is pending.
