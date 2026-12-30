# Experiment 001 — style, not strength

**Status:** protocol; no results.

**Hypothesis.** A compact profile learned from demonstrations predicts a player's choices better than a skill-only policy on unseen episodes.

**Product hypothesis.** A player-conditioned agent can serve as a repeatable sparring partner for a specific opponent's play style, not merely as a strong opponent. This is a hypothesis to test, not a demonstrated esports benefit. Use synthetic profiles first; real players and any individual replicas require authorized, consenting data.

## Design

- Begin with synthetic players in a permitted, deterministic toy environment. Separate movement, defence and attack preferences from skill; include equally skilled, distinct styles.
- Adapter v0: reset(seed), observe(), legal_actions(), step(action) → observation, reward, done. Version environment, observation schema and actions.
- Compare a pooled/skill-matched policy, per-style behaviour cloning, and a shared style-conditioned policy. Same observations and action constraints.
- Train on 5, 10, 30, 100, 300 and 700 complete episodes per style. Hold out complete episodes, opponents and seeds; never split adjacent ticks across train and test. Freeze test data and parameters before evaluation.
- Run 10 fixed seeds; record sample count, training time, inference latency, memory and failures.

Compare additional rules/statistical and nearest-neighbour retrieval baselines as specified by the [benchmark matrix](benchmark-matrix.md). The matrix proposes numerical decision thresholds; review and freeze them before accessing the final held-out outcomes.

## Statistical sample-size planning

The real-player primary endpoint is a **paired player-level** mean difference in held-out style divergence between S1 and the strongest pre-selected baseline, averaged over independent matched test bouts per player. Episodes/ticks from the same player are correlated, not independent participants. The synthetic pilot will use independent generated player identities and fixed seeds; ten seeds are repeated runs, not ten human subjects.

Set two-sided significance alpha = 0.05 (95% confidence intervals), target power 0.80. Define the minimum practically important absolute effect Delta before evaluation, and estimate the standard deviation sigma_d of paired player-level differences on a development-only pilot. Standardised paired effect d = Delta / sigma_d. The approximate normal-theory planning equation is:

`N = ceil(((z_(1-alpha/2) + z_(power)) / d)^2)`

For alpha = 0.05 and power 0.80, the numerator is approximately 7.85. A finite-sample paired t-test requires slightly more independent players; use exact power calculation for the frozen plan.

| Assumed paired effect d | Normal approximation N | Approximate paired t-test N | Recruit at 15% attrition (t-test) |
|---|---:|---:|---:|
| 0.8 (large) | 13 | 15 | 18 |
| 0.5 (medium) | 32 | 34 | 40 |
| 0.3 (small-to-medium) | 88 | 90 | 106 |
| 0.2 (small) | 197 | 199 | 235 |

Examples are planning assumptions: 100 valid independent players is a plausible initial target if a meaningful effect is around 0.3 paired standard deviations; it is not a proven requirement, and 95% confidence is not 95% style accuracy. Different endpoints, between-player randomised designs, team-clustered data or multiplicity require their own calculations.

Run a small pilot (suggest 12–20 consenting independent players after a synthetic sanity check; two-person internal feasibility is not inferential evidence). Include representative styles and skill bands and hold out complete matches, opponents and seeds for each. Estimate per-player variance, within-player correlation and missing/aborted-bout rates. Freeze the primary baseline, meaningful threshold, sample size, analysis and exclusion rules using only pilot/development data. Use paired player-level inference and report player-cluster bootstrap 95% CIs. The number of training bouts per player is a separate learning-curve variable (5, 10, 30, 100, 300, 700 as feasible); allocate additional held-out bouts, not part of the training counts. Do not publish actual sample sufficiency before measurements.

## Measures

- Action prediction: held-out log loss and accuracy.
- Style fidelity: distance between distributions of movement, defence and attack choices in matched situations. Report each component, not only a composite.
- Skill: outcome and reward separately; style similarity must not be inferred from win rate.
- Generalisation: unseen opponents and initial conditions. Report performance against the pooled baseline with uncertainty.
- Targeted sparring: in matched, unseen states and closed-loop bouts, compare the conditioned opponent with an equally skilled generic opponent and a shuffled profile. Measure whether the conditioned agent reproduces the reference opponent's tactical choices and characteristic vulnerabilities. If fidelity is established, a separate randomized training study can test whether targeted practice improves subsequent performance against held-out reference behavior; distinguish that benefit from imitation accuracy and general practice effects.
- Human recognition, later: randomised blind pairs of new matched bouts, own learned style vs equally skilled alternative; allow “can't tell”. No reused training replay.

**Pass:** demonstrate a repeatable improvement in style fidelity over the skill-matched baseline, without claiming human recognition or transfer from synthetic evidence. Report null and adverse results.

**Data:** synthetic fixtures only in the public repository. Any real game study requires consent, separate local data and approved integration. No personal data, private game assets or raw recordings.

**Prior evidence:** [Mirror Mode](https://arxiv.org/abs/2512.11902) reports uneven imitation across defensive and offensive choices; our evaluation separates these.
