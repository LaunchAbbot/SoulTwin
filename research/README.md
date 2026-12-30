# Research plan

**Question:** Can a compact player representation preserve recognisable gameplay style across new scenarios and environments?

1. Define state/action/reward adapter contract.
2. Record demonstrations in an approved test environment.
3. Compare skill-only baseline, behaviour cloning and style-conditioned policy.
4. Evaluate held-out episodes: style fidelity, skill, generalisation and compute cost. Measure learning curves across match counts; publish the minimum demonstrated sample size, not a promised number.
5. Test transfer to a second permitted environment.
6. Release reproducible code, synthetic fixtures and a paper when evidence supports it.

## Living paper
- [SoulTwin: Learning individual gameplay style](paper.md) — related work, proposed SDK, evaluation and current evidence.

## Benchmark matrix
- [Measurable advantages over alternatives](benchmark-matrix.md) — baselines, metrics, proposed success thresholds and reporting contract.

## Experiments
- [001 — Style, not strength](experiment-001.md): pre-registered synthetic benchmark.

## Comparative investigation
- [Six pairwise comparisons and validation experiments](comparative-study-001.md): source-checked design proposals, licence boundaries and implementation priorities.

## Prior work and lessons

| Reference | Evidence | Takeaway for SoulTwin |
|---|---|---|
| [Killer Instinct Shadows (2015)](https://news.xbox.com/en-us/2015/05/29/games-killer-instinct-season-2-shadows/) | Asynchronous replicas reproduce habits and mistakes; players save analysed recordings, inspect their shadow and spar with themselves. | Preserve characteristic errors instead of just maximising wins; expose training progress and targeted practice. |
| [Tekken 8 Super Ghost Battle](https://en.bandainamcoent.eu/tekken/news/tekken-8-discover-about-super-ghost-battles) and [v2.02](https://www.bandainamcoent.com/news/tekken-8-patch-notes-v2-02) | Specific opponents' ghosts improve with play. Later updates add targeted training, behavioural feedback and deletion controls. Replays and ghost data have different patch compatibility. | Separate genuine imitation from user steering, track rules/schema versions, allow reset and deletion, and recommend training to fill gaps. |
| [Forza Drivatar](https://news.xbox.com/en-us/2014/09/30/games-forza-horizon-2-drivatars/) | Player-derived asynchronous rivals reflect habits learned from individual and population data. | Condition common behaviour on player-specific preferences; distinguish context from the stable style. |
| [Generative Modeling of Individual Behavior at Scale (2025)](https://arxiv.org/html/2502.14998v1) | Shared multi-head adapter routing produces personal style vectors. Rocket League player identification reached 86.7% using 100 reference and 100 query games, among 2,000 players. This is identification, not closed-loop imitation accuracy. | Compare shared conditioning against separate cloning, with held-out full games and matched skill. Do not treat 100 games as a proven minimum for another game. |
| [Maia4All (2025)](https://arxiv.org/html/2507.21488v1) | Chess prototype enrichment and skill-informed initialisation enable efficient individual adaptation in the reported 20-game setting. | Evaluate cold-start priors and personal update learning curves (5/10/30/100/300/700); abstain when confidence is low. |
| [Mirror Mode (2025)](https://arxiv.org/abs/2512.11902), [research code](https://github.com/YannaSmid/MirrorMode) | In the turn-based test environment, defensive tendencies were imitated more effectively than offensive strategies, with favourable player feedback. | Measure separate tactical components, use blind recognition and test targeted practice benefits rather than relying on a single accuracy or satisfaction score. |

### Implementation investigation priorities
1. Review the [Rocket League replay-pretraining reference](https://github.com/Rolv-Arild/replay-pretraining) for state/action alignment and replay validation, and Mirror Mode for experiment design. Read licences and dependencies before any code or data reuse; do not assume public code is licensed for redistribution.
2. Establish a deterministic replay-to-state/action adapter and compare an interpretable feature profile, basic behavioural cloning, and a shared model with a small learned style vector. Prompt-assisted feature exploration is optional offline; runtime must be measured independently.
3. Evaluate cold start, profile updates, patch changes, style drift, held-out opponents and closed-loop behaviour. Keep adaptive confidence and a skill-matched nonpersonal baseline.
4. Evaluate whether practising against a style-matched replica improves actual hold-out performance over ordinary training. Only after measured fidelity, test a second game via the same adapter interface.

Commercial examples validate the use case but do not disclose enough training data, architecture or independent efficacy measurements to reproduce their systems. SoulTwin's proposed distinction is a reusable SDK with public research and reproducible benchmarks and explicitly permitted game integration; this remains to be demonstrated. See the [proposed licensing boundary](../README.md#proposed-licensing-boundary).

No results yet. No human-identifiable data published.
