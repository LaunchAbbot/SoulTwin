# SoulTwin

**Your playstyle, learned.**

Open research on modelling individual gameplay behaviour. SoulTwin aims to learn a recognisable player style from demonstrations and make it reusable through game adapters.

## Mission
Advance the art of making games by teaching machines to learn how individuals play. Give players time back and developers a reusable way to build recognisable digital twins.

## Vision
We want to explore a deeper question: how far can AI learn, preserve and transfer individual behaviour? Games are our first laboratory. Open science, shared tools and reproducible discoveries are our contribution to human progress, towards a possible technological singularity.

## Pipeline
Record → Learn → Evaluate → Adapt

- Shared policy + personal style profile.
- Versioned state/action adapters and offline evaluation.
- Adaptive demonstration acquisition: identify the player-specific uncertainty that remains, recommend the most informative playable training situations, and test whether this yields the same style fidelity with fewer bouts than equally accessible random or coverage-based practice.
- Local-first training; no personal data in this repository.
- Run agents only in games that explicitly permit them.

## Initial research hardware

The planned local development and training baseline is a single AMD Ryzen 9 7950X (16 cores), 128 GB RAM (124 GiB available to Linux), and NVIDIA GeForce RTX 3090 (24 GB VRAM). This hardware configuration has been verified; SoulTwin training and performance measurements on it are not yet complete. Start with offline replay processing, small models and reproducible synthetic benchmarks. Consider rented accelerators only if measured compute or memory requirements justify them.

## Use cases
- Recognisable asynchronous rivals and self-sparring.
- Counterfactual self-sparring (primary research hypothesis): identify a recurring habit, test a minimally edited twin that preserves the rest of the player's style, and compare training against it with ordinary self-sparring and advice alone. See the [research method](research/paper.md#primary-candidate-research-contribution-counterfactual-self-sparring).
- Opponent-specific sparring to test whether an individual style replica can help players prepare for specific opponents (research hypothesis).
- Personalised network resilience: predict motion during short delays; with explicit player opt-in and game-mode rules, allow a validated digital twin to temporarily take over when disconnected. Research hypotheses; measure fairness and accuracy.
- Player-authorised delegation of repetitive gameplay, where explicitly supported.
- Developer SDK for game-specific adapters; first, validate one real game.

## Research and production boundaries

The research papers, benchmark protocols and reproducible synthetic research artefacts remain public. Production SDK/model-serving implementation is planned separately, private by default. No production-source licence or commercial service is currently available. A business hypothesis is free product access for eligible, explicitly authorised contributors to collective learning, with paid access for private deployments that do not contribute data. Raw source code and player data are never a prerequisite; contribution scope, privacy and incentives require validation.

### Proposed licensing boundary

| Material | Proposed licence |
|---|---|
| Original paper, documentation, published benchmark protocols and rights-cleared synthetic research data | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Standalone, intentionally released benchmark and reference code | [MIT](https://opensource.org/license/mit) |
| Production SDK, integration tooling, training/serving implementation and production weights | Proprietary; separate commercial or qualifying contribution-based access terms, with no automatic source redistribution rights |
| Contributor data, private replays, third-party code/weights and trademarks | Excluded; separate permissions and original applicable licences |

The research licences permit reuse, including commercial reuse, of the covered materials; they do not grant rights to production assets, contributor records or the SoulTwin brand. Only rights-cleared original materials may be licensed. Third-party dependencies and notices must be inventoried and reviewed before distribution. Contributions require explicit purpose-specific authorisation; no rights to unrelated studio code or player data are transferred. This policy records the intended licence selection, not an operative grant: release-specific licence notices, copyright attribution and approval by the rights holder are required before activation. No existing rights are withdrawn.

## Research
Compare imitation methods, measure style fidelity on unseen scenarios, and test transfer across environments. Publish reproducible experiments, synthetic fixtures and limitations.

Read the [living research paper](research/paper.md).

See [research plan](research/README.md), [project rules](AGENTS.md).

**Status:** research inception. SDK and adapters are not yet available.
