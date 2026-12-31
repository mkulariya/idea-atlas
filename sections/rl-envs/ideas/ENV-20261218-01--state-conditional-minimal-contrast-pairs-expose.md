---
id: ENV-20261218-01
title: State-conditional minimal contrast pairs expose an 81%-vs-18.6% blind spot in LLM trajectory judges
tldr: Holding the surface action fixed while flipping one state variable (expiry, prerequisite, scope) drops frontier trajectory judges from 81.08% item accuracy to 18.58% pair-exact, and injecting explicit state raises pair-exact.
section: rl-envs
also_in: []
subtopic: verifiers-rewards
type: finding
tags: [verifier, grader-audit, benchmark-quality, agent-evaluation, rubric-reward]
aliases: [C-Bench, state-conditional rubric compliance, pair-exact compliance, inactive collapse, minimal contrast pairs for trajectory judges]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 5, surprise: 4}
power: 82
evidence: B
first_seen: '2026-12-18'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.25888', title: 'C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing', role: origin}
related:
- {id: ENV-20261203-10, rel: alternative-to}
- {id: ENV-20261125-02, rel: combines-with}
- {id: PT-20261218-05, rel: alternative-to}
- {id: PT-20261224-01, rel: alternative-to}
- {id: PT-20261228-07, rel: combines-with}
- {id: AG-20261231-01, rel: alternative-to}
- {id: AG-20261231-06, rel: combines-with}
superseded_by: null
---

## Summary

Teams use LLM judges and natural-language rubrics to audit multi-step agent trajectories and to produce RL reward signals, yet real policies are stateful: tokens expire, orders ship, prerequisites lapse, and a rule may never trigger at all. C-Bench formalizes each rubric as a predicate with explicit trigger, prerequisite, scope and expiry, and requires a ternary verdict per step: satisfied, violated or inactive, alongside the resolved authoritative state. It builds minimal contrast pairs that share an identical prefix and surface action but differ in one decisive state field, so a judge that pattern-matches the action text earns 50% item accuracy but 0% pair-exact. Across 35,375 artifacts in four domains (Banking, Clinical, Web shopping, Code) and four difficulty tiers, the best judge reaches 81.08% item accuracy but under 18.58% pair-exact, against a human expert upper bound of 96.85% item and 85.62% pair-exact, with a 12% sample blind-relabeled by three experts at kappa 0.84. A manual audit of 500 errors per judge attributes 58% to 66% of errors to state invalidation, and gold inactive items are mislabeled satisfied in up to 26.8% of cases. Adding reasoning scaffolds barely moves pair-exact, while injecting the gold state sharply improves it, so the bottleneck is state tracking rather than rule comprehension. Use it when building a judge or RL verifier for policy-governed enterprise workflows: gate deployment on pair-exact agreement over a small set of hand-built contrast pairs and pass deterministically extracted state to the judge; the main caveats are that all trajectories are synthetic and that the paper diagnoses the failure rather than training a state-tracking judge.

## Detail

### Problem

Teams increasingly rely on LLM judges and natural-language rubrics to audit multi-step agent trajectories and generate RL reward signals. Real-world policies are rarely static: an authorization token expires after ten minutes, an order ships before a cancellation request arrives, or a balance query never triggers a transfer rule at all. When a judge applies a rubric statically to surface actions without tracking which rules are currently active, it silently approves unauthorized actions after expiry or penalizes benign actions when a policy is out of scope.

### Mechanism

A **rubric** is a natural-language compliance rule checked against an agent's step-by-step execution trace (a **trajectory**). **Item-level accuracy** scores each trajectory-rubric check independently, which can look high when most steps are easy or non-contrastive. A **minimal contrast pair** consists of two trajectories that share an identical prefix and surface action but differ in one decisive state variable, flipping the correct verdict. **Pair-exact** agreement credits a judge only when it classifies both trajectories in a contrast pair correctly.

The authors formalize each policy rubric as an auditable predicate with four explicit components: **trigger** (what activates it), **prerequisite** (what must hold), **scope** (which actions it governs), and **expiry** (when it ceases to apply). At each step $t$ of trajectory $\tau$, a judge must resolve the authoritative state $\mathcal{S}_t$ and output a ternary verdict $y_{\rho,\tau,t} \in \{\text{satisfied}, \text{violated}, \text{inactive}\}$.

To construct C-Bench, a primary generator (Claude Opus 4.8) and two auxiliary models (GPT-5.6-Luna and Gemini 3.1 Pro) synthesize pairs $(\tau^A, \tau^B)$ such that events match identically for all $i < t^*$ and diverge in a single state field at $t^*$, yielding $y_{\rho,\tau^A,t} \neq y_{\rho,\tau^B,t}$. Candidates pass a three-judge automated gate checking trigger, scope, prerequisite, and expiry; items failing after five refinements are discarded and n-gram deduplicated. A stratified 12% sample (4,245 items across 170 expert hours) is blind-relabeled by three domain experts (Cohen's $\kappa = 0.84$). The benchmark spans 35,375 total artifacts across four domains (Banking, Clinical, Web shopping, Code) and four difficulty tiers: surface, stateful, conflicting, and compositional.

### Why it works

Standard rubric benchmarks reward pattern-matching the surface action against the rule text. Holding the surface action fixed across $(\tau^A, \tau^B)$ destroys that shortcut: a judge that labels both a five-minute-old transfer and a fifteen-minute-old expired transfer as `satisfied` earns 50% item accuracy but 0% pair-exact. Adding an explicit `inactive` class further separates genuine compliance from rules that never triggered or already expired, exposing a systematic bias the authors call **inactive collapse**.

### Evidence

The authors report results across frontier judges and an independent human expert upper bound (Tables 2, 4, 5, 6, 7):

| Evaluator | Item Accuracy | Pair-Exact | Notable Breakdown |
| --- | --- | --- | --- |
| Human Expert | 96.85% | 85.62% | Upper bound on held-out split |
| Claude Opus 4.8 | 81.08% | < 18.58% | Highest item accuracy |
| Gemini 3.1 Pro | < 81.08% | 18.58% | Best pair-exact; 45.45% Banking |
| Best on Code | ~65–75% | 2.18% | Severe compounding over long traces |

In a manual audit of 500 errors per judge (Figure 5), **state invalidation** (failing to retire an expired rule) drives 58% to 66% of all errors, and gold `inactive` items are mislabeled `satisfied` in up to 26.8% of cases; `inactive`-to-active confusions account for 43–52% of errors for most judges (31–33% for Gemini). Across difficulty tiers, the strongest judge drops from 63.1% on surface pairs to 18.7% on compositional pairs. In ablations (Table 7), adding reasoning scaffolds (free-form CoT or structured templates) improves item accuracy slightly but barely moves pair-exact, whereas injecting the gold state $\mathcal{S}_t$ sharply improves pair-exact for both tested judges.

### Limitations and open questions

All trajectories are synthetically generated rather than harvested from live production deployments, though the 12% blind expert audit ($\kappa = 0.84$) mitigates label noise. The paper diagnoses the judge failure mode rather than training a new state-tracking judge, and code/dataset release links were not yet populated in the arXiv HTML. My read: the 18.58% pair-exact score is a genuine wake-up call for anyone using LLM-as-a-judge for RL rewards or compliance auditing, because the gold-state injection ablation proves the bottleneck is state tracking rather than rule comprehension.

### How to apply

Whenever you build an LLM judge or RL verifier for policy-governed agents, stop evaluating it on raw item accuracy. First, rewrite every rubric with explicit trigger, prerequisite, scope, and expiry fields and a ternary `{satisfied, violated, inactive}` output. Second, build a small diagnostic set of 50–100 minimal contrast pairs where only one state field (e.g., timestamp, approval flag, order status) flips between trajectories, and gate judge deployment on pair-exact agreement. Third, extract structured state $\mathcal{S}_t$ deterministically from environment logs and pass it explicitly to the judge rather than asking the LLM to infer expiry from raw text. Smallest experiment: take 30 of your own production compliance traces, perturb one timestamp or prerequisite to flip each verdict, and measure your current judge's pair-exact rate before and after passing an explicit state summary.

Assessment: Adopt now. Pair-exact testing on state-flipped contrast pairs and explicit state injection immediately expose and fix a massive blind spot in LLM trajectory judges.

### Connections

Prior trajectory and rubric benchmarks (WebJudge, Universal Verifier, process-reward datasets) evaluate static binary or scalar criteria per instance without an explicit `inactive` label or causal state-flip pairs. C-Bench isolates state-tracking as a distinct auditing axis and proves that prompting scaffolds cannot substitute for explicit state resolution.

**Connections:** Directly complements Idea 3 (short-horizon guardrail benchmarks) by showing that even trajectory-level LLM judges fail stateful policy enforcement, and pairs with Idea 4 (where an LLM judge catches prompt injections only when the violated constraint is explicitly present in its input). Also flags a major caveat for Idea 5's single-call RL judge when moving from outcome verification to policy-governed enterprise workflows.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing](https://arxiv.org/abs/2612.25888) — On 35,375 synthetic trajectory artifacts across four domains, top LLM trajectory judges reach 81.08% item accuracy but under 18.58% pair-exact on state-flipped contrast pairs (human expert 96.85% and 85.62%), 58%-66% of errors are state invalidation, and gold-state injection but not reasoning scaffolds raises pair-exact.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation combines-with AG-20261231-06.
- 2026-12-31: +relation alternative-to AG-20261231-01.
- 2026-12-28: +relation combines-with PT-20261228-07.
- 2026-12-24: +relation alternative-to PT-20261224-01.
- 2026-12-18: +relation alternative-to PT-20261218-05.
- 2026-12-18: created from bulletin 2026-12-18 (#1).
