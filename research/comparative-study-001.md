# Comparative study — six reference systems

**Status:** source-checked design hypotheses and experiment proposals, not SoulTwin results. Reviewed 30 December 2026. The comparative research did not access this repository itself; the comparison was based on its supplied public description. This document reconciles those conclusions with the actual [research protocol](experiment-001.md).

## 1. Killer Instinct Shadows — retrieval baseline

[Official Xbox announcement (2015)](https://news.xbox.com/en-us/2015/05/29/games-killer-instinct-season-2-shadows/) describes asynchronous replicas, explicit saving of analysed matches, self-sparring and record counts. The creators' [GDC talk](https://www.gdcvault.com/play/1023291/Designing-AI-for-Competitive) is the relevant technical reference. A [secondary technical write-up](https://www.gamedeveloper.com/programming/the-killer-groove-the-shadow-ai-of-killer-instinct) attributes a nearest-neighbour case-based approach to the developers, with a reported cap of 40 matches per specific opponent; treat this as a reported implementation detail, not a proven training requirement.

**Experiment:** a deterministic retrieval/k-NN policy using prior state/action pairs versus simple behavioural cloning (BC). Match the action legality, observations, opponent and data budget; sweep 5/10/30/40/100/300 matches, report memory, p95 decision latency, style divergence and stall frequency. Test unsupported situations and preserve actual characteristic mistakes. Choose retrieval if it matches style and outperforms a neural policy on cost; otherwise retain it as a control. No need for proprietary code.

## 2. Tekken 8 — training and serving separation

[Super Ghost Battles](https://en.bandainamcoent.eu/tekken/news/tekken-8-discover-about-super-ghost-battles) supports opponent-specific practice and improves ghosts with additional gameplay. [v2.02](https://www.bandainamcoent.com/news/tekken-8-patch-notes-v2-02) describes separate training and online ghost modes, user ratings and data deletion, restrictions on commands for unlearned behaviours and preservation of ghost data across that balance update. It does not disclose training architecture or sample sufficiency.

**Experiment:** compare a stable read-only profile against a candidate updated from fresh authorised demonstrations; promote only after validation on held-out scenarios. Introduce patch-version changes and check rollback, reset and removal. Later test optional tactical steering separately from faithful imitation; do not silently rewrite the genuine profile. Test whether focused training improves hold-out performance against the reference opponent.

## 3. Forza Drivatar — population context and drift

[Official Xbox description (2014)](https://news.xbox.com/en-us/2014/09/30/games-forza-horizon-2-drivatars/) documents player-derived asynchronous driving habits and learning from population data. The detailed modern cloud model, storage and required sample counts are not disclosed.

**Experiment:** replay genuine synthetic style shifts, abrupt changes in opponent difficulty, and corrupted/aborted traces into naive equal-weight updating versus confidence-aware updating. Test how much the profile changes on clean held-out sessions. Preserve legitimate risky play; reject only malformed data or uncertain updates, not aggressive styles. Require stable serving and explicit versioning/rollback.

## 4. MHR — compact adaptive representation

[Generative Modeling of Individual Behavior at Scale, §§3 and 5](https://arxiv.org/html/2502.14998v1) uses a shared model and multi-head routing over adapters. Its chess setup used 256 routing parameters per player; Rocket League configuration used 16 adapters and 64 heads (1,024 routing parameters, approximately 4 KiB at FP32). This is profile size only, not total model or replay storage. The reported 86.7% Rocket League identification was among 2,000 candidates using 100 separate reference and 100 query matches after population pretraining. Average next-action prediction rose from 53.1% to 56.1%. Neither metric proves a realistic closed-loop replica after 100 bouts in a different game.

**Experiment:** pooled policy, simple per-style BC, a shared conditional embedding, and independently implemented routing adapters with equal data/compute budgets. Compare compact vectors of multiple sizes (e.g. 32, 128, 256 and 1,024 coefficients), including quantisation only after accuracy has been measured. Use full held-out bouts, new opponents and seeds, matched skill, shuffled-profile and zero-profile controls; report both style fidelity and decision latency. Adopt routing only if it beats simpler conditioning.

## 5. Maia4All — cold start

[Learning to Imitate with Less](https://arxiv.org/html/2507.21488v1) enriches a pretrained chess model and initialises individual embeddings using population prototypes. Its 20-game result concerns chess move prediction, not real-time physics or human recognition. The [released Maia4All project](https://github.com/CSSLab/maia4all) includes evaluation code and reports reproduction results, but its code is GPL-3.0. [Maia-2](https://github.com/CSSLab/maia2) explicitly licenses its code and named published model weights under MIT. Use chess as an independent control environment, not as the target fighting-game model.

**Experiment:** initialise new profiles from a population mean, skill-based prior, and matched synthetic style prototypes, with the same update data. Measure 5/10/20/30/100 and larger match counts on unseen players/styles; keep confidence calibrated and fall back to the common policy when the personal signal is weak. Delay prototype training until population diversity justifies it.

## 6. Mirror Mode — style versus victory

[Mirror Mode in Fire Emblem](https://arxiv.org/abs/2512.11902) evaluates a hybrid imitation and reinforcement-learning approach in a simplified turn-based game. Reported defence imitation was stronger than offence, despite positive participant impressions. [Research repository](https://github.com/YannaSmid/MirrorMode): redistribution permission was not established; inspect licenses for any component before reuse.

**Experiment:** start with BC. Measure distinct attack, movement, defence and recovery behaviours in new closed-loop episodes; do not optimise win rate as a proxy for style. Only if BC develops systematic closed-loop failures, test imitation-oriented interactive correction or constrained RL in a lawful isolated simulator while retaining style fidelity and tactical diversity. Do not substitute a stronger generic bot for a recognisable twin.

## Proposed implementation order

1. Choose project license through a separate decision. Confirm dependencies and data/weight rights before redistribution. [HumanCompatibleAI/imitation](https://github.com/HumanCompatibleAI/imitation) (MIT) supplies BC and GAIL/DAgger implementations; evaluate rather than reinventing algorithms. [Maia-2](https://github.com/CSSLab/maia2) (MIT) is useful for a permitted second-domain experiment. Use Maia4All as a reference; independently implement the ideas if the SDK is intended to remain permissively licensed. No external code or weights have been incorporated here.
2. Build a small deterministic adapter, synthetic fixtures and held-out evaluation with versioned schemas; record pre-action observations and actions with legal action masks, explicit outcome and context. Keep ordinary unprompted play separately evaluable from recommended training, prevent split leakage, handle incomplete data explicitly.
3. Implement retrieval and BC baselines first, then conditional embeddings and routing only if evidence supports them; measure on the [local research hardware](../README.md#initial-research-hardware). Log actual wall time, peak memory and inference p50/p95; no rented compute by default.
4. Add confidence-aware promotion, profile versions, reset/deletion and negative controls. Evaluate match-count curves, not a promised minimum; real-player evaluation requires consent and separate non-public data.
5. Run blind, skill-matched closed-loop sparring and a controlled training-benefit study. A second game must pass the same interface and evaluation contract before claiming a reusable SDK. Consider RL or human steering only when measured needs justify them.

**Acceptance principle:** distinguish identification, prediction, closed-loop fidelity, skill and real practice benefit. Pre-register thresholds and data splits after a baseline pilot; avoid circular metric selection. All sample counts above are proposed experimental points, not guaranteed minimums. No estimates of training cost are established until measured.
