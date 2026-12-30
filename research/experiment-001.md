# Experiment 001 — style, not strength

**Status:** protocol; no results.

**Hypothesis.** A compact profile learned from demonstrations predicts a player's choices better than a skill-only policy on unseen episodes.

## Design

- Begin with synthetic players in a permitted, deterministic toy environment. Separate movement, defence and attack preferences from skill; include equally skilled, distinct styles.
- Adapter v0: reset(seed), observe(), legal_actions(), step(action) → observation, reward, done. Version environment, observation schema and actions.
- Compare a pooled/skill-matched policy, per-style behaviour cloning, and a shared style-conditioned policy. Same observations and action constraints.
- Train on 5, 10, 30, 100, 300 and 700 complete episodes per style. Hold out complete episodes, opponents and seeds; never split adjacent ticks across train and test. Freeze test data and parameters before evaluation.
- Run 10 fixed seeds; record sample count, training time, inference latency, memory and failures.

## Measures

- Action prediction: held-out log loss and accuracy.
- Style fidelity: distance between distributions of movement, defence and attack choices in matched situations. Report each component, not only a composite.
- Skill: outcome and reward separately; style similarity must not be inferred from win rate.
- Generalisation: unseen opponents and initial conditions. Report performance against the pooled baseline with uncertainty.
- Human recognition, later: randomised blind pairs of new matched bouts, own learned style vs equally skilled alternative; allow “can't tell”. No reused training replay.

**Pass:** demonstrate a repeatable improvement in style fidelity over the skill-matched baseline, without claiming human recognition or transfer from synthetic evidence. Report null and adverse results.

**Data:** synthetic fixtures only in the public repository. Any real game study requires consent, separate local data and approved integration. No personal data, private game assets or raw recordings.

**Prior evidence:** [Mirror Mode](https://arxiv.org/abs/2512.11902) reports uneven imitation across defensive and offensive choices; our evaluation separates these.
