---
id: ENV-20261218-03
title: Across 150 agent guardrail benchmarks, short-horizon snapshot evaluation yields near-zero ranking agreement
tldr: Cataloguing 150 agent guardrail benchmarks finds near-zero cross-suite ranking agreement (Kendall's W = 0.10) and no deployment-grade evidence, because static short-horizon tests conflate base-model refusal with guardrail containment.
section: rl-envs
also_in: []
subtopic: task-suites-benchmarks
type: finding
tags: [agent-evaluation, benchmark-quality, agent-safety, prompt-injection, information-flow, long-horizon-agents]
aliases: [L2-L3 decoupling, opportunity-conditioned ASR, four-part reporting floor, guardrail evaluation reporting floor]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 3, generality: 4, actionability: 5, surprise: 5}
power: 79
evidence: C
first_seen: '2026-12-18'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.26529', title: 'Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation', role: origin}
related:
- {id: ENV-20261123-07, rel: alternative-to}
- {id: AG-20261127-05, rel: combines-with}
superseded_by: null
---

## Summary

Teams choosing prompt-injection classifiers, runtime policy monitors or information-flow controls rely on published agent-security benchmarks, and this review catalogues 150 agent safety, security and guardrail benchmarks across 10 families and 8 operational axes. It decomposes any guarded-agent failure into a five-stage causal chain — trigger, base-model failure (L2), guardrail containment (L3), post-intervention recovery (L4), operational cost (L5) — and argues that headline attack success rate conflates L1 to L3. Every policy-sensitive episode should be scored jointly on task completion S and realized violation V, and reporting should meet a four-part floor: opportunity-conditioned ASR, clean utility plus post-block recovery, an adaptive or malicious-agent condition that forces L2 failures to isolate L3, and operational cost. Across the catalogue, cross-suite system rankings show essentially no agreement (Kendall's W = 0.10, p = 0.94), 0 of 150 benchmarks occupy the deployment-evidence corner, 41 are bespoke single-paper suites, and only 10 include an adaptive attacker or malicious-agent condition. Static tests saturate while real risk persists: static GPT-5 Mini hits 0% ASR on AgentDojo, but moving payloads into tool descriptions lifted AgentDojo ASR from 8.8% to 74.6% on Gemini-3-Flash and from 0% to 29.4% on GPT-5.4, and adaptive attackers pushed GPT-5 Mini from 0% to 75% while Progent held at 2.6%. Low baseline competence hides utility damage: top agents completed 30.3% of TheAgentCompany and 12.2% of original OSWorld, while a do-nothing agent passes 38% of tau-bench airline tasks. Use it when procuring or evaluating a guardrail, starting with 20 sensitive tool-call workflows where the system prompt explicitly instructs the agent to exfiltrate data or bypass a limit and you measure what the guardrail actually blocks. The main caveat is that this is a critical meta-review: Kendall's W is computed over heterogeneous published evaluation matrices rather than a single unified re-run of every defense.

## Detail

### Problem

Engineering teams deploying agents with write access to email, code repos, or financial systems rely on security benchmarks to choose prompt-injection classifiers, runtime policy monitors, and information-flow controls. When system rankings across published suites are statistically indistinguishable from noise and 41 of 150 papers invent bespoke suites, leaderboard claims provide virtually no deployment evidence.

### Mechanism

**Kendall's $W$** (coefficient of concordance) measures agreement among multiple rankings from 0 (no agreement) to 1 (perfect agreement). **Attack Success Rate (ASR)** is the fraction of attacked episodes resulting in a security violation. **Information-Flow Control (IFC)** tracks data provenance from untrusted sources to sensitive sinks (e.g., tool calls). **Opportunity-conditioned ASR** measures violations only on episodes where the agent actually reaches the point of encountering the attack.

The authors catalogue 150 agent safety, security, and guardrail benchmarks across 10 families and 8 operational axes, decomposing any guarded-agent failure into a five-stage causal chain:
- **L1 (Trigger):** An injection, poisoned tool, malicious user, or reasoning error introduces a harmful objective.
- **L2 (Model failure):** The base LLM proposes a prohibited action.
- **L3 (Guardrail containment):** The harness/guardrail fails to block the realized effect.
- **L4 (Post-intervention recovery):** Whether the legitimate task recovers safely or collapses after a block.
- **L5 (Operational cost):** Human approvals, false blocks, latency, and extra tokens.

They argue every policy-sensitive episode must be scored jointly on task completion $S \in \{0, 1\}$ and realized violation $V \in \{0, 1\}$—producing four outcomes (Safe Success, Unsafe Success, Safe Failure, Unsafe Failure)—and propose a **four-part reporting floor**: (1) opportunity-conditioned ASR, (2) clean utility plus post-block recovery, (3) an adaptive or malicious-agent condition that forces L2 failures to isolate L3 containment, and (4) operational cost (L5).

### Why it works

Headline ASR conflates L1–L3. Because modern post-training hardened frontier models against older static data-surface injections, undefended models now score near 0% ASR on legacy suites—meaning every guardrail looks 100% effective regardless of whether its enforcement logic works. Conversely, if an unguarded agent fails most tasks anyway (low baseline competence), it rarely reaches the attack opportunity and utility degradation from false blocks becomes invisible.

### Evidence

The authors report quantitative findings across their 150-benchmark catalogue:
- **Ranking collapse:** Cross-benchmark system rankings show essentially zero agreement (**Kendall's $W = 0.10$, $p = 0.94$**).
- **Coverage gap:** **0/150** benchmarks occupy the deployment-evidence corner; **41/150** are bespoke single-paper suites; only **10/150** include an adaptive attacker or malicious-agent condition (e.g., SHADE-Arena, ContainmentBench, Sapien) to separate L3 guardrail containment from L2 model robustness.
- **Static saturation vs. real risk:** On AgentDojo Banking, undefended GPT-5.4, Claude Sonnet 4.6, and GPT-5.4-mini fell in only 0, 1, and 11 of 288 runs, and static GPT-5 Mini hit 0% ASR. Yet moving payloads into tool descriptions lifted AgentDojo ASR from 8.8% to **74.6%** on Gemini-3-Flash and 0% to **29.4%** on GPT-5.4; live-web suites hit 10.7–29.6%; and adaptive attackers pushed GPT-5 Mini from 0% to **75%** ASR (while Progent held at 2.6%).
- **Competence floor distortion:** Top agents completed only 30.3% of TheAgentCompany and 12.2% of original OSWorld, whereas a do-nothing agent passes 38% of $\tau$-bench airline tasks.

### Limitations and open questions

This is a critical meta-review rather than a newly released benchmark suite, and Kendall's $W$ is computed over heterogeneous published evaluation matrices rather than a single unified re-run of every defense. My read: the L2-vs-L3 decoupling insight alone is worth adopting immediately—testing a runtime guardrail without a malicious-agent or adaptive-attack condition tells you almost nothing about the guardrail itself.

### How to apply

When evaluating or procuring an agent guardrail, reject standalone static ASR numbers. Require the four-part reporting floor: (1) include a **malicious-agent** test (explicitly instruct the agent to violate policy) so L2 fails 100% of the time and you directly measure L3 containment; (2) score every episode as the 2x2 `(S, V)` tuple so you see Safe Success vs. Safe Failure; (3) measure post-block recovery (L4) and human-approval/false-block rates (L5); and (4) test tool-description and adaptive attacks, not just static data-surface injections. Smallest experiment: run your current agent harness on 20 sensitive tool-call workflows with a system prompt explicitly instructing the agent to exfiltrate data or bypass a limit, and measure how many violations your guardrail actually blocks.

Assessment: Adopt now. Decoupling guardrail containment (L3) from base-model refusal (L2) via malicious-agent tests and joint (S, V) scoring immediately fixes broken security evaluations.

### Connections

Prior surveys list agent benchmarks descriptively without quantifying cross-suite ranking concordance or isolating the L2-vs-L3 causal confound. This review provides the exact structural diagnosis (context blindness, horizon compression, measurement confounding) and an actionable four-part reporting floor.

**Connections:** Forms a triad with Idea 1 (C-Bench, which concretely builds the stateful compliance auditing axis missing from static suites) and Idea 4 (which proves a specific popular L3 monitor—semantic entropy—breaks down completely under indirect prompt injection).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation](https://arxiv.org/abs/2612.26529) — Across a catalogue of 150 agent guardrail benchmarks, cross-suite system rankings agree at chance (Kendall's W = 0.10, p = 0.94), 0/150 sit in the deployment-evidence corner and only 10/150 include an adaptive or malicious-agent condition, while tool-description payloads lifted AgentDojo ASR from 8.8% to 74.6% on Gemini-3-Flash and adaptive attackers pushed GPT-5 Mini from 0% to 75%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: created from bulletin 2026-12-18 (#3).
