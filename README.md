# SoulTwin

**Your playstyle, learned.**

Open research on modelling individual gameplay behaviour. SoulTwin aims to learn a recognisable player style from demonstrations and make it reusable through game adapters.

## Pipeline
Record → Learn → Evaluate → Adapt

- Shared policy + personal style profile.
- Versioned state/action adapters and offline evaluation.
- Local-first training; no personal data in this repository.
- Run agents only in games that explicitly permit them.

## Use cases
- Recognisable asynchronous rivals and self-sparring.
- Player-authorised delegation of repetitive gameplay, where explicitly supported.
- Developer SDK for game-specific adapters; first, validate one real game.

## Research
Compare imitation methods, measure style fidelity on unseen scenarios, and test transfer across environments. Publish reproducible experiments, synthetic fixtures and limitations.

See [research plan](research/README.md), [project rules](AGENTS.md).

**Status:** research inception. SDK and adapters are not yet available.
