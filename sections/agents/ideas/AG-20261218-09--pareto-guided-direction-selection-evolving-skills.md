---
id: AG-20261218-09
title: Pareto-guided direction selection with evolving skills improves multi-objective agent harness self-improvement
tldr: NavRSI steers harness self-improvement by targeting under-covered objectives on a live Pareto frontier and feeding the proposer a per-objective skill file, raising hypervolume a median 23% across 30 settings.
section: agents
also_in: []
subtopic: self-improvement
type: method
tags: [scaffold-search, harness-coupling, agent-evaluation, cost-reduction, agent-safety]
aliases: [NavRSI, NavSkill, Pareto-guided harness self-improvement]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 3}
power: 79
evidence: B
first_seen: '2026-12-18'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.25663', title: 'NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses', role: origin}
related:
- {id: AG-20261211-06, rel: alternative-to}
- {id: AG-20261126-09, rel: alternative-to}
- {id: AG-20261127-06, rel: alternative-to}
- {id: AG-20261211-07, rel: combines-with}
- {id: AG-20261218-10, rel: combines-with}
superseded_by: null
---

## Summary

Automated harness optimization edits an agent's prompts, hooks and tool wrappers without touching model weights, but must juggle task utility, safety, token cost and tool calls at once. Fixed-weight scalarization starves weak objectives (utility dropped by up to 50% in the authors' pilot), and even with an explicit target objective only 59% of proposed edits improved it (17% for safety). NavRSI runs a closed-loop evolutionary search over five fixed harness hooks and, each round, selects explicit optimization directions from the live Pareto frontier, either exploiting the weakest objective of a strong frontier harness or exploring sparse, under-covered trade-off gaps. An evolving per-objective skill base (NavSkill) distills concrete edit patterns from prior successes and failures, the proposer is conditioned on direction and skills, and candidates are screened on a small pilot subset before full evaluation, all under matched optimization token budgets. Across 30 model-benchmark settings (four benchmarks, five backbones), NavRSI achieves the highest test hypervolume in 23, with a +23% median relative hypervolume gain over the strongest baseline and 2x hypervolume on Terminal-Bench with Qwen3.8-27B. On SWE-bench with Gemini-4-Argon it matches Meta-Harness's resolve rate while cutting tokens 43% and tool calls 26%; removing either Pareto direction selection or NavSkill degrades multi-objective scores on all five backbones on AgentDyn. Use it when you optimize an agent harness for both quality and cost or safety. Caveats: the study relies on one frontier proposer editing a fixed five-hook interface and on clean, disjoint search and validation splits rather than noisy live feedback.

## Detail

### Problem

Automated harness optimization—recursively editing an agent's prompts, hooks, and tool wrappers without touching model weights—must simultaneously juggle task utility, safety, token cost, and tool calls. Existing optimizers either sum objectives with fixed weights (silently starving weak objectives and dropping utility by up to 50%) or apply Pareto filtering only after search, while raw LLM edit proposers fail to improve the intended objective 41% of the time (83% of the time for safety).

### Mechanism

An **agent harness** is the scaffolding around an LLM (context hooks, tool wrappers, safety checks, termination rules). A **Pareto frontier** is the set of non-dominated harnesses where no objective can be improved without worsening another. **Hypervolume (HV)** measures the volume of objective space dominated by a Pareto frontier—a higher HV means both stronger individual harnesses and a wider menu of cost/safety/utility trade-offs.

**NavRSI** runs a closed-loop evolutionary search over five fixed harness hooks under a matched optimization token budget:
1. **Initialize archive:** Evaluate initial harnesses $\mathcal{B}$ on $\mathcal{D}_{\text{search}}$, fix objective normalization $\mathbf{z}(\cdot)$, and initialize skill base $\Psi_0$.
2. **Active Pareto direction selection:** Each round $t$, compute the current Pareto frontier $\mathcal{F}_t = \operatorname{Pareto}(\mathcal{A}_t)$ and select $S$ explicit optimization directions $\mathcal{G}_t = \{g_{t,s}\}$ that either **exploit** (target the weakest objective of a high-performing frontier harness) or **explore** (target sparse, under-covered trade-off gaps on $\mathcal{F}_t$).
3. **Evolving skill base (`NavSkill`):** Update a lightweight per-objective skill library $\Psi_t$ by distilling concrete edit patterns from prior successes and failures along each objective.
4. **Pilot screening & full eval:** Condition the proposer (Claude Opus 5.5) on $(g_{t,s}, \Psi_t)$ to generate $N_v$ candidate harness variants per slot, screen all variants on a small pilot subset $\mathcal{P}_t \subseteq \mathcal{D}_{\text{search}}$, and run full search evaluation only on the pilot winners $\mathcal{H}^*_{t,s}$ before updating $\mathcal{A}_{t+1}$ and evidence log $\mathcal{E}_{<t+1}$.

### Why it works

Separating *which objective to push next* from *how to edit the harness* solves both bottlenecks diagnosed in the paper's pilot study. Active frontier navigation prevents the proposer from repeatedly chasing easy token-cost reductions while ignoring safety or utility, and `NavSkill` preserves institutional memory of which hook modifications actually moved each objective without regressing others.

### Evidence

Evaluated across four benchmarks—AgentDyn and DTAP (4 objectives: safety $1-\text{ASR}$, utility, token cost, tool calls) and Terminal-Bench 2.0 and SWE-bench Verified (3 objectives)—and five backbones (Qwen3.5-9B, Qwen3.8-27B, DeepSeek-V4.1-Flash, Gemini-3.8-Flash, Gemini-4-Argon) under matched optimization token budgets (Tables 1–5, Figure 4):
- **Diagnostic pilot (Figure 2):** Under fixed-weight multi-objective search, utility dropped by up to **50%** relative to the initial harness; even given an explicit target objective, only **59%** of proposed edits improved it (**17%** for safety).
- **Best-harness L2 overall score:** NavRSI ranks **#1** on all 5 models on AgentDyn and Terminal-Bench 2.0, **9/10** model-domain pairs on DTAP, and **3/5** on SWE-bench, beating Base Harness by up to **+63%** (Terminal-Bench) and **+138%** (SWE-bench). On SWE-bench (Gemini-4-Argon), it matches Meta-Harness's resolve rate while cutting tokens **-43%** and tool calls **-26%**. On AgentDyn (Qwen3.5-9B), it matches Meta-Harness's 100% safety while raising utility **+7 percentage points**.
- **Pareto frontier quality:** Highest test hypervolume in **23 of 30** settings, with a **+23% median relative HV improvement** over the strongest baseline (and **2x HV** on Terminal-Bench with Qwen3.8-27B), discovering 5 non-dominated harnesses on SWE-bench Qwen3.5-9B.
- **Ablations:** Removing either Pareto-guided direction selection or `NavSkill` degrades multi-objective scores across all 5 backbones on AgentDyn (Table 5).

### Limitations and open questions

Optimization relies on a frontier proposer (Claude Opus 5.5) editing a fixed five-hook harness interface, and assumes clean, disjoint search/validation splits rather than noisy live feedback. Exact per-cell numbers from HTML Tables 1–5 were stripped by the HTML converter (all cited figures come directly from the paper's prose). My read: the two-part recipe—frontier-gap direction picking plus a distilled per-objective edit log—is lightweight enough to drop into any existing prompt or harness optimizer.

### How to apply

If you optimize agent prompts or harnesses for both quality and cost/safety: stop tuning a single weighted sum. Maintain a small archive of evaluated harness versions with normalized `(utility, safety, tokens, tool_calls)` vectors. Each iteration, pick the weakest objective on a top frontier candidate or the widest empty gap on the frontier, feed the proposer a 1-page rolling skill file summarizing past edits that helped or hurt that specific objective, and screen 3–5 variants on a 15-task pilot split before running the full eval. Smallest experiment: run 5 rounds of Pareto-guided harness edits on 20 coding or tool-use tasks and plot the resulting utility-vs-token frontier against your current fixed-weight prompt tuning.

Assessment: Try in an experiment. Clean, model-agnostic multi-objective harness optimizer that delivers -43% token savings at matched resolve rates and +23% median Pareto hypervolume.

### Connections

Prior harness RSI methods (Meta-Harness, GEPA) optimize a single scalarized reward or only run Pareto filtering post-hoc. NavRSI closes the loop by using the live Pareto frontier to steer search directions and distilling per-objective harness-editing skills.

**Connections:** Directly complements Idea 10 (RoVeRSI): NavRSI solves multi-objective harness search on clean benchmark splits, while RoVeRSI solves temporal verification and rollback when feedback arrives in noisy production streams. Together with Meta's self-improving rubric generator (`2612.25198`), they mark a clear shift toward structured, gated harness RSI—though Idea 11 cautions that domain grounding can beat blind search intensity.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.25663) — NavRSI picked Pareto-frontier optimization directions and distilled per-objective harness-editing skills to achieve the highest test hypervolume in 23 of 30 model-benchmark settings, a +23% median relative gain over the strongest baseline, and matched Meta-Harness's SWE-bench resolve rate at 43% fewer tokens, with ablations of both components dropping multi-objective scores on all five backbones.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation combines-with AG-20261218-10.
- 2026-12-18: created from bulletin 2026-12-18 (#9).
