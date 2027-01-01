---
id: AG-20261214-03
title: Models that follow a written rule often cannot infer the same rule from cases
tldr: Holding the situation and gold action fixed while changing only the memory's form, pair accuracy swings by tens of points; models that follow an explicit rule often cannot infer it from cases.
section: agents
also_in: []
subtopic: memory-context
type: finding
tags: [memory-systems, agent-evaluation, benchmark-quality, instruction-following, long-horizon-agents]
aliases: [ERB, ExperienceReaderBench, composition cost, Local Rules vs Local Principles]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-14'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.16090', title: 'ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience', role: origin}
related:
- {id: ENV-20261211-04, rel: combines-with}
- {id: AG-20261214-02, rel: combines-with}
- {id: AG-20261127-11, rel: alternative-to}
- {id: AG-20270101-08, rel: combines-with}
superseded_by: null
---

## Summary

Agents that learn from experience replay records of past work at decision time, and an end-to-end benchmark cannot separate missing experience from experience the model failed to use, so ExperienceReaderBench isolates the reader. It builds 384 pairs of situations from 128 fictional teams where the two members differ in one detail and need different actions, and a pair counts only if both actions are exact. The same pairs are run under five released conditions (none, local cases, local cases plus distractors, team principles, team summary) plus analysis-only conditions for local rules, local principles, team cases and team rules, across 14 models. No run solves more than 4.2% of pairs without memory; GPT-5.2 solves 78.9% given the rule but 34.6% given the cases, and every model loses 16 to 54 points moving from local rules to local principles. Seven models scoring 86.2-95.3% on rules span 35.4-73.4% on principles, with non-significant rank correlations across 9 models, and labelling one identical rule as verified policy versus a teammate's past experience changes accuracy by up to 20 points. With team-level memory, no run at any reasoning effort exceeds 82.6% under team principles or 65.6% under a team summary. Reach for it when choosing a memory format or when an agent ignores a lesson it has stored; the benchmark is synthetic, text-only and scores a single next step, so gains from cleaner memory in a real agent remain untested.

## Detail

### Problem

Agents that "learn from experience" store records of past work and replay them at decision time. When such an agent errs, an end-to-end benchmark cannot tell whether it lacked the right experience or failed to use it. Teams then spend effort improving memory writing or retrieval when the bottleneck is the reading model, or the reverse.

This benchmark isolates the second case. Given relevant experience, does the model take the action the experience implies? In deployed memory the experience is often cases ("last time the colleague relayed the request we asked the traveler first") rather than a rule, so the model must infer the rule and then judge whether it applies.

### Mechanism

**Pair scoring.** Each item is a pair of situations that differ in one detail (for example, who sent the request) and need different actions under a local rule. A pair counts as solved only if both actions are correct, so guessing one fixed action scores zero.

**Memory conditions.** *Cases*: past episodes. *Rules*: the decision rule stated with its reason. *Principles*: facts about what a cue means plus a general principle, which the model must combine. *Summary*: team practices in prose. *Local* memory covers only the rule under test; *Team* memory covers all of a team's rules, so the model must also find the relevant one.

**Reasoning effort.** Many API models expose a setting that controls how long the model thinks before answering.

**Benchmark construction (authors' description).** ERB has 384 pairs from 128 fictional teams across several domains. The same pairs are run under five released conditions (None; Local Cases; Local Cases plus two near-match distractor episodes; Team Principles of 290-480 words; Team Summary of 290-450 words), giving $384\times2\times5=3{,}840$ inputs. Analysis-only conditions on the same pairs add Local Rules (28-66 words plus the team's reason), Local Principles, Team Cases and Team Rules, plus two controls: Bare Rules (no reason) and source labels on the rule.

Scoring is deterministic: the model must return an action and any tool; a pair is solved only when both variants are exactly right. Fourteen models are run, eight of them at default, lowest and highest reasoning effort, at temperature 1.

**What to do with it.** The released conditions form a diagnostic profile. Local Cases test reading selected experience; Local Rules separate reading from following; Team Principles and Team Summary are closest to deployed memory. A reader-side method (a prompt, more reasoning, fine-tuning) is compared condition by condition on the same items; a writer-side method can replace Team Principles or Summary with memory it writes from the same episodes (Team Cases), keeping pairs and gold actions unchanged.

### Why it works

The authors call the gap between rules and principles the *composition cost*: it is a measured difference between two texts, not a pure measure of reasoning. They rule out three simpler explanations: it is not length (Local Principles are 192 words, Local Cases 404, and models read cases better), it is not a misleading generic principle, and it is not cards that lack the answer.

One failure mechanism they document: generic principles can override a local rule. An airline team must re-read the reservation on EU/UK sites but simply close on US/CA sites. Several models get both states right from cases or rules, but with team principles they re-read on the US/CA state too, because the principle card also says to confirm what the system saved after a submission. Both annotators judged the card sufficient to choose "Stop", so the error is in reading the card. My read: models over-apply broad, high-salience instructions, and prose that states conditions and a reason tells them when a rule stops applying.

### Evidence

**Setup.** 14 models (API models at several reasoning efforts; Qwen3.5-27B, Qwen3.5-9B and another open model served locally). The names below are as printed in the paper. "Significant" means the team-clustered 95% bootstrap interval excludes zero.

- **No memory:** no run solves more than 4.2% of pairs.
- **Cases versus rules.** GPT-5.2 solves 78.9% of pairs given the rule but 34.6% given the cases (32.3% at its highest reasoning effort); with cases it gives the same decision at both inputs in 48% of pairs, against 2-6% for the strongest readers. DeepSeek V4.1 Flash on cases rises from 32.6% to 83.1% at max effort, so reasoning helps some models and not others.
- **Rule-following does not predict principle-using.** Seven models scoring 86.2-95.3% with Local Rules span 35.4-73.4% with Local Principles; rank correlations are moderate and not significant (Spearman $\rho$ 0.24-0.56 across 9 models).
- **Composition cost:** every model loses 16 to 54 points moving from Local Rules to Local Principles.
- **Team-level memory.** With relevant cases pre-selected the strongest models exceed 90% (95.6% at highest effort), but no run at any effort exceeds 82.6% with Team Principles or 65.6% with the Team Summary. Of 51 pairs no run solves with the Summary, annotators judged it insufficient for 18 (a needed condition was compressed away).
- **Labels matter.** The same bare rule labelled "current team policy (verified by the team lead)" versus "a teammate's past experience (may not hold in every case)" changes accuracy by up to 20 points (one model: 90.9% as policy, 72.1% as experience). Dropping the team's reason lowers some models significantly (89.3% to 81.2% for one).
- **End-to-end tie-in.** With oracle decision rules on tau2-bench retail, GPT-5.2 task success rises from 72.5% to 92.5%. The authors caution this shows correct guidance is usable, not that distilled experience yields the same gain.

### Limitations and open questions

**Not tested.** The authors state ERB is synthetic, text-only and scores a single next step, so compounding errors over long interactions are outside it. Teams, rules and libraries were drafted with LLM assistance. Whether ERB scores predict end-to-end gains from distilled experience is untested (only the oracle-rule experiment on tau2-bench).

**Threats.** One prompt and schema for all models; reasoning settings differ in what each API accepts. Rank correlations across models use only 9 models and are not significant. The gold action is fixed, so the label experiments measure agreement with the hidden rule, not whether caution is reasonable.

**My read:** the practical lesson is robust to the benchmark's synthetic nature: if your memory writer emits principles or summaries, measure with the model that will read them. The exact point gaps are specific to these items and models.

### How to apply

**When to reach for it:** you are building or choosing an agent memory format, or you see an agent ignore a lesson it has stored.

**Steps.**
1. Take a handful of decision points where your agent has made a recurring mistake. For each, write a pair of situations that differ in one detail and need different actions.
2. Render the same lesson as raw cases, an explicit rule with its reason, and a facts-plus-principles card. Run your agent's model on each.
3. If the rule condition is much better than cases, change the memory writer to emit conditions and reasons ("when X, do Y, because Z"), not bare principles or open-ended summaries.
4. Mark verified policy differently from retrospective notes, since labels shift behaviour.

**Pitfalls.** Do not infer end-to-end gains from a single-step benchmark. **Cost:** small; the benchmark is 3,840 short inputs per model.

**Smallest experiment:** 20 of your own paired situations, three memory renderings, and your production model: compare pair accuracy across renderings.

Assessment: Try in an experiment. Cheap to replicate on your own agent, and it changes how memory should be written even if exact numbers will differ.

### Connections

Closest prior work is the experience-memory literature for agents (storing and retrieving trajectories or skills) and end-to-end benchmarks such as tau-bench, which report task success without separating memory content from reader ability. The difference here is a controlled, paired design in which the decision, the situation and the gold action are fixed and only the memory form changes, plus the finding that rule-following, case-reading and principle-using are separable abilities.

**Connections.** Idea 2 (belief-grounded skill adaptation) converts a retrieved procedure into explicit guidance, which this paper's rule condition suggests is the form models use best. Idea 10 diagnoses which skill chunks help; this idea diagnoses whether the reader can use them at all. Idea 4 offers a different way to deliver information (latent context), but the reader-side questions here still apply to it.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience](https://arxiv.org/abs/2612.16090) — On ERB's 384 paired situations, GPT-5.2 solved 78.9% of pairs given the explicit rule but 34.6% given the same rule as cases, every model lost 16-54 points from Local Rules to Local Principles, and relabelling an identical rule as verified policy versus past experience shifted one model from 90.9% to 72.1%.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: +relation combines-with AG-20270101-08.
- 2026-12-14: created from bulletin 2026-12-14 (#3).
