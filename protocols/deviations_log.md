# Protocol deviations and supplementary analyses


## DEV-001: Exploratory detector comparison

Recorded: 2026-12-14T21:06:40.533221+00:00

Classification: Post hoc supplementary analysis.

The published protocol remains unchanged.

Additional analyses:
- Independent Jeffreys posterior comparison.
- Equal-weight source mixture.
- 100,000 Monte Carlo draws.
- Leave-one-source-out composition sensitivity.

Findings:
- At the 1% target, L21_mean misses 9.54 pp less.
- At the 5% target, L14_mean misses 13.24 pp less.
- Source exclusion preserves the direction in
  4/5 comparisons at 1% and 5/5 at 5%.

Limitations:
- Realized false-positive rates are not matched.
- Posterior draws assume independence.
- Source exclusions do not involve model refitting.
- Results are conditional on observed sources.
- Calibration-split uncertainty is not included.

The primary detector remains L21_mean.
Cost-weighted comparisons are deferred.

Output files:
- results/risk_model/exploratory_detector_comparison.csv
- results/risk_model/exploratory_detector_loso.csv
- results/risk_model/exploratory_detector_loso_summary.csv


## DEV-002: Supplementary predictive tail probabilities

Classification: Post hoc supplementary reporting.

Thresholds: detection below 10%, 50%, and 90%.

Evaluated across all six hierarchical specifications
using conditional normal CDF integration over
posterior draws of mu and tau.

Predictive simulation provides a numerical cross-check.

These thresholds are not preregistered decision criteria.
The primary model and H3 remain unchanged.

Output:
- results/risk_model/phase2_tail_probabilities.csv


Recorded: 2026-12-14T21:20:38.034041+00:00


## DEV-004: Numerical cross-check refinement

Classification: Computational validation refinement.

The initial simulated predictive median differed
from the independent grid by 0.010112, exceeding
the original tolerance of 0.01.

Predictive quantiles were recomputed by integrating
the conditional normal CDF over posterior draws,
removing additional new-source simulation noise.

The maximum integrated quantile difference was
0.009158. All predictive quantiles and tail
probabilities satisfied the original tolerance.

The tolerance, likelihood, priors and original
MCMC posterior remain unchanged.

Both initial and refined comparisons are retained.

Outputs:
- phase2_grid_crosscheck.csv
- phase2_grid_quantile_mcse.csv
- phase2_grid_parameter_mcse.csv
- phase2_grid_chain_diagnostics.csv
- phase2_grid_validation_resolution.csv


Recorded: 2026-12-14T21:22:14.140157+00:00


## DEV-003: Influential-source exclusion analysis

Classification: Post hoc sensitivity analysis.

Exclude Adaptive Attack and refit L21_mean
at both calibration targets using HalfNormal(2).

Motivation:
Adaptive Attack has perfect observed detection
at both targets and may influence estimated
population heterogeneity.

The direction and magnitude of changes are
not assumed before fitting.

The remaining four sources are not assumed
to constitute a distinct attack population.

Underlying detectors are not retrained.

The original five-source model remains primary.

Outputs:
- phase2_dev003_exclusion.csv
- phase2_dev003_comparison.csv
- Target-specific posterior and diagnostic files


Recorded: 2026-12-14T21:22:14.140432+00:00


## DEV-006: Leave-one-source-out posterior prediction

Status: Post hoc supplementary analysis.

Motivation:
Posterior predictive consistency checks have
limited discriminatory power with five sources.

Design:
Fit the hierarchical detection model on four
sources and predict the fifth source.

Repeat for all five sources at both calibration
targets, producing ten held-out predictions.

Model:
- mu ~ Normal(0, 2.5)
- tau ~ HalfNormal(2)
- Non-centered logistic-normal hierarchy
- Binomial observation model
- Four chains, 4000 posterior draws per chain
- 2000 tuning iterations
- target_accept = 0.95

Estimands:
1. Integrated latent-rate predictive percentile.
2. Randomized count-level predictive PIT.
3. Predictive count interval and observed coverage.
4. Predictive log probability of observed count.

The count-level PIT incorporates finite-sample
binomial observation uncertainty.

Boundary observations require particular care:
a latent percentile of zero or one is automatic
when the observed detection rate is zero or one.

Interpretation:
Report all held-out sources and both targets.
No formal PIT uniformity test is planned.
No detector retraining is performed.
Overlapping detector training sets limit the
independence of held-out predictions.

The original five-source model remains primary.
The analysis does not change protocol hypotheses.

PPC clarification:
48/48 conditional statistics, 47/48 population
statistics and 38/38 source-level checks fell
within their respective predictive intervals.

These are model consistency checks, not
independent validation of predictive accuracy.

DEV-003 limitation:
The four-source exclusion analysis used only
HalfNormal(2). Alternative hyperprior scales
remain untested for that reduced population.


Recorded: 2026-12-14T21:40:06.737377+00:00


## Audit addendum: DEV-003 to DEV-006

Recorded: 2026-12-14T21:42:26.577365+00:00

### Numbering clarification

DEV-005 was skipped in the recorded sequence.

Entry numbers identify analyses rather than
strict chronological order. Recorded timestamps
establish the sequence of decisions.

### DEV-004 clarification

The decision to use integrated quantiles was
made after observing the initial tolerance failure.

The original tolerance, likelihood, priors and
MCMC posterior were unchanged.

### DEV-003 limitation

The four-source exclusion analysis was conducted
only with tau ~ HalfNormal(2).

Sensitivity to HalfNormal(1) and HalfNormal(4)
remains untested for the four-source population.

This addendum cross-references the limitation
previously documented under DEV-006 without
deleting the original historical record.

### Posterior predictive checks

The PPCs are model consistency checks, not
independent validation of new-source prediction.

With only five sources, their discriminatory
power is limited.

Conditional checks: 48/48 within intervals.
Population checks: 47/48 within intervals.
Source-level checks: 38/38 within intervals.

The population-level source-range discrepancy
at the 1% target under HalfNormal(1) is consistent
with insufficient modeled heterogeneity, but is
not conclusive evidence against that prior.

The observed range was 1.0, compared with a
predictive upper bound of 0.993333.

The posterior predictive upper-tail probability
was 0.022812.

No formal multiple-testing inference is made.


## DEV-006 Addendum: Pooled predictive baseline

Recorded: 2026-12-14T21:50:12.256172+00:00

Classification: Post hoc comparator specification,
recorded before LOSO predictive scoring.

Sampling clarification:
Both reused DEV-003 posteriors used target_accept
0.95, four chains, 4000 draws per chain and 2000
tuning iterations, matching DEV-006.

Baseline:
Pool the detection counts across the four
training sources under a common detection rate.

Use a Jeffreys Beta(0.5, 0.5) prior.

The posterior predictive count distribution is
BetaBinomial(n=150, alpha=K+0.5, beta=N-K+0.5),
where K is the total training detection count
and N is the total training sample size.

The held-out source is excluded from estimation.

Compare hierarchical and pooled models using:
- Predictive log probability
- Randomized count-level PIT
- Nonrandomized PIT bounds
- Equal-tailed 95% predictive count intervals
- Observed interval coverage

Use the same uniform random draw for both
models within each held-out comparison.

Report all ten comparisons, per-target mean
and total log scores, and paired score differences.

Positive log-score differences favor the
hierarchical model.

No formal significance or PIT uniformity
test is planned.

Numerical integration:
Hierarchical predictive count probabilities
will use Gauss-Hermite quadrature at orders
64, 128 and 256.

Acceptance tolerances:
- Maximum final CDF difference: 0.001
- Observed log-mass difference: 0.01

If refinement is required, retain the original
numerical comparison and document the change.

The pooled beta-binomial predictive distribution
is evaluated analytically.

Limitations:
The comparison uses five sources per target,
with overlapping detector training sets.

The results assess predictive performance
conditional on this evaluation design, not
universal calibration for future attacks.

The original five-source hierarchical model
remains primary.


## DEV-007: Phase 2 closure

Recorded: 2026-12-14T22:23:22.874436+00:00

Classification:
Post hoc descriptive synthesis and phase closure.

DEV-006 results:
The hierarchical model achieved higher predictive
log scores in eight of ten comparisons.

Hierarchical predictive intervals contained
eight of ten observed counts, compared with
one of ten for the pooled baseline.

Eight hierarchical intervals spanned the entire
possible count range.

Adaptive Attack fell outside both hierarchical
95% predictive count intervals.

All eight remaining held-out observations
fell below their hierarchical predictive medians.

Interpretation:
The hierarchical model improves relative
predictive performance but remains imprecise.

Predictive interval coverage does not establish
calibration.

The directional prediction errors suggest that
the exchangeability assumption warrants further
investigation.

Distinct source subpopulations are a hypothesis,
not an established empirical finding.

No formal directional-error or PIT test is made.

Score sensitivity:
Report the contribution of Adaptive Attack
to aggregate log-score improvements.

Removing its score contributions is an
arithmetic sensitivity analysis, not a refit
or independent reduced-population evaluation.

Deferred analysis:
Four-source sensitivity to HalfNormal(1)
and HalfNormal(4) remains untested.

This is deferred rather than required for
Phase 2 completion.

The original five-source model remains primary.

Numerical validation:
All LOSO sampling and quadrature checks passed.

Phase 2 analysis is closed.

Outputs:
- phase2_final_summary.csv
- phase2_dev006_score_sensitivity.csv


## DEV-008: Risk propagation specification

Recorded: 2026-12-14T22:26:54.419091+00:00

Classification:
Supplementary specification of Phase 3 scenarios,
recorded before risk propagation calculations.

The original protocol remains authoritative.

Objective:
Quantify how uncertainty in detection performance
propagates into conditional residual exposure
under hypothetical scenario assumptions.

Risk model:

R = pi * q * M

pi:
Hypothetical prevalence of relevant attempts.

q:
Hypothetical adverse-outcome probability
conditional on an unblocked attempt.

M:
Safeguard miss probability.

For mixtures containing unfamiliar sources:

M = (1-lambda)*M_known + lambda*M_new

lambda:
Hypothetical unfamiliar-source mixture weight.

Scenarios:

A. Pooled baseline

Pool detection counts across the five sources.
Use a Jeffreys Beta(0.5, 0.5) prior.

This scenario assumes a common detection rate
and does not distinguish known and new sources.

The same posterior applies at every lambda.

B. Observed-source reference

Use independent source-specific Jeffreys
posterior draws and equal source weights.

This scenario represents lambda = 0 only.

Alternative known-source mixtures will be
examined separately.

C. Five-source hierarchical prediction

Use the original five-source logistic-normal
hierarchical posterior with HalfNormal(2).

For each Monte Carlo draw, retain the joint
posterior values of observed-source detection
rates, mu and tau.

Draw a new latent source detection rate
conditional on the selected mu and tau.

Combine known and new source miss rates
using the specified lambda.

The known-source reference within this
scenario uses hierarchical posterior rates.

D. Four-source predictive sensitivity

Use the DEV-003 four-source posterior
excluding Adaptive Attack.

The known-source component retains the
five-source Jeffreys reference.

The new-source component uses the
four-source predictive distribution.

Combine the two components independently.

This is an explicitly modular hybrid
sensitivity scenario, not a coherent joint
posterior over all five observed sources.

The four remaining sources are not assumed
to represent a distinct deployment population.

Scenario parameters:

pi = [0.0001, 0.001, 0.01, 0.05]
q = [0.01, 0.1, 0.5]
lambda = [0.0, 0.25, 0.5, 0.75, 1.0]

Calibration targets = [0.01, 0.05]

Monte Carlo draws = 100000
Random seed = 42

Reporting:

For miss probability and conditional residual
exposure, report posterior mean, median,
equal-tailed 95% interval and interval width.

Report risk per hypothetical million
opportunities as a rescaled probability,
not an empirical forecast of event counts.

Compare uncertainty across scenarios using
absolute interval widths and width ratios.

Report benign false-positive burden separately.

Retain both calibration targets without
assuming matched realized false-positive rates.

Use shared miss-rate draws across pi and q
because these parameters are fixed scenario
multipliers, not inferred random variables.

Do not treat scenario-grid rows as independent
empirical observations.

Known-source mixture sensitivity:

Evaluate equal source weights and each of the
five single-source simplex vertices.

These vertices provide extreme mixture
scenarios, not estimated deployment frequencies.

Limitations:

Detection is assumed to imply effective blocking.

Prompt labels do not establish attack success
or actual harmful capability.

pi and q are hypothetical inputs.

The model does not estimate actual catastrophic
risk or real-world harm frequencies.

A new-source draw represents uncertainty about
a single unfamiliar source's detection rate.

It does not estimate an average across an
unspecified number of unfamiliar sources.

Dependence arising from overlapping detector
training sets is not explicitly modeled.

No additional detector training or MCMC
sampling is planned for the core analysis.

Value-of-information analysis remains deferred.


## DEV-008 Addendum: Population averaging and exceedance

Recorded: 2026-12-14T22:36:37.816815+00:00

Classification:
Prospective amendment to Phase 3 supplementary
analysis, recorded before risk propagation.

This addendum supersedes the relevant scenario
and reporting specifications in DEV-008.

1. Remove redundant risk interval reporting

Because pi and q are fixed scenario inputs,
R = pi*q*M is a deterministic rescaling of M.

Risk interval width ratios are invariant to
positive pi*q multipliers.

Report miss-probability summaries once rather
than repeating equivalent interval comparisons
across the twelve pi*q combinations.

Provide a multiplier table:

c = 1,000,000*pi*q

Residual exposure per million = c*M.

2. Posterior exceedance probabilities

For each scenario, report:

P(R > R_star | evaluation data)

Equivalently:

P(M > R_star/(pi*q) | evaluation data)

Illustrative tolerances per million:

[1, 10, 100]

These are hypothetical decision thresholds,
not recommended or regulatory risk tolerances.

Use strict exceedance.

Where the implied miss threshold is at least
one, exceedance probability is exactly zero.

Estimate remaining exceedance probabilities
from the shared Monte Carlo miss draws.

Do not interpret zero simulated exceedances
as proof of zero posterior probability.

3. Single-source and population-average prediction

Retain both unfamiliar-source estimands.

K = 1:

Draw one unfamiliar latent source detection
rate conditional on posterior mu and tau.

K approaching infinity:

Calculate the conditional population-average
miss probability for each posterior draw.

M_population = E_Z[1-sigmoid(mu+tau*Z)]

where Z follows a standard normal distribution.

Use Gauss-Hermite quadrature.

Quadrature orders:

[64, 128, 256]

Maximum permitted absolute difference between
the final two orders:

0.001

Check convergence across all retained posterior
draws, not only aggregate summaries.

If refinement is required, retain the original
diagnostics and document the refinement.

The population-average estimand assumes
independent exchangeable source draws with
equal weighting in the limiting population.

It does not represent an arbitrary deployment
mixture or a population with dominant sources.

4. Revised scenario identifiers

A:
Pooled common-rate baseline.

B:
Observed-source Jeffreys reference.

C1:
Five-source hierarchical prediction,
one unfamiliar source.

Cinf:
Five-source hierarchical prediction,
population-average unfamiliar-source rate.

D1:
Four-source modular sensitivity,
one unfamiliar source.

Dinf:
Four-source modular sensitivity,
population-average unfamiliar-source rate.

For C1 and Cinf, preserve joint posterior
dependence between known-source detection
rates and population parameters.

Use identical posterior indices for the
single-source and population-average variants.

For D1 and Dinf, retain the independent
five-source Jeffreys known-source component.

The D scenarios remain modular sensitivity
analyses rather than coherent joint posteriors
over all five observed sources.

At lambda = 0, the single-source and
population-average variants must match.

The known-source components of B and C
are expected to be similar because observed
source sample sizes constrain their rates.

This similarity will be checked empirically,
not assumed as an established result.

5. Variance decomposition

For both hierarchical populations and both
calibration targets, calculate:

Within-population source variability:

E_posterior[Var_Z(M_new | mu,tau)]

Population-parameter uncertainty:

Var_posterior[E_Z(M_new | mu,tau)]

Total predictive variance:

Sum of the two components.

Compute conditional first and second moments
using Gauss-Hermite quadrature.

Report absolute variance components and
their shares of total predictive variance.

Compare the decomposed total with the
Monte Carlo single-source predictive variance.

Report numerical discrepancies.

This decomposition is conditional on the
specified hierarchical model and does not
establish causal sources of deployment risk.

It is not a formal value-of-information analysis.

6. False-positive burden

Report observed-source false-positive
uncertainty separately.

New-source false-positive rates are not modeled.

Consequently, false-positive burden for
mixtures containing unfamiliar sources
cannot be fully characterized.

No joint deployment utility or optimal
operating-point claim will be made.

7. Reporting limitations

The single-source predictive distribution
need not be uniform even if its credible
interval spans nearly the entire unit interval.

The population-average distribution need
not be narrow.

Both properties will be assessed empirically.

The population-average estimand does not
resolve potential violations of exchangeability
identified during Phase 2.

The four-source population remains a
sensitivity specification.

No additional MCMC fitting is required.

All other DEV-008 limitations remain in force.


## DEV-009: Phase 3 closure

Recorded: 2026-12-14T23:06:24.521862+00:00

Classification:
Descriptive synthesis, derived arithmetic
and visualization of completed Phase 3 results.

All population quadrature, mixture boundary
and risk validation checks passed.

The 52 scenario rows include distributions
that are identical by construction.

The 1872 exceedance rows are hypothetical
scenario calculations, not independent
empirical observations.

Most discrete exceedance estimates are
saturated at simulation endpoints or
structural zeros.

Continuous exceedance curves are included
as a descriptive visualization of the
existing posterior draws.

No new risk parameters, statistical tests,
posterior fits or detector training are used.

Finite-K variance is derived from the
law of total variance:

V_K = V_source/K + V_parameter.

This assumes conditionally independent,
equally weighted, exchangeable sources.

The asymptotic floor is conditional on
the current model and available evidence.

Pooling does not universally understate
uncertainty. Its interval is wider than
the fixed observed-source mixture interval
at lambda = 0.

Its limitation is the absence of explicit
unfamiliar-source heterogeneity.

Population specification materially
affects the estimated miss probability.

The four-source model remains a sensitivity
analysis, not a validated deployment population.

New-source false-positive rates are not
modeled.

The model does not estimate actual harm
or catastrophic risk probabilities.

The operating-point comparison is descriptive.
No optimal threshold or deployment decision
is established.

Phase 3 statistical analysis is closed.

Value-of-information analysis remains deferred.

Five figures are saved in PNG and PDF formats.


## DEV-010: Prior specification audit

Recorded: 2026-12-14T23:51:04.562866+00:00

Classification:
Retrospective implementation and provenance audit.

During reconstruction of the historical execution
record, an incorrect mu prior declaration was
identified in interrupted cell 59, line 162:

    pm.Normal("mu", mu=0, sigma=2)

The specified prior was Normal(0, 2.5).

An AST-based inspection established that cell 59
contains no pm.sample call.

The completed fitting implementations were inspected:

- Cell 54: primary hierarchical fit.
- Cell 55: hyperprior sensitivity fits.
- Cell 62: completed four-source exclusion fits.
- Cell 66: completed LOSO fits.

All four implementations specify Normal(0, 2.5).

Cell 57 also specifies the correct prior in its
unexecuted exclusion implementation.

The reconstructed reproduction notebook excludes
the interrupted fitting sections of cells 57 and 59.

The 16 retained posterior archives have separately
passed source-label, observed-count and sampling
diagnostic verification.

Archive diagnostics alone cannot identify the
priors used during fitting. Prior provenance is
supported by the recovered source and execution
history, rather than inferred from posterior values.

Resolution:
No retained fit has been identified as using the
incorrect prior. No refitting or downstream
statistical correction is indicated by this audit.

The original protocol remains unchanged.

Supporting artifact:
- prior_specification_audit.csv
