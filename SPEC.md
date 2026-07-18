# SPEC.md — Decentralize AI Hackathon Submission

## 0. What this is

A blog-post essay for the **Decentralize AI Hackathon** (decentralizeai.tech, run by HackerNoon x Nosana x Arweave x MEXC). No code required, no repo, no build. The deliverable is a published HackerNoon post. This spec governs the essay, not a piece of software.

- **Deadline:** Oct 31, 2026 (Round 1)
- **Entry cost:** $0
- **Target track:** Nosana (GPU orchestration/compute) — largest prize slice
- **Prize context:** pooled $51,750 + $35,000 Nosana compute credits across Round 1 + Round 2; grand prize includes ownership of decentralizeai.tech domain/codebase

## 1. Thesis

**Working thesis:** A community moderation/curation agent for a permissionless social protocol (Farcaster) that depends on a single centralized AI API is a contradiction — the protocol is censorship-resistant, but the tooling built on top of it isn't. Decentralized compute (Nosana-style GPU networks) is the missing layer that makes community AI tooling match the guarantees of the protocol it serves.

**Core argument hook:** Censorship-resistance / provider-independence (chosen over cost-economics or pure philosophical framing — this gives concrete, judge-legible stakes: a provider ToS change or ban kills your community tooling overnight if it's centralized).

## 2. Success criteria

Primary: place in the Nosana track prize pool. Judged qualitatively against Nosana's own stated signals (see §7, "Done" checklist) — no numeric rubric exists, so alignment with those signals *is* the acceptance criteria.

Secondary (not sacrificed for primary, but not the optimization target): the essay should hold up as genuine BlogChain/Farcaster-engine content — durable, shareable, not written purely to please judges.

## 3. Audience

**Primary reader: hackathon judges** (technical, web3-savvy — HackerNoon founders, Nosana DevRel, VC/AI-lab people, Stanford AI & Web3 Lab). Written assuming familiarity with decentralized-compute jargon — no need to over-explain what a GPU marketplace is.

Secondary: existing BlogChain/Farcaster audience (1,400 subs) — the essay must still read as genuinely useful to them, not judge-pandering filler.

## 4. Scope

**In scope:**
- Full architecture description (system-level + failure-mode/edge-case handling) of a decentralized-compute-backed community moderation agent
- One concrete, walked-through scenario: spam/bot detection in a niche Farcaster channel (generic/illustrative, not naming a specific real channel)
- A dedicated section steelmanning and rebutting the obvious counterargument (centralized AI is simpler/cheaper/faster today)
- One original architecture diagram (SVG, purpose-built for this post)
- Light, one-line cross-promotional link to BlogChain at the end
- Plain AI-assistance disclosure per HackerNoon's editorial policy (confirmed: 100%-AI articles are rejected, AI-assisted is fine, disclosure of which parts were AI-assisted is expected)

**Out of scope (explicitly cut):**
- Any working prototype, code snippets, or repo link — pure concept essay
- Deep dive into Arweave/data provenance — one light secondary mention only, not a second thesis
- Tokenomics / incentive-design for the agent — acknowledged as a real open question in passing, not designed here
- Naming SNAP: STREAK or the specific `/privacy` `/football` channels — the scenario is illustrative and generic, not a pitch for a dead project
- MEXC/trading-agent track — irrelevant to this thesis

## 5. Architecture to describe

The essay describes (does not build) this system, illustrated in one diagram:

```
Farcaster client/frame
        │  (flagged cast / moderation request)
        ▼
Agent orchestrator (off-chain service)
        │  (routes inference job)
        ▼
Decentralized compute router
        │  (selects node by price/latency/availability)
        ▼
Nosana / io.net-style GPU node(s)
        │  (runs moderation model inference)
        ▼
Result + verification layer
        │  (sanity-check / consensus if stakes warrant it)
        ▼
Back to Farcaster client (action taken: flag/hide/allow)
```

**Failure modes to address explicitly** (this is the technical-depth signal):
- Node is slow → orchestrator has a timeout + fallback to a second node, not a hang
- Node is offline → router excludes it from the next selection, no manual intervention needed
- Node returns a malicious/bad-faith result → this is the essay's central open problem, not a footnote (see grill decision below)
- Degraded mode → system should fail toward "flag for human review" rather than silently taking irreversible action, preserving the community's actual authority

**Grill decision (verification layer):** naive "spot-check a second node" hand-waves the real question — if verification logic itself has a single point of failure, censorship-resistance just relocated, it didn't get solved. The essay must spend real word count on this: explain why naive spot-checking is insufficient, gesture concretely at what would actually help (staking/slashing, majority-of-N consensus, reputation accrual over time), and be explicit that each of those carries its own cost/centralization-risk tradeoff. Do not claim this is solved. Sitting with unresolved tension here is the technical-depth signal, not a weakness to smooth over.

## 5.5. Opening framing (grill decision)

The differentiation argument (§1, §11 — "you have distribution/audience advantage nobody else in this hackathon has") only works if it's legible to a cold judge, not just true as a private fact about the author. Open the essay with a brief, real framing (one or two sentences, no named projects) establishing this comes from actually being close to Farcaster communities, not from abstract speculation — e.g. "I write about and build for Farcaster communities, and here's a failure mode I keep seeing." This makes Nosana's "real problem / real demographic" signal explicit early rather than relying entirely on the walked-through scenario in §5 to imply it.

## 6. Counterargument section (required, not optional)

Steelman: centralized AI APIs (OpenAI, Anthropic, etc.) are faster, cheaper per-call today, more reliable, and require zero infrastructure knowledge to integrate. For 95% of use cases, decentralized compute is the wrong tool.

Rebuttal: this isn't 95% of use cases — it's specifically infra for tooling that serves a permissionless protocol. The value isn't raw performance, it's that no single company can unilaterally kill the moderation layer of a community that explicitly chose a censorship-resistant social graph. Pay the latency/complexity cost only where the guarantee actually matters — this is an architectural choice for a specific class of tool, not a universal recommendation to decentralize all AI.

## 7. "Done" checklist (self-review gate before publishing)

1. **Nosana's 7 stated signals**, checked explicitly against the draft:
   - Real problem ✓ (moderation tooling fragility under centralized dependency)
   - Real product shape ✓ (orchestrator + router architecture, even if unbuilt)
   - Target demographic ✓ (Farcaster community/channel admins)
   - Working AI workflow described ✓ (inference routing + verification)
   - Reason GPU compute matters ✓ (censorship-resistance argument)
   - Simple UX ✓ (agent should be invisible/automatic to end users — worth one line)
   - Clear before/after ✓ (centralized single-point-of-failure → decentralized, no single kill switch)
2. **Humanizer/read-aloud pass** — strip AI-writing tells (rule of three, inflated claims, filler, fabricated stats) before publishing. This directly guards against the top-flagged risk (genericness).
3. **Fact-check pass** — every specific claim about Nosana, io.net, Farcaster, or Arweave capabilities verified against real docs, not assumed. No invented statistics (the research found a live low-quality submission that failed exactly here).
4. **Outside sanity-check read** — you read it fresh (or have someone else glance) before publish.
5. **AI-assistance disclosure line included**, per HackerNoon policy.

## 8. Format

- **Length:** 1,200–1,800 words
- **Visuals:** one original SVG architecture diagram
- **Platform:** write directly on HackerNoon (not the blog-generator tool — direct control avoids the templated/generic feel that's the top risk)
- **Tag:** Nosana track tag only
- **Voice:** direct technical builder's voice, first-person where relevant ("here's the architecture I'd build and why") — not a neutral third-person explainer
- **Titles (candidates, pick/edit at draft time):**
  1. "Your Community's Moderation Bot Shouldn't Have a Single Point of Failure"
  2. "Permissionless Protocols Deserve Permissionless AI Infrastructure"
  3. "What Happens to Your Farcaster Mod Bot When the API Provider Says No"
  4. "Decentralizing the Part of Community AI That Actually Needs It"

## 9. Timeline

Draft this week (week of Jul 16, 2026), publish within ~2 weeks — well ahead of the Oct 31 deadline, leaving room for the sanity-check read and revision, plus more visible engagement time on the platform before judging.

## 10. Risks (named, not smoothed over)

1. **Genericness** (top-flagged risk) — 65 existing submissions in this tag, quality varies widely, at least one found in research had fabricated stats. Mitigation: concrete scenario, no invented statistics, humanizer pass, fact-check pass.
2. **Judge discretion** — no scored rubric exists, so "good" is subjective. Mitigation: explicit self-review against Nosana's stated signals is the closest thing to a rubric available.
3. **Verification-layer hand-wave risk** — the hardest real technical problem (how do you trust a decentralized node's output without re-centralizing verification) doesn't have a clean answer. Mitigation: acknowledge this explicitly as the open problem rather than oversell a fake solution — intellectual honesty is itself a judge-rewarded signal.

## 11. Explicitly rejected options (with why)

- **Arweave/data-provenance as primary thesis** — user has less prior context there; would need more new-domain research to sound credible; diverges from the distribution-advantage angle.
- **Pure dev-tooling-on-decentralized-compute (no community angle)** — technically valid but generic; no differentiation from any other technical writer entering this track; doesn't leverage the user's actual distribution/audience advantage.
- **Tokenomics/incentive design section** — scope creep into a second essay's worth of material; dilutes technical-depth focus on the core infra argument.
- **Naming SNAP: STREAK explicitly** — surfaces a dropped project publicly for no thesis benefit; illustrative generic scenario carries the argument just as well.
- **HackerNoon blog-generator tool** — faster but risks the exact templated/generic feel flagged as the top risk.
- **No AI-disclosure** — verified HackerNoon requires it for AI-assisted content; against it would risk rejection and contradicts the user's own stated philosophy of owning understanding, not hiding assistance.

## 12. Open questions (none blocking)

None — spec is at ~95% confidence. Any remaining judgment calls (exact title, exact diagram styling, final word count within the 1,200–1,800 range) are draft-time decisions within already-set boundaries, not open spec questions.
