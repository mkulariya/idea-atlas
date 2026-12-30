---
id: AG-20261230-07
title: Functionally identical website implementations reorder web-agent rankings and break task termination
tldr: Re-implementing the same websites with divs instead of buttons, stripped ARIA labels or icons changes web-agent success and reorders rankings, and agents also fail to call done() after success.
section: agents
also_in: [rl-envs]
subtopic: agent-evaluation
type: finding
tags: [web-agents, agent-evaluation, benchmark-quality, gui-agents, harness-coupling, distribution-shift, verifier]
aliases: [implementation robustness, functionally equivalent website variants, implementation-level domain randomization, Div/Poor/Icon/Flat variants]
status: emerging
scores: {actionability: 5, evidence: 4, generality: 3, leverage: 4, novelty: 4, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.43324', title: 'Same Website, Different Implementations: Rethinking Robustness of Web Agents', role: origin}
related:
- {id: ENV-20261204-03, rel: alternative-to}
- {id: AG-20261224-04, rel: combines-with}
superseded_by: null
---

## Summary

Web-agent benchmarks evaluate each task on a single implementation of each website, although real sites implement the same function in many ways: a button may be a styled div, accessibility labels may be missing, text may be replaced by icons. The authors take nine websites with tasks and deterministic backend verifiers, build five functionally equivalent implementations each — Default, Div (25% of interactive semantic elements replaced by generic divs with behaviour kept by JavaScript handlers), Poor (roles, aria-* attributes and alt text removed), Icon (visible text labels replaced by icons, accessible names kept) and Flat (Icon plus flattened styling) — and keep only tasks where the same human trajectory replays to success on all five, giving 228 tasks and 1,140 task-environment instances. Go-Browse-WA-7B drops by 74.1% under Poor relative to Default, and across nine 4B-8B agents Kendall's tau between the Default ranking and a variant's ranking ranges from 0.229 to 0.761, with 36.1% of agent pairs reversing order under Poor. Among Gemma-4-26B-A4B-it (accessibility tree plus vision) rollouts that reach a successful state, 81% fail to terminate with done() under Poor versus 55% under Flat, and richer multimodal observations do not consistently improve robustness. Training on several implementations instead of one raises held-out Pass^3 for Qwen3.5-4B by +8.56 points on average (95% CI 4.52 to 12.12) but is inconclusive for Gemma-4-E2B-it (+1.73, CI −1.83 to 5.38), and at a fixed 176-trajectory budget covering more unique tasks generalizes better to held-out websites than showing fewer tasks across several implementations. Use the variants when evaluating or training browser agents, reporting Pass^k per variant and a separate "reached success but did not terminate" rate. Caveats: nine websites from one seed source, four programmatic variant types the authors call non-exhaustive, small open models for training, and the paper quotes different tau ranges in different places (0.229-0.761 in Table 2 over nine agents versus 0.029-0.800 across all implementation pairs).

## Detail

### Problem

Web-agent benchmarks evaluate each task on one implementation of each website. Real websites implement the same function in many ways: a button may be a styled div with a click handler, accessibility labels may be missing, text may be replaced by icons. If an agent's success depends on those choices, a benchmark score says little about deployment, and comparisons between agents may flip on the next site. Training data drawn from one implementation may teach agents to rely on cues that real sites do not provide.

### Mechanism

**Accessibility tree ($\mathcal{T}$).** The browser's structured view of interactive elements with roles and names, used by text-based web agents. Screenshot agents use pixels ($\mathcal{V}$); multimodal agents use both ($\mathcal{T+V}$).

**Pass^k.** The fraction of tasks that succeed in all $k$ independent trials, a reliability metric stricter than average success.

**Kendall's $\tau$.** Rank correlation between two orderings: 1 means identical rankings, 0 means unrelated.

1. **Seed environments.** Nine websites with tasks and deterministic backend verifiers from WebArena-Infinity.
2. **Five implementations per site.** Default (audited seed); Div (25% of interactive semantic elements such as buttons and links replaced by generic divs, with behavior preserved by JavaScript handlers); Poor (roles, aria-* attributes and alt text removed); Icon (visible text labels on selected controls replaced by icons, accessible names kept); Flat (Icon plus simplified borders, backgrounds and styling cues).
3. **Equivalence check.** Interactive elements across implementations share hidden canonical IDs, used only for verification. A human trajectory recorded on Default is replayed on all four variants; a task is kept only if the same backend verifier confirms success on all five. Result: 228 tasks, 1,140 task-environment instances.
4. **Evaluate** text, screenshot and multimodal agents and general VLMs with Pass^k, and separately measure whether agents that reach a success state call done().
5. **Train** Qwen3.5-4B and Gemma-4-E2B-it on one versus several implementations and test on held-out websites and held-out implementations; also split a fixed 176-trajectory budget as 176 tasks × 1 implementation, 88 × 2 or 44 × 4.

### Why it works

Agents learn shortcuts tied to the observation channel they use. Accessibility-tree agents rely on semantic roles and labels, so removing them (Div, Poor) hurts most; screenshot agents rely on visible text and affordances, so icons and flat styling hurt them. Because each agent relies on different cues, the same change helps one and hurts another, which is why rankings reorder. My read: the termination finding shows that agents also use page cues to *recognize* that a task is complete, not only to act, so implementation changes can leave them looping after success.

### Evidence

The authors report:
- Go-Browse-WA-7B drops by 74.1% under Poor relative to Default.
- Over nine 4B-8B agents, Kendall's $\tau$ between the Default ranking and each variant's ranking ranges from 0.229 to 0.761 (Table 2, bootstrap CIs). Under Poor, 36.1% of agent pairs reverse order. The abstract states up to 50% of pairwise orderings reverse and the introduction gives $\tau$ from 0.029 to 0.800 across all implementation pairs.
- Richer multimodal observations do not consistently improve robustness.
- Among Gemma-4-26B-A4B-it ($\mathcal{T+V}$) rollouts that reach a successful state, 81% fail to terminate with done() under Poor versus 55% under Flat.
- Multi-implementation training versus the average single-implementation baseline, on held-out websites and held-out implementations, Pass^3: Qwen3.5-4B gains 0.96 to 12.98 points across the five held-out implementations, average +8.56 (95% CI +4.52 to +12.12). Gemma-4-E2B-it gains +1.73 on average (95% CI −1.83 to +5.38), which is inconclusive.
- With 176 trajectories, covering more unique tasks generalizes better to held-out websites than showing fewer tasks across several implementations (consistent for both models on held-out sites).

### Limitations and open questions

Nine websites from one seed source, four hand-designed variant types (the authors say these are not exhaustive), and small open models for training. The variants are programmatic and may be more uniform than real-world diversity. The paper reports different $\tau$ ranges in different places (0.229-0.761 in Table 2 over nine agents versus 0.029-0.800 across all implementation pairs), so quote the specific comparison. Training gains are clear for one model and inconclusive for the other.

My read: the evaluation finding is strong and cheap to replicate; the training findings are suggestive and need more models.

### How to apply

Use this whenever you evaluate or train browser agents.

1. Add implementation variants to your eval sites: replace a share of buttons and links with divs, strip ARIA attributes, swap labels for icons. Keep backend verifiers unchanged.
2. Report Pass^k per variant and the spread, not one number.
3. Measure "reached success but did not terminate" separately; fix it with an explicit completion check.
4. For training data, prefer more unique tasks over the same tasks on several implementations at a fixed budget, but include several implementations across the dataset.

**Smallest experiment:** take 30 of your eval tasks, build a Div and a Poor variant with a DOM rewrite script, and rerun your agent 3 times each. If success or ranking changes noticeably, add the variants to your standard suite.

Assessment: Adopt now. Implementation variants are cheap to generate and expose evaluation fragility that single-implementation benchmarks hide.

### Connections

Prior robustness work on web agents perturbs pages adversarially or varies content and layout. This benchmark varies only implementation, keeping function, tasks and success criteria fixed, verified by replaying the same human trajectory. That makes "implementation robustness" a separate, measurable axis. The training-budget result (task diversity beats implementation diversity at a fixed budget) is a useful design rule for data collection.

**Connections:** It is the web-agent version of idea 5: aggregate scores hide which capability fails, here grounding to page cues. It connects to idea 10's theme of environment construction: if you build RL environments for web agents, randomize implementation as a form of domain randomization. It also qualifies leaderboard comparisons generally; Pass^k reporting fits with SWE-Xplorer-style test-time search (idea 9), which can mask fragility by retrying.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [Same Website, Different Implementations: Rethinking Robustness of Web Agents](https://arxiv.org/abs/2612.43324) — Across nine websites re-implemented five functionally equivalent ways (228 tasks, 1,140 instances, equivalence confirmed by human-trajectory replay), Go-Browse-WA-7B fell 74.1% under Poor, Default-vs-variant Kendall's tau ranged 0.229-0.761 over nine 4B-8B agents with 36.1% of pairs reversing under Poor, 81% of Gemma-4-26B-A4B-it rollouts reaching success failed to call done() under Poor versus 55% under Flat, and multi-implementation training raised Qwen3.5-4B held-out Pass^3 by +8.56 points on average (95% CI 4.52-12.12).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#7).
