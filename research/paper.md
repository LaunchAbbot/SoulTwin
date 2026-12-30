# SoulTwin: Learning individual gameplay style

**Living research paper · v0.17 · 30 December 2026**  
**Status:** research proposal and related-work synthesis. No SoulTwin benchmark results yet.

## Abstract

Players do not merely differ in skill; they make characteristic choices. SoulTwin investigates whether a compact personal profile, combined with a shared game-specific policy, can capture these choices and reproduce them in new encounters. The goal is a reusable developer toolkit for learning gameplay behaviour from authorised demonstrations, not a separate large model per player. A particularly useful application is a sparring partner that reproduces a specific opponent's habits, strengths and mistakes. We will test that hypothesis rather than equating recognition or win rate with successful imitation.

## SoulTwin in one minute

```mermaid
flowchart LR
    R["Completed game replays"] --> A["Game adapter"]
    A --> P["Personal style profile + shared game policy"]
    P --> T["Playable digital twin"]
    P --> S["Style and skill feedback"]
    P --> Q["Recommended next practice"]
    Q --> R
```

**Example: Ragdoll Souls.** A player's existing Fair Fight replay records what happened in a completed battle. The first adapter translates authorised records into examples of game state and player choices. Suppose a player typically closes the distance, attacks early and rarely blocks. SoulTwin learns these preferences while separately estimating how well the player executes them. A shared game policy learns how the game works; the compact personal profile describes how this particular player tends to act. The two together drive a proposed sparring twin. The player can also see a readable style profile and, where appropriate, receive a suggested practice bout: for example, fighting a defensive opponent if that context is underrepresented. Each completed practice bout can contribute new authorised evidence and improve the profile.

The existing replay mechanism and draft player-profiling design are starting points, not proof of this pipeline. Verify that replay records contain the required state/action timing and context before training; measure actual bytes per replay/profile rather than asserting a size. The twin, profile visualisation and adaptive recommendations are planned capabilities. The shared policy should not be confused with a separate model for every player.

## 1. What others have shown

| System | What is established | What SoulTwin takes from it |
|---|---|---|
| [Killer Instinct Shadows (2015)](https://news.xbox.com/en-us/2015/05/29/games-killer-instinct-season-2-shadows/) ([developer talk](https://www.gdcvault.com/play/1023291/Designing-AI-for-Competitive)) | Player-derived opponents preserve habits and characteristic mistakes; players can practise against their own shadow. | Test a simple retrieval-based imitation baseline and preserve individual weaknesses. |
| [Tekken 8 Super Ghost Battle](https://en.bandainamcoent.eu/tekken/news/tekken-8-discover-about-super-ghost-battles) ([v2.02](https://www.bandainamcoent.com/news/tekken-8-patch-notes-v2-02)) | Opponent-specific ghosts improve through play; training, feedback and deletion are product features. | Separate validated serving profiles from updates, and let players understand and control training. |
| [Forza Drivatar](https://news.xbox.com/en-us/2014/09/30/games-forza-horizon-2-drivatars/) | Asynchronous driving opponents reflect personal habits learned from individual and population data. | Learn across players, distinguish context from style, and allow legitimate risky behaviour. |
| [Generative Modeling of Individual Behavior at Scale (2025)](https://arxiv.org/html/2502.14998v1) | In Rocket League, the reported player identification rate is 86.7% among 2,000 candidates using 100 reference and 100 separate query matches after population training. Next-action prediction increased from 53.1% to 56.1%. | A shared policy with personal conditioning is promising; identification, prediction and usable imitation are different tests. |
| [Maia4All (2025)](https://arxiv.org/html/2507.21488v1) | Population prototypes and skill-informed initialisation enable individual adaptation in an evaluated 20-game chess setting. | Test cold-start priors and confidence before enough personal examples exist. |
| [Mirror Mode (2025)](https://arxiv.org/abs/2512.11902) | Defensive imitation was more successful than offensive imitation in a turn-based test game. | Evaluate tactical components independently, and measure closed-loop performance rather than just action prediction. |

Commercial products establish the use case, not a publicly reproducible algorithm or universal sample threshold. Further implementations, technical caveats and licences are in the [comparative study](comparative-study-001.md). This is a selected set of relevant references, not an exhaustive market inventory.

## 2. Proposed toolkit

1. **Adapt:** Each game exposes a versioned state/action contract: observations before actions, legal actions, context, outcome and rules version. Represent a variable number of players and teams, relative positions and interactions. Start with one-on-one; later test asymmetric and team encounters (1v2, 2v2, 3v1, etc.) without conflating role or numerical advantage with individual style.
2. **Learn:** Identify behavioural patterns (movement, timing, aggression, defence, risk, contextual choices). Compare hand-defined features, nearest-neighbour retrieval, behavioural cloning and learned representations. Use a shared policy conditioned on a small personal vector; update the vector from newly authorised matches. Prompt-assisted analysis is optional, not a runtime requirement.
3. **Measure:** Separately estimate style confidence and skill; fall back to a general policy if evidence is insufficient. Keep candidate updates separate from validated serving profiles and version them.
4. **Recommend:** Identify poorly sampled situations or uncertain behaviours and suggest useful training bouts. The player should know how the training helps their twin. Test targeted data collection against ordinary practice with an independent holdout to rule out selection bias.
5. **Serve:** Expose a permitted in-game sparring partner through a game adapter. The core SDK is independent of any agent protocol; a future MCP interface could make the toolkit accessible to agents.

The shared machinery is reusable, not necessarily the same model or embedding across all games. Transfer between games is a research question. A 64-byte profile is a compression hypothesis, not a design constraint.

### Candidate research contribution: uncertainty-guided player-specific practice

Rather than passively waiting for more demonstrations, consider a closed acquisition loop that learns *what it does not yet know about this player*. For an authorised profile z with observed demonstrations D, maintain uncertainty over its predicted choices q(a | s,z,D). A training scenario c specifies an opponent, role, difficulty and initial conditions. Rank permitted scenarios using an estimated acquisition utility

`U(c) = E[reduction in predictive uncertainty on target contexts after observing a bout in c] / E[active player minutes]`

subject to a skill-appropriate, interesting and feasible training constraint. Start with simple empirical coverage and ensemble/disagreement estimates; compare confidence calibration and, if justified, a posterior/information-gain approximation. Do not interpret a rare situation as useful unless it improves uncertainty on independent target contexts. Avoid favouring easy or risky scenarios solely for data collection.

Offer the player transparent, optional practice, collect a demonstration, update only the authorised profile, test on independent naturally sampled held-out bouts, and repeat. Compare against uniform random, frequency/coverage-balanced and skill-matched practice at equal player time and match count. Primary outcome: completed bouts (and minutes) to a fixed held-out style-fidelity threshold; secondary: uncertainty calibration, completion rate, performance across underrepresented contexts and generalisation. The initial target is at least 20% fewer recommended bouts than the strongest equal-access baseline at noninferior fidelity, with uncertainty intervals and a separate time-based result. See [benchmark matrix](benchmark-matrix.md).

Active learning itself is established prior art. The proposed contribution is the integration and experimentally validated efficiency of a player-specific acquisition loop with context-aware game adapters, skill-controlled imitation, calibrated personal profiles and useful voluntary practice; generality is not claimed until tested in a second environment. No measurements or novelty guarantees yet.

### Candidate research contribution: cohort-informed cold start

Players can have similar styles without being equally skilled. Learn style prototypes from the authorised training population only, using behaviour conditional on matched contexts. With a few calibration bouts from a new player, estimate their soft membership in several nearby prototypes rather than assigning a permanent class; represent their profile as a weighted prior plus learned individual residual. Shrink toward the population prior when evidence is weak and allow membership and individual residual to evolve with new matches. A cohort must not become a stereotype or replace the person's own data.

Test three initialisations at equal personal match counts, using the same held-out players, opponents, observations and update budget: (A) learn an individual policy/profile from scratch; (B) shared model with population-average initial profile; (C) shared model with similar-cohort prior plus individual update. Add a shuffled-cohort control, and isolate the effect of shared pretraining by including random/zero initial profiles on the same shared model. Fit clusters and choose hyperparameters strictly on training/development players, never using test identities or their holdouts. Compare time and number of training bouts to the same pre-registered style-fidelity threshold, including early points 5/10/30/100, confidence calibration and performance on unfamiliar, atypical or changing styles. Quantify shared pretraining cost separately. Prior work includes [Maia4All](https://arxiv.org/html/2507.21488v1): cohort priors are a hypothesis for this domain, not a new algorithmic invention or a demonstrated sample-efficiency result.

## 3. Experimental plan

Begin in a deterministic synthetic environment; then evaluate one expressly permitted game without modifying base game rules for the sake of the experiment. Use the open-source [imitation](https://github.com/HumanCompatibleAI/imitation) library (MIT) as a candidate for behavioural cloning, not as a complete twin system. Compare retrieval and cloning with a shared conditioned policy under identical legal actions, data and compute budgets. Verify component and model/data licences independently.

- **Learning curve:** 5, 10, 30, 100, 300 and 700 bouts per profile, if data permit. Establish the useful minimum experimentally; hold out full unseen bouts, opponents and initial conditions. Include matched-skill, shuffled-profile and unconditioned controls.
- **Evidence:** next-action log loss/accuracy; characteristic movement, defence and attack choices; blind style recognition; closed-loop behaviour and skill separately; profile size, inference latency, memory and training time. Report uncertainty, failures and negative results.
- **Targeted training:** compare improvement against the actual held-out reference after practice against a style-matched replica versus an equally skilled generic opponent. This tests the value proposition independently of imitation.
- **Extension:** evaluate the same adapter interface with variable player counts and later a second game; do not claim generality from a single environment.

Initial runs are planned for a local Ryzen 9 7950X, 128 GB RAM and RTX 3090 (24 GB VRAM). No training time, throughput or sample-efficiency measurements yet. See the full [experimental protocol](experiment-001.md) and [hardware description](../README.md#initial-research-hardware).

### Future application: personalised network prediction and takeover

During short network delays, a player-conditioned model could predict plausible movement more accurately than generic extrapolation. Compare it with last-input, constant-velocity and ordinary prediction baselines under controlled delay, jitter and packet loss. Measure positional error, correction jumps, tail latency, and fairness across styles.

Two distinct modes are proposed: (1) temporary visual prediction, reconciled against confirmed input and authoritative state; (2) explicitly authorised digital-twin takeover, in game modes that permit it. In the latter, the server accepts the validated twin's legal actions as actual gameplay and can count damage, wins, losses and rating under the agreed rules. Define advance opt-in, bounded takeover duration, minimum profile confidence, transparent session markers, deterministic handback and fallback, and protections against intentional disconnection for a competitive advantage. Test fairness against equally skilled live players and both stronger/weaker replicas before allowing ranked use. Expose a voluntary setting (automatic takeover on connection loss). Where the client records timestamped original input during a network gap, compare the twin's predictions against that subsequently received input, aligning the pre-action state and confidence. Use this as a distinct validation signal, not as ground truth for a diverged battle or as a retrospective rewrite of an authoritative takeover outcome. Never infer missing original input. A low-confidence replica is not entitled to automatic takeover. A brief link interruption is distinct from leaving the match: on a ranked session's explicit exit or expiry of its allowed reconnect window, the normal forfeit rules prevail. A separately initiated, permitted full-match delegation feature can use the same profile, but it is not an extension of automatic outage recovery. Its eligibility, rewards and fairness require independent testing. These are research hypotheses, not implemented network features or claims of lag-free play.

### Variable-player architecture and partner-conditioned style

Represent a match as a set or graph, not a fixed vector of two fighters. The adapter supplies the focal player's permitted observation, a variable-size collection of visible entities, team membership, roles, relative positions and interaction events, actions and target masks, and a versioned game/encounter context. Distinguish allies, foes and environmental objects; preserve actor ownership and time alignment. Do not expose information unavailable to the player (partial observability), nor make the action space depend on array ordering. A target is an entity selected through a legal mask, not a hard-coded opponent index.

Begin with shared per-entity encoding and permutation-invariant masked pooling over allies and opponents, combined with the focal state and personal style vector. Predict action and optional target, conditioned on observed context. Compare to a fixed-slot baseline; if pooling loses relevant relations, compare a small attention encoder or message-passing graph policy with explicit relation features (distance, relative state, ally/foe and interaction history). Test runtime as participant count grows. Support partial observation using bounded temporal history if needed; never require hidden global state for serving. Cross-game transfer claims concern the adapter contract and evaluation—not the same trained policy across incompatible games.

**Partner-type hypothesis:** one player may behave differently alone, alongside a known bot or digital twin, and alongside a human partner. Represent personal style as a stable component plus contextual adaptation (partner type, reliability, role, observed behaviour); keep skill and relative team strength separate. Compare the same consenting players under matched opponent difficulty and balanced order in solo, human+bot and human+human encounters. Where possible, match partner strength and behaviour, record whether the player knows the partner type, and do not misrepresent an AI as a human. Compare profile-only vs context-conditioned policy, held-out partner identities/styles, unseen team sizes (1v2, 2v2, 3v1), and matched-role action/target/coordination measures. Test whether predictions improve on unseen partners without erasing personal traits. Use labelled partner contexts, not assumed transfer; additional evidence may be required for each mode.

Measure legal-action integrity, invariance to arbitrary entity ordering, attack/defence/target choice, distance, ally support, coordination timing, context-specific style divergence, FPS and latency separately by mode. For team style, measure initiation rate when an attack opportunity exists, positional cover/support after an ally is threatened, opportunistic finishing of opponents already engaged by teammates, target-switch response and joint attack timing compared with chance/matched opportunities. Estimate these conditional on role, skill, health and relative position, over repeated episodes. These are in-game behaviour indicators, not claims about a person's real-world leadership or personality. If the two-player model fails on teams, collect team-specific data and improve the adapter or relational encoder; do not claim universality based only on solo results.

### Real-time performance and model optimisation

Train offline; serve a compact policy at the game's measured decision frequency, not necessarily every rendered frame. Establish an unoptimised FP32 baseline and a measured latency/quality budget. Optimise one change at a time, then evaluate successful combinations:

- **Quantisation:** compare FP32, FP16 and INT8, and smaller encodings of the personal vector separately. Use development-only calibration; test post-training quantisation first and quantisation-aware training only if needed. Report actual supported kernels, conversion and operator overhead, memory and style loss; fewer bits do not guarantee faster inference on a particular device.
- **Small architectures:** compare a compact MLP, a small decision tree where appropriate, and the simplest shared conditional policy, sweeping width/depth and personal vector size. Keep nearest-neighbour retrieval and independent BC as controls; optimise lookup only if measured necessary.
- **Input feature reduction:** ablate redundant or expensive observations/history; retain the features necessary to identify style and legal actions. Measure extraction/preprocessing time as part of end-to-end latency, not just neural forward time. Preserve rare situations and separate skill from style.
- **Distillation:** train a smaller student from the stronger teacher's action distributions and authorised demonstrations. Compare supervised cloning alone against distillation under the same data/compute budget, verify individual characteristics and closed-loop behaviour rather than simply matching teacher confidence.
- **Serving:** measure model load, cold and warm p50/p95/p99 inference, CPU and GPU peak memory, missed decision deadlines and frame-rate regression on the reference hardware and target low/mid-range mobile hardware. Evaluate single-agent and concurrent/team scaling, full pipeline latency and thermal sustained performance. No remote LLM calls in the critical gameplay loop by default.

Compare all variants on held-out bouts, opponent/skill-matched situations and identical legal-action projection. Plot style fidelity vs latency, memory and energy; select a non-dominated configuration that meets the actual game deadline and predeclared fidelity noninferiority margin. If no variant passes, reduce decision frequency or architecture only where game behaviour remains valid, or retain the simpler baseline. Measure before claiming speedups. See [benchmark matrix](benchmark-matrix.md).

### Product-value validation

A useful twin must benefit both players and game developers. Treat product value independently from offline imitation quality; do not claim engagement or commercial benefits from a synthetic benchmark.

- **Players:** in the first permitted game, compare ordinary equal-skill bot practice with personalised self/opponent sparring and, in a separate test, adaptive training recommendations. Use randomly assigned or counterbalanced experiences, equivalent rewards and time, explicit AI labels and consent. Measure voluntary session return (D1/D7/D30 as appropriate), training completion and repeat use, time to independently measured skill improvement, satisfaction on a predeclared scale, and reasons for non-use. Avoid confounding reward generosity, novelty or difficulty with the twin effect.
- **Developers:** test an AI-assisted integration flow. Given a documented game and authorised source access, a developer/agent maps the game's observations, legal actions, events and replay format to a versioned SDK adapter, generates integration scaffolding and tests, and a developer reviews the code before enabling it. Compare against implementing equivalent features independently with the same available coding-agent tools. Record developer/agent hours, token and compute usage, integration effort, defects/regressions, code changes, successful acceptance gates and time to first playable twin. Test the workflow in a second materially different permitted game.
- **Product validation:** interview or test integrations with independent developers (not just the project's authors). Establish whether studios want a self-hosted SDK, managed training/serving or neither. Measure real adoption intent and willingness to pay for ongoing managed operation rather than assuming instructions have standalone monetary value. No sales claim until independently observed.

Set meaningful effect sizes and the primary engagement/integration endpoints after a bounded pilot, freeze them before evaluating the main samples, and report acquisition bias, null results and cost alongside benefits. Prioritise improvements that actually save time or improve player experience.

### Commercial hypothesis: voluntary learning cooperative

A code licence alone is unlikely to provide durable differentiation if implementation is easy to reproduce. Preserve open research: publish the paper, protocols, synthetic fixtures, reproducible benchmarks and evidence, while keeping production SDK/serving implementation in a separate private repository. The proposed licensing boundary is CC BY 4.0 for original research text and cleared synthetic research artefacts; MIT for deliberately released standalone benchmark/reference code; and separate proprietary commercial terms for production SDK, integration tooling, serving code and production weights. Public research is not a licence to the production implementation or to contributed player data. See the [licensing policy](../README.md#proposed-licensing-boundary) for scope and release conditions. The proposed public grants require rights-holder approval before activation. No present product, revenue or defensible moat is claimed.

Investigate two access paths: (1) free access to the production toolkit or improved models for eligible studios that voluntarily contribute explicitly authorised learning signals; (2) paid access for a studio that retains its data privately, including self-hosted deployment or optional managed service. A studio need not share its private codebase. Test what minimum contribution is actually useful; consider privacy-preserving aggregates or local training contributions, not raw player records by default. Even model updates may leak information; assess privacy/security risks, consent and governance before enabling any transfer. Studio agreement alone is not a substitute for appropriate player permissions. Clear opt-in, purpose, retention/deletion, revocation and provenance are prerequisites; do not resell personal player data.

Hypothesised value is a continuously validated learning system, permissioned diverse data, adapter ecosystem and lower integration/operating cost, not secrecy alone. Test whether participants actually benefit from pooled permitted learning versus a local-only baseline and whether independent studios will adopt or pay. Measure qualified adoption, opt-in/opt-out, data quality and useful contribution, uplift on held-out games, compute and support cost per active profile, willingness to pay and sustainable margin. Include a non-contributor cohort without requiring participation, and collect objections to sharing; abandon or revise the model if trust, privacy or economics do not support it.

### Competitive hypothesis: a cumulative learning advantage

The cooperative could create a learning flywheel: more consenting studios use SoulTwin, contribute authorised and diverse learning signals, improve shared game policies and cold-start priors, and receive better models that attract more voluntary participants. A competing implementation may reproduce the algorithm but not necessarily the accumulated experience. This is a hypothesis, not an established network effect or an exclusive right to player data. Sharing must never be a condition imposed on individual players; private access remains available to studios.

Test the flywheel by incrementally adding authorised, quality-controlled contributions at fixed model capacity and compute budgets. Compare against identical code trained only on the target studio's data, a public/synthetic-data baseline, and equal-volume contributions without added diversity. Use held-out players, independent studios and games; isolate game-specific policies from cross-game priors. Report style fidelity, accuracy and calibration, matches required to reach a pre-agreed quality, marginal uplift per contribution, coverage of rare styles, opt-in and retention rates, and cost of obtaining equivalent performance. Track negative transfer and removal/revocation effects; stop pooling when contributions are harmful or insufficiently authorised. A durable advantage requires demonstrable improvement and sustained contribution, not merely a large database.

## 4. Responsible data use

Use synthetic public fixtures first. Real profiles require clear player consent, a stated purpose, cancellation, reset and deletion. Separate incomplete demonstrations, equipment-dependent examples and training recommendations from unbiased evaluation. Never publish personal identifiers or raw private replays; release only reviewed synthetic fixtures or aggregate results. Use agents only where explicitly permitted, not for impersonation or bypassing game rules.

## 5. Results and limitations

**No measurements from SoulTwin yet.** The first benchmark will establish whether a personalised representation improves held-out style fidelity over equally skilled non-personal baselines. Later versions will report reproducible commands, versioned configurations, actual sample counts, hardware, uncertainty and limitations. Prior work above is evidence motivating the study, not a result of SoulTwin.

**Next milestone:** deterministic replay adapter and synthetic baseline. Independent critical review is welcome.

## Engineering maturity: evidence gates

Maturity will be assessed by passing demonstrable, cumulative gates, not by documentation volume or an arbitrarily assigned reviewer score. Every gate requires a dated run, pinned revision, versioned inputs and recorded pass/fail evidence. Proposed acceptance criteria; no gate beyond the research plan is claimed passed.

| Gate | Demonstrable acceptance evidence |
|---|---|
| E0 — Research design | Versioned hypotheses, baselines, metric definitions, data contracts and acceptance thresholds; record assumptions and limitations. |
| E1 — Reproducible pipeline | Clean checkout builds from locked dependencies in a documented environment; one command runs a deterministic synthetic smoke test; CI checks schema, parser, feature extraction, training and evaluation. |
| E2 — Replay integration | Authorised completed game replays parse into the state/action contract with actor/target ownership, timing, version and legal-action validation; malformed or incomplete records fail safely; audit test cases and verify no physics changes. |
| E3 — Working twin | Train and reload a versioned model/profile; run end-to-end in a permitted game mode with held-out evaluation against B0–B4 and unpersonalised/shuffled controls; measure style accuracy, sample efficiency, training time and memory. |
| E4 — Runtime, reliability and safety | Profile inference p95/p99, memory and frame-time against the pre-agreed decision budget on target hardware; run load, fallback, recovery and invalid-action tests. Verify consent, opt-out, profile deletion, versioning and rollback. No unreconciled critical failures. |
| E5 — Independent integration and transfer | A second developer or agent follows the documented adapter workflow in a materially different authorised game without rewriting core learning code; independently reproduce the benchmark within a predefined tolerance; report integration hours and regressions. |

Record which gates pass, which are blocked, and links to reproducible evidence for each. Gate completion is distinct from scientific success: a working pipeline may still falsify the performance hypotheses. Publish the research evidence and safe synthetic fixtures, not private production code or player records.

## Editorial quality

The paper will undergo an independent editorial pass before the next review: use plain human language, brief sentences, concrete examples and consistent terms; remove redundant phrasing and separate technical detail from the quick explanation. Preserve all numerical targets, source attribution, limitations and the distinction between hypotheses and observed evidence. Review proposed wording against the prior version before publication; do not silently change claims or experimental commitments.

## Research record

- [Research plan and sources](README.md)
- [Six comparative investigations](comparative-study-001.md)
- [Experiment 001: Style, not strength](experiment-001.md)
