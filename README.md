# Decentralized Farcaster Moderation Agent

Architecture proposal for the [Decentralize AI Hackathon](https://decentralizeai.tech) (Nosana track), submitted as a HackerNoon essay.

**Thesis:** community moderation agents on Farcaster typically route inference through a single centralized AI API, reintroducing the platform risk the protocol was built to avoid. This proposes decentralizing exactly that one piece — where inference runs — onto decentralized GPU compute (Nosana), using open-weights moderation models with a human-review floor, while treating trustless verification of subjective classifications as the essay's central open problem rather than a solved footnote.

## Contents

- [`draft.md`](draft.md) — the full essay
- [`SPEC.md`](SPEC.md) — planning spec (thesis, scope, architecture, decisions and why)
- [`diagram.png`](diagram.png) / [`diagram.svg`](diagram.svg) — architecture diagram

## Status

Concept-stage submission (no code required per hackathon rules). Planned next step: a small deployment on Nosana running an open-weights moderation model (Llama Guard / ShieldGemma-class) against sample classification data, using claimed hackathon compute credits, documented in a follow-up post.

## License

Ideas and text are the author's own; drafting was AI-assisted (disclosed per HackerNoon policy). No code license needed at this stage — nothing executable here yet.
