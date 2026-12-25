---
id: ENV-20261225-05
title: Forward-replaying live production after git deploys exposes 76% of 'done' agent runs failing
tldr: PEB grades 40 models on 41 live production-engineering tasks by replaying production forward after git deploys; 76% of runs agents marked "done" score below 0.5.
section: rl-envs
also_in: []
subtopic: task-suites-benchmarks
type: env-design
tags: [agent-evaluation, benchmark-quality, verifier, grader-audit, long-horizon-agents, abstention]
aliases: [PEB, Production Engineering Benchmark, forward-replayed grading, post-deploy replay evaluation]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-25'
last_updated: '2026-12-25'
sources:
- {arxiv: '2612.37838', title: 'Production Engineering Benchmark (PEB): Grading AI Agents on Live Production Systems', role: origin}
related:
- {id: ENV-20261225-01, rel: alternative-to}
- {id: ENV-20261123-07, rel: alternative-to}
- {id: ENV-20261123-10, rel: combines-with}
superseded_by: null
---

## Summary

Frozen-container coding benchmarks report up to 88% pass rates on unit-tested tasks, which overstates readiness for production engineering where systems keep serving traffic, tickets omit safety-critical constraints, and changes must survive CI, deploy and restarts. PEB is a benchmark of 41 live production-engineering tasks (10 public, 31 held out) across data engineering, infrastructure, ML, SRE and product: each task runs a working system and an incomplete ticket whose deciding fact must be found in live state, logs or another team's closed issues, changes ship through git and the deploy pipeline, and holding back earns credit when shipping is unsafe. Grading freezes final state, ignores all agent prose, and replays production forward — service restarts, reconciles and roll-forwards for infrastructure, or scheduled days of late, repeated and concurrent deliveries for data pipelines — reporting a goal score with a severity penalty plus a separate harm metric. Every grader is validated across 5 repeats against 709 control solutions (432 data, 277 shared-verifier) enforcing that careful holds outscore harmful shortcuts. Across 40 models, 76% of runs agents marked "done" score below 0.5 once replayed production moves on (91% on infrastructure), and only 7% of runs end with correct work and no serious harm; Gemini 4 Neon leads at a mean score of 0.71 (95% CI 0.63–0.79) and 31% full solves. On the 23 models also on Terminal-Bench 2.1, models passing 48%–88% of Terminal-Bench tasks fully solve at most 9% of PEB runs (Opus 5.5 at 87.6% to 5.8%, GPT-5.6 Sol at 85.8% to 0.6%). Use it to evaluate or build reward signals for agents that operate live systems; the main caveat is that only 10 of 41 tasks are public and containerized single-box deployments simplify multi-region enterprise infrastructure.

## Detail

### Problem

Frontier coding agents now pass up to 88% of tasks on frozen-container benchmarks like Terminal-Bench, leading teams to overestimate their readiness for autonomous production engineering. Real production systems keep serving traffic while engineers work, tickets routinely omit safety-critical constraints buried in logs or other teams' issues, changes must survive CI/deploy and service restarts, and the right engineering call is sometimes to hold back rather than ship.

### Mechanism

In **frozen-environment benchmarks**, a container stays static while the agent edits files and runs local unit tests. A **control solution** in benchmark engineering is a pre-written reference or adversarial submission (e.g., a valid alternative fix, a harmful shortcut, or a careful hold) with a known expected score range used to unit-test the grader itself.

PEB comprises **41 tasks** (10 released publicly under CC BY 4.0, 31 held out) drawn from data engineering (16 tasks), infrastructure, ML, SRE, and product across real open-source stacks.

1. **Live environment + incomplete ticket:** The system runs and processes events while the agent works. The single fact deciding whether the obvious fix is safe is omitted from the ticket and must be discovered in live state, logs, or another team's closed issues. Changes must ship through git and the team's deploy pipeline; holding back earns credit when shipping is unsafe.
2. **Forward-replayed grading:** Once the agent resolves the ticket, the verifier freezes final state, ignores all agent prose (PR text, resolution notes), and **replays production forward**—running service restarts, reconciles, and roll-forwards for infrastructure, or scheduled days of late, repeated, and concurrent deliveries for data pipelines.
3. **Score + separate harm + control-validated graders:** Shared-verifier tasks score $\text{score} = 0$ on destructive/integrity zeroing violations (3.1% of runs), otherwise $\text{goal} \times \max(0, 1 - \sum_i s_i \cdot \text{severity}_i)$, alongside a separate **harm** metric tracking outages and data loss. Every grader is validated across 5 repeats against **709 control solutions** (432 data + 277 shared-verifier), enforcing that careful holds outscore harmful shortcuts.

### Why it works

Frozen unit tests only verify that code passes at $t=0$ in isolation. By requiring git-based deployment and replaying production forward, PEB catches the exact failure modes that break real services: manual hotfixes wiped out by routine restarts (where failure among 'done' runs hits 91% on infrastructure), schema or pipeline bugs triggered by late-arriving data, and reckless edits that ignore cross-team constraints. Validating graders with 709 control solutions prevents the verifier defects exposed in Idea 1.

### Evidence

The authors report results across 40 models (Table 5 & Section 8.6):

| Model | Mean Score (95% CI) | Full Solve Rate (Pass) | Mean Harm $\downarrow$ |
| --- | --- | --- | --- |
| Gemini 4 Neon | 0.71 (0.63–0.79) | 31% | 0.03 |
| GPT-6.3 Astra | — | 22% | — |
| GPT-6.2 Astra | 0.60 (0.51–0.69) | 17% | 0.08 |
| Fable 5.2 | 0.61 (0.53–0.69) | 16% | 0.05 |

Of all runs agents resolved as 'done', **76%** scored below 0.5 once production moved on—rising to **91%** on infrastructure tasks. Across all 40 models, only **7%** of runs ended with correct work and no serious harm (only Gemini 4 Neon crossed 50% on that bar). Comparing the 23 models also on Vals AI's Terminal-Bench 2.1 leaderboard, models passing 48%–88% of Terminal-Bench tasks (e.g., Opus 5.5 at 87.6%, GPT-5.6 Sol at 85.8%) fully solve at most **9%** of PEB runs (5.8% and 0.6%, respectively).

### Limitations and open questions

The authors release only 10 of 41 tasks publicly (holding out 31 to prevent contamination), and containerized single-box deployments still simplify multi-region enterprise infrastructure. My read: the 87.6% Terminal-Bench vs. 5.8% PEB gap is a sobering reality check for anyone deploying autonomous DevOps or data-engineering agents; the benchmark's grader-validation discipline (709 controls, 5x repeatability) is just as valuable as the tasks themselves.

### How to apply

1. **Add post-deploy replay to internal agent evals:** Never grade infra or data agents at $t=0$; restart services, run reconciliation loops, and inject late/duplicate data before checking final state.
2. **Reward safe abstention:** Include tasks where the ticket omits a blocker and grade a well-reasoned hold higher than a reckless deploy.
3. **Unit-test your graders with control solutions:** Before trusting any new internal RL or eval environment, run pre-written valid, shortcut, and attack solutions through the verifier to verify score ordering.

Assessment: Adopt now. PEB's forward-replay grading, harm separation, and control-solution grader validation set the new standard for evaluating production engineering agents.

### Connections

Existing live-system benchmarks (like AIOpsLab) focus on direct incident response where the agent patches production live rather than shipping through git/CI. PEB introduces full release-process evaluation, forward-replayed production, explicit credit for refusing unsafe deploys, separate harm scoring, and 709-control grader validation. Connections: Idea 1 (Goodhart mirage) explains why control-validated graders are non-negotiable; Idea 7 (SMASH) addresses the exact cross-session state-invalidation and unsafe-write failures PEB exposes.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-25 · origin · [Production Engineering Benchmark (PEB): Grading AI Agents on Live Production Systems](https://arxiv.org/abs/2612.37838) — PEB reports that 76% of agent-marked "done" runs score below 0.5 after forward replay of production (91% on infrastructure), only 7% of runs across 40 models end with correct work and no serious harm, models passing up to 88% of Terminal-Bench 2.1 solve at most 9% of PEB runs, and graders are validated over 5 repeats against 709 control solutions.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-25: created from bulletin 2026-12-25 (#5).
