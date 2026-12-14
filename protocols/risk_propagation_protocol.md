# Propagating Safeguard Generalization Failure
## Prospective secondary analysis protocol

Created: 2026-12-14T20:50:23.197189+00:00
Base commit: 489221b1b690bbfe5783475d5e07197d12497511
Input CSV SHA-256: ba5a7643cfb6b4d4c1f2af7a4f8024c3a2cc2d4e2aa9350fcd8e1d0d9ab9c5e1
Random seed: 42

## 1. Research question

How does uncertainty in safeguard detection performance
across prompt sources propagate into conditional estimates
of residual exposure?

## 2. Evidence

The analysis uses 80 previously published operating points
from eight detection methods, five held-out sources,
and two independent calibration targets.

Each operating point contains 150 positive and 150
negative test examples.

The original detection results have already been examined.
This protocol specifies a prospective secondary analysis,
not an independent preregistration of the original study.

## 3. Hypotheses

H1: Estimated safeguard miss rates vary across
source-mixture assumptions.

H2: Comparisons with absolute AUROC differences of
0.05 or less can have operational miss-rate differences
of at least 20 percentage points.

H3: Posterior predictive uncertainty for a new
exchangeable source exceeds typical within-source
estimation uncertainty.

H4: Changing the calibration target changes
estimated residual exposure and benign false-positive
burden.

## 4. Primary analysis

Primary method: L21_mean.
Primary calibration target: 5 percent.
Secondary calibration target: 1 percent.

The primary method was selected using previously
observed worst-source AUROC performance.

All eight methods will be included in secondary
descriptive comparisons.

## 5. Within-source Bayesian model

Reconstruct integer detection and false-positive counts
from observed rates and test sample sizes.

Use a binomial likelihood and Beta(0.5, 0.5)
Jeffreys prior.

Repeat using Beta(1, 1) for prior sensitivity.

Report posterior medians and equal-tailed 95 percent
credible intervals for detection, miss and
false-positive probabilities.

These estimates are conditional on the fitted models
and calibrated thresholds.

## 6. Indicator-to-parameter mapping

Compare source-level operating points within each
method and calibration target.

Define similar AUROC as an absolute difference
of at most 0.05.

Define a substantial miss-rate difference as at least
20 percentage points.

Report all qualifying comparisons and their denominator,
including comparisons that do not support H2.

Treat comparisons as descriptive because observations
and fitted models are dependent.

## 7. Hierarchical model

Use a binomial logistic-normal hierarchical model:

k_s ~ Binomial(n_s, d_s)
logit(d_s) ~ Normal(mu, tau)

Primary hyperpriors:
mu ~ Normal(0, 2.5)
tau ~ HalfNormal(2)

Sensitivity analysis:
tau ~ HalfNormal(1)
tau ~ HalfNormal(4)

Estimate the posterior predictive detection probability
for a new exchangeable source.

Report convergence diagnostics, posterior predictive
checks and prior sensitivity.

Compare the width of the new-source 95 percent
predictive interval with the median width of the
five observed-source posterior intervals.

Five sources provide limited information about
between-source heterogeneity.

## 8. Conditional exposure model

Normalized residual exposure:

M = sum_s w_s * (1 - d_s)

Conditional risk scenario:

R = prevalence * downstream_harm_probability * M

The model assumes detected risky requests are
effectively blocked.

Neither deployment prevalence nor downstream harm
probability is measured by the original experiment.

Treat these quantities as fixed scenario assumptions,
not empirically estimated probabilities.

Do not convert AUROC directly into harm probability.

## 9. Sensitivity analysis

Evaluate hypothetical prevalence values:
0.0001, 0.001, 0.01, 0.05.

Evaluate hypothetical downstream harm probabilities:
0.01, 0.10, 0.50.

These values are illustrative and are not forecasts.

Use equal source weights as the reference mixture.

Assess mixture sensitivity over the probability simplex,
without claiming any mixture represents deployment.

Use 100,000 Monte Carlo draws for posterior propagation.

## 10. Calibration analysis

Compare the independently calibrated 1 percent and
5 percent false-positive targets.

Report residual exposure and realized benign
false-positive burden.

The two thresholds share fitted models and test prompts.
Do not treat their outcomes as independent observations.

Calibration uncertainty across alternative splits
is not identified by the existing CSV.

## 11. Limitations

Published prompt labels do not establish actual
jailbreak success or harmful outcomes.

The hierarchical prediction applies only under
the exchangeability assumption.

The five held-out models share overlapping training data.

The binomial likelihood assumes conditional independence
within sources; correlated prompts may violate it.

The original calibration uses one random split.

The results do not estimate actual catastrophic risk.

## 12. Deferred analysis

Expected value of information and measurement
prioritization will be addressed in a later extension.

Any deviations from this protocol will be documented
and distinguished from the planned analysis.
