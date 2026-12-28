---
id: AG-20261228-09
title: Evolving modular agent harnesses and internalizing traces beats static-harness scaling
tldr: Freezing the agent runtime and evolving five selectively activated policy modules per task yields harnesses that transfer across models and traces that raise a single SFT model under plain harnesses.
section: agents
also_in: [post-training]
subtopic: architectures-scaffolds
type: method
tags: [scaffold-search, agent-fine-tuning, harness-coupling, self-improvement, agent-evaluation, task-synthesis]
aliases: [RSI-Galaxy, Fixed Main Loop, RSI-Harness Galaxy, harness internalization, 5-module policy interface]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 4, actionability: 4, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-28'
last_updated: '2026-12-28'
sources:
- {arxiv: '2612.41368', title: 'RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents', role: origin}
related:
- {id: AG-20261211-06, rel: variant-of}
- {id: AG-20261127-06, rel: alternative-to}
- {id: AG-20261123-06, rel: alternative-to}
- {id: PT-20261126-03, rel: alternative-to}
superseded_by: null
---

## Summary

Long-horizon agent reliability depends heavily on the harness around the model, but automated harness search often edits low-level runtime control flow and leaves the gains trapped in bespoke test-time scaffolds. RSI-Galaxy freezes the main loop's runtime mechanics (turn loops, tool dispatch, compaction triggers, trace serialization) behind adapters and restricts evolution to five orthogonal policy modules — prompt, plan, tool, memory, compact — with plan, tool and memory omitted on simpler tasks. A Generate-Analyze-Evolve loop patches affected modules for up to five revisions per task, run in parallel over 10,000+ sandboxed tasks built from 1,000+ MCP services across 12 domains. Test-time evolution lifts macro-average accuracy from 73.55% to 79.10% on ReAct and from 71.68% to 76.15% on Codex across AutomationBench, MCPMark Verified and SkillsBench. Frozen evolved harnesses transfer with zero edits to GLM-5.3-Flash and Qwen4-35B-A3B, gaining 5.89 and 7.42 points respectively. Passing traces from hard tasks — 65.4% of cases where static Pass@4 scored 0/4 — are 1.67x shorter in turns (40 to 24), and SFT on them gives one Qwen3.6-27B student 64.93% under native harnesses against 56.55% for static Pass@4. Start with the fixed-loop five-module interface and a bounded evolution loop on your hardest 50-100 failing tasks; the main caveat is that full-scale reproduction needs 1,000+ stateful resettable MCP sandboxes and neither code nor the task/harness data is released.

## Detail

### Problem

Long-horizon agent reliability depends heavily on the surrounding harness (prompts, planning, helper tools, memory, context compaction). Automated harness search often mutates low-level runtime control flow—breaking tool dispatch or trace serialization—and leaves gains trapped in bespoke test-time scaffolds that never improve the base model's weights.

### Mechanism

**Agent harness** refers to the outer scaffold wrapping an LLM executor—governing system prompts, subgoal planning, auxiliary tool composition, working-state memory, and context compaction.

**Harness internalization** distills successful execution trajectories discovered under task-specific evolved harnesses into the weights of a single general model via SFT, so that the student outperforms static-harness baselines even when evaluated under plain native harnesses with all custom scaffolds stripped away.

**RSI-Galaxy** couples three stages—Evolve, Scale, and Internalize:

1. **Plug-and-play Fixed Main Loop ($\mathcal{M}$)**: freeze all low-level runtime mechanics (turn loops, tool dispatch, permissions, compaction triggers, trace serialization) behind lightweight adapters for existing runtimes like ReAct or Codex. Restrict evolutionary edits strictly to five orthogonal policy modules:
$$h_{t,i} = \big(\mathcal{M};\; \pi_{t,i}^{\mathrm{prompt}},\; \pi_{t,i}^{\mathrm{plan}},\; \pi_{t,i}^{\mathrm{tool}},\; \pi_{t,i}^{\mathrm{memory}},\; \pi_{t,i}^{\mathrm{compact}}\big), \qquad i \in \{0, \dots, K\}.$$
Prompt and Compact are always active; Plan, Tool (executable helper tools with live test cases), and Memory can be omitted ($\varnothing$) on simpler tasks.
2. **Generate $\to$ Analyze $\to$ Evolve**: start each task from scratch via $h_{t,0} = G(q_t, \mathcal{T}_t)$, run sandbox rollouts that expose only a private-grader scalar reward $R_t \in [0, 1]$, and let an Analyzer–Evolver surgically patch affected modules for up to $K = 5$ revisions.
3. **Scale across 10,000+ MCP tasks**: aggregate 1,000+ open-source MCP services across 12 domains into resettable sandboxed tasks (RSI-Task Galaxy) and run per-task evolution in parallel to build the RSI-Harness Galaxy (7,185 distinct 5-module combinations across 7,245 classified harnesses).
4. **Internalize via SFT**: filter passing traces (dropping context windows >262k tokens) and SFT a single student model (Qwen3.6-27B, 64 unpacked windows per step) so it learns the evolved strategies—especially from hard tasks where static retries scored 0/4—without needing custom harnesses at inference.

### Why it works

Decoupling invariant runtime plumbing from five orthogonal policy modules lets evolutionary search spend its budget on surgical strategy fixes instead of debugging broken loops, and guarantees uniform trajectory export. Scaling per-task evolution solves 65.4% of hard tasks where static Pass@4 gets 0/4 while simultaneously making successful trajectories 1.67x shorter in turns (40 $\to$ 24), giving SFT cleaner, higher-coverage supervision than pure task scaling.

### Evidence

Test-time evolution is evaluated on DeepSeek-V4.1-Flash-1017 across ReAct and Codex on AutomationBench ($n=600$), MCPMark Verified, and SkillsBench; cross-model transfer tests frozen harnesses with zero edits on GLM-5.3-Flash and Qwen4-35B-A3B; internalization trains Qwen3.6-27B under native evaluation harnesses.

| Stage / Evaluation | Static / Base Harness | RSI-Galaxy | Location |
| --- | --- | --- | --- |
| Test-time ReAct macro avg (3 benches) | 73.55% | **79.10%** (+5.55 pp; Auto +6.33, MCP +5.51, Skills +4.79) | Sec. 4.1.2, Fig. 5a |
| Test-time Codex macro avg (3 benches) | 71.68% | **76.15%** (+4.48 pp) | Sec. 4.1.2, Fig. 5a |
| Zero-edit cross-model transfer (GLM-5.3 / Qwen4-35B) | 65.64% / 62.99% | **71.53%** (+5.89 pp) / **70.41%** (+7.42 pp) | Sec. 4.1.2, Fig. 6 |
| Training-pool full-score coverage ($h_0 \to h_5$) | 52.4% (Static Pass@4: 47.8%) | **79.5%** (+27.1 pp; 65.4% on 0/4 hard cases) | Abstract, Fig. 7 |
| Internalized Qwen3.6-27B avg (native harnesses) | Static Pass@4: 56.55% | **64.93%** (+8.38 pp; MCP 79.53, Auto 52.33, Skills 62.92) | Abstract, Table 2 |

On matched joint-pass tasks (Table 1), RSI-Galaxy traces cut median assistant turns 1.67x (40 $\to$ 24) and SFT trajectory length from 155.9k to 126.6k tokens. (Note: the arXiv HTML truncated right before the final rows of Table 2, so internalization numbers above are taken strictly from the paper's verified abstract text.)

### Limitations and open questions

Full-scale reproduction requires massive infrastructure (1,000+ stateful resettable MCP sandboxes and 10,000+ tasks), and neither code nor the Task/Harness Galaxy dataset is released. My read: even without 1,000 MCP servers, the 5-module Fixed Main Loop interface and the finding that evolved harnesses transfer zero-shot across model families are immediately reusable at much smaller scale.

### How to apply

Adopt the **Fixed Main Loop + 5-module policy interface** for your existing agent before attempting large-scale internalization.

1. Freeze your runtime execution loop (tool dispatch, retries, logging) and expose only five structured config slots: `prompt`, `plan` (optional), `tool` (optional helper scripts + tests), `memory` (optional), and `compact`.
2. Run a bounded Generate $\to$ Analyze $\to$ Evolve loop ($K \le 5$) on your hardest 50–100 failing tasks using only private pass/fail graders.
3. Freeze the winning module patches and test them zero-shot on a second backbone, or harvest the shorter passing traces into your next SFT round.

**Smallest experiment:** Take 50 tasks where your current agent scores 0/4 under static retries, run 3 rounds of 5-module evolution atop your fixed loop, and check both recovery rate and whether SFT on those recovered traces improves held-out native-harness pass rate.

Assessment: Try in an experiment. The full 10k-MCP pipeline is heavy-infra, but the 5-module Fixed Main Loop interface and cross-model harness transfer are immediately practical to try on hard failing tasks.

### Connections

Prior scaffold-evolution methods either train a meta-editor (Harness-R1, JIT-Agent) or alternate small-scale harness and policy updates (CoEvo-RSI, Harness-Zero). RSI-Galaxy contributes the clean 5-module selectively-activated interface over a Fixed Main Loop, demonstrates zero-re-evolution cross-model harness portability, and scales task-by-harness internalization across 1,000+ live MCP servers.

**Connections:** Pairs with **#7 (TraceCraft)** on executable data verification, **#2 (Titrate)** for cheaper harness evaluation, and **#6 (Memory in the Last Place)** for safer Memory-module activation.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-28 · origin · [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](https://arxiv.org/abs/2612.41368) — Freezing the main loop and evolving five policy modules per task lifted ReAct macro average 73.55% to 79.10% and Codex 71.68% to 76.15% across three agent benchmarks, transferred zero-edit to two other model families (+5.89 and +7.42 pp), and SFT on the recovered traces gave Qwen3.6-27B 64.93% versus 56.55% for static Pass@4 under native harnesses.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-28: created from bulletin 2026-12-28 (#9).
