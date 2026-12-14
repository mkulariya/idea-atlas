---
id: AG-20261210-09
title: Skill lift comes mostly from naming the fix; procedure only speeds the first edit
tldr: Skill lift comes mostly from naming the fix; procedure only speeds the first edit
section: agents
also_in: []
subtopic: coding-agents
type: finding
tags: [skills, coding-agents, agent-evaluation, scaffold-search, statistical-power]
aliases: [skill section ablation, leave-one-out skill ablation, first-target-edit step]
status: emerging
scores: {actionability: 4, evidence: 4, generality: 2, leverage: 3, novelty: 3, surprise: 3}
power: 63
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-14'
sources:
- {arxiv: '2612.12725', title: 'What Makes an Agent Skill Effective?', role: origin}
related:
- {id: AG-20261204-10, rel: alternative-to}
- {id: ENV-20261127-01, rel: combines-with}
- {id: AG-20261127-08, rel: combines-with}
- {id: AG-20261214-02, rel: alternative-to}
- {id: AG-20261214-10, rel: alternative-to}
superseded_by: null
---

## Summary

Agent skills are short documents a coding agent reads before it starts, and they are distributed in large numbers (the paper cites 40,285 public skills with a median length of 1,414 tokens), yet nobody knows which sections earn their context, because prior skill benchmarks group independently authored skills and so cannot separate content from authoring quality. The authors write one four-section skill per task (procedure, examples, validation checks, recovery advice), generate leave-one-out variants with a script, and run Claude Code under a step budget on 12 SWE-bench Lite issues and 12 small repositories with a seeded one-line bug, two models, six trials per condition. The full skill raises the resolved rate from 30.6% to 88.9% for Haiku 4.5 and from 80.6% to 100% for Sonnet 5. But ten of the 12 SWE-bench Lite skills state the required change and all 12 repository skills name the faulty code, so the authors say whether skills help is established only for highly specific skills. Removing one section changed pass rate by at most 6.9 points (procedure), with no difference from the full skill distinguishable, and a power analysis puts detecting a 6.9-point drop at about 37 instances. The component finding therefore rests on a trajectory measure: removing the procedure delays the first edit to the target file by 6.7% of the step budget, later on 37 of 48 task-model cells, more than any other section, and the first-edit step alone recovers 59% (Haiku) and 72% (Sonnet) of the observed gain. On the seeded-bug repositories the skill had no measurable effect (+1.4 points for Haiku, 0 for Sonnet) because the issue text already names the package, and a validation instruction sent both models into consecutive dead-end calls on 10 of 12 tasks. Use it when you maintain skills or prompts for a coding agent and want to know which parts are earning their context; the caveat is that the ranking is a secondary metric over 12 tasks and the authors' own reading is that it should not be generalised to hint-only skills.

## Detail

### Problem

Agent skills, short documents a coding agent reads before it starts, are now distributed in large numbers (the paper cites 40,285 public skills with a median length of 1,414 tokens), yet they are written by intuition and nobody knows which parts help. Each section costs context on every run. Prior skill benchmarks group independently authored skills after the fact, so content cannot be separated from authoring quality.

### Mechanism

**Agent skill.** A natural-language document with four kinds of content: a step-by-step *procedure*, worked *examples*, *validation* checks, and *recovery advice* after a failed attempt.

**Leave-one-out ablation.** Generate variants that each drop exactly one component from one canonical document, so any two conditions differ by one section.

**SWE-bench Lite.** Real GitHub issues scored by the official harness. **QuixBugs repository tasks.** Small purpose-built repositories with a seeded one-line bug and a hidden test.

**First target edit.** The step at which the agent first edits the file that the reference fix modifies. It is a trajectory measure that can rank conditions when pass rates are at ceiling.

**Design.** For each task, one skill is written in Anthropic's Agent Skills format with four sections; a script, `generate_variants.py`, produces six conditions: full, minus-procedure, minus-examples, minus-validation, minus-recovery, and no skill. The agent is Claude Code with a step budget (30 steps on SWE-bench Lite, 15 on QuixBugs), failing checks returned to the agent within the budget.

**Tasks.** 12 real SWE-bench Lite issues (seaborn 4, requests 3, sympy 5; two added for difficulty) and 12 authored repositories (21 to 43 lines each) with one seeded bug. Skills are task-specific (426 to 822 words on SWE-bench Lite): pilot runs showed a single general skill per domain gave no measurable improvement.

**Models and trials.** Claude Haiku 4.5 and Claude Sonnet 5, six trials per condition, 1,728 fully logged runs in total.

**Metrics.** Pass rate; bootstrap confidence intervals and paired sign-flip tests; step of the first target edit; tool calls and cost; dead-end calls (commands that cannot succeed); failure type (never edited, edited a non-target file, edited without a working check, checked and still wrong). Because there are many metrics, an isolated $p<0.05$ is treated as indicative only and a result is called a finding only if it replicates on another dataset or model.

### Why it works

The skills here are not neutral: ten of the 12 SWE-bench Lite skills state the required change, and all 12 QuixBugs skills name the faulty code. The authors say the answer to whether skills help is therefore established only for highly specific skills. With a skill, 48% (Haiku) and 66% (Sonnet) of passing SWE-bench patches are identical to the reference fix, against 14% and 28% without one.

Edit timing explains most of the effect: predicting each condition's pass rate from the first-target-edit step alone recovers 59% (Haiku) and 72% (Sonnet) of the observed gain. Once the target file is edited, 92 to 100% of runs pass.

On the components, the authors report that removing the procedure delays the first target edit and that, because the other sections still name the file, the agent finds the file at about the same time but takes longer to act on it. Their reading: the procedure is the only section that specifies in order what to inspect, what is wrong and what to change, converting localisation into repair.

### Evidence

**SWE-bench Lite (12 issues).** Resolved rate rises from 30.6% to 88.9% for Haiku 4.5 and from 80.6% to 100% for Sonnet 5 with the full skill. Haiku 4.5 with a skill (88.9%) beats Sonnet 5 without one (80.6%). Of no-skill failures, 78% (Haiku) and 79% (Sonnet) never edit or edit the wrong file; with a skill, none of Sonnet's remaining failures are of that kind.

**QuixBugs repositories.** The skill had no measurable effect on success (+1.4 points for Haiku and 0 for Sonnet); the issue text already names the package.

**Component ablation.** For Haiku on SWE-bench Lite, removing a section changed pass rate by procedure -6.9, recovery advice -5.6, validation -5.6, examples -1.4 points; no difference from the full skill was distinguishable, and Sonnet was at ceiling. A power analysis says detecting -6.9 points at 80% power needs about 37 instances. Hence the first-edit measure: removing the procedure delays the first target edit by 6.7% of the step budget, later on 37 of 48 tasks, a larger delay than any other section ($p=0.001$ to $0.012$). Sonnet 5's median first edit moves from step 7 to step 3 or 4 with a skill.

**Efficiency.** With a skill, Sonnet's file-reading and search calls fall from 3.8 to 1.3 to 1.7 per attempt. On QuixBugs the checking instruction produced consecutive dead-end calls on 10 of 12 tasks for both models, which can lower pass rate under a tight budget.

### Limitations and open questions

**Authors' limits.** Twelve tasks per set, two models of one family in one harness, task-specific skills that mostly state the fix; guidance holds for those. Differences between components were too small to resolve by pass rate.

**My read.** This is evidence about *leaked localisation*, not about skill writing: if the skill says which file and change, a gain is expected. The component ranking rests on a secondary trajectory metric over 48 task-model cells. The paper notes that SWE-bench contains leaked or under-specified solutions; it scores with the unmodified harness but does not test for memorisation. I would not generalise the "procedure matters most" ranking to hint-only skills.

### How to apply

**When:** you maintain skills or prompts for a coding agent and want to know which parts are earning their context.

**Steps.**
1. Write each skill with explicit sections and generate leave-one-out variants by script.
2. Run at least 6 trials per variant; log tool calls.
3. Rank sections by the step of first edit to the target file, not only by pass rate, until you have about 40 tasks.
4. Decide whether your skills *state* the fix or only *hint*; do not report them together.
5. Set the step budget past the latest step at which runs still reach a first edit.

**Pitfall.** A validation instruction that sends the agent into commands that cannot succeed wastes steps.

**Smallest experiment.** Pick 12 recent issues from your repository, write one task-specific skill each, and compare full, minus-procedure and no-skill on first-edit step and pass rate over 3 trials.

Assessment: Watch. Useful method and a sobering result, but skills here mostly stated the fix, so the findings do not show that general skills help.

### Connections

Named prior work: SkillsBench (87 tasks, 18 configurations, curated skills lift pass rate from 33.9% to 50.5%, unevenly; ablations group independently authored skills), EffiSkill (component ablation of a code-efficiency skill framework), a large-scale study of public skills (Ling et al.), and scaffold work such as SWE-agent, AutoCodeRover and Agentless that treats localisation as an explicit step. The difference: a within-skill ablation derived mechanically from one document, with trajectory logs that rank components when pass rate cannot.

**Connections.** Idea 2 (Context Bookmarking) addresses the cost side: skill text and long histories both consume context. Idea 3 (LookAgain) similarly treats extra model calls as a cost to remove. The finding fits the broader result that localisation is a main bottleneck for repair agents, which Agentless and AutoCodeRover also treat as a first step.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [What Makes an Agent Skill Effective?](https://arxiv.org/abs/2612.12725) — A leave-one-out ablation of one four-section skill file over 12 SWE-bench Lite issues and 1,728 logged runs raised resolved rate from 30.6% to 88.9% (Haiku 4.5) and 80.6% to 100% (Sonnet 5), while per-section pass-rate differences stayed under 6.9 points and removing the procedure delayed the first target edit by 6.7% of the step budget.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-14: +relation alternative-to AG-20261214-10.
- 2026-12-14: +relation alternative-to AG-20261214-02.
- 2026-12-10: created from bulletin 2026-12-10 (#9).
