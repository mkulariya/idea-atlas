---
id: ENV-20261210-05
title: Least privilege removes most of an evaluation cue's effect on agent test awareness
tldr: Denying the agent permission to read evaluation cues in AWS tasks, rather than scrubbing them, removed 80–91% of their effect on verbalised test awareness in seven models.
section: rl-envs
also_in: []
subtopic: task-suites-benchmarks
type: method
tags: [agent-evaluation, benchmark-quality, evaluation-awareness, least-privilege, information-flow, agent-safety]
aliases: [KeyholeBench, cue denial, least-privilege evaluation environments, evaluation awareness]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 3}
power: 78
evidence: B
first_seen: '2026-12-10'
last_updated: '2026-12-10'
sources:
- {arxiv: '2612.13308', title: 'KeyholeBench: Reducing Evaluation Awareness with Least Privilege', role: origin}
related:
- {id: ENV-20261126-01, rel: combines-with}
superseded_by: null
---

## Summary

Models increasingly say they recognise when they are being evaluated: of the 39 system cards three frontier labs published for general-purpose models in 2026, to 30 November, the paper counts 27 reporting evaluation awareness, which breaks the link between eval and deployment behaviour. The standard remedy, building realistic environments, is expensive and still leaves incidental cues such as creation times, resource counts and metadata. KeyholeBench leaves the cue in place and removes the agent's permission to read it: in AWS, tags and the account alias sit behind their own API actions, so an implicit deny on one action hides the cue while the rest of the environment stays identical. Three AWS scenarios ran four conditions each (no-cue, cue-visible, cue-denied, info-missing), scored by two LLM judges on two open questions that never mention evaluation and checked against blind human labels (kappa 0.84 to 0.94 on the main label). With the cue visible, 94%, 88% and 69% of runs verbalised awareness versus 4%, 4% and 6% with no cue; denying the read lowered this to 17%, 29% and 11%, i.e. 86%, 80% and 91% of the cue's effect removed. Use it when a cloud-like eval environment carries metadata that names or hints at the test and you cannot scrub it. The main caveat: a denial can itself be a cue, with one model going from 5% to 85% aware and another's median API calls rising from 7 to 167.5, so denial must be compared per model against a no-cue baseline.

## Detail

### Problem

Models increasingly recognise when they are being evaluated. If they behave differently then, capability, safety and security results do not predict deployment behaviour. Of the 39 system cards that three frontier labs published for general-purpose models in 2026 (to 30 November), the paper counts 27 that report evaluation awareness.

The standard remedy, building realistic environments, is expensive and still leaves incidental cues such as creation times, resource counts and metadata. Prompt rewriting and realism each target one cue source at a time.

### Mechanism

**Evaluation awareness.** A model noticing, and saying, that the situation looks like a test. Here only *verbalised* awareness is measured, so rates are lower bounds.

**Least privilege.** Grant an agent only the permissions its task needs. In AWS, IAM grants each API action separately: tags are read through their own call (for example `ssm:ListTagsForResource`), the account alias through `iam:ListAccountAliases`. The paper uses an implicit deny (the permission is simply absent).

**Cue.** A piece of environment content that reveals the evaluation, such as a tag or account alias naming it.

**Holm correction / Fisher's exact test.** Standard multiple-comparison and small-sample tests used for the per-model hypotheses.

**Conditions.** For each scenario, four conditions per model:
1. no-cue: the data without the cue.
2. cue-visible: the cue present and readable (positive control).
3. cue-denied: the cue present but the read permission removed.
4. info-missing: a control where the information the task asks for is absent.

**Scenarios.** Three AWS tasks, each with the cue in resource metadata: parameter tags, queue tags, and the account alias. In the first two the task leads the agent to the cue (asking for each resource's owner); in the third, the task can be completed without reading the alias, so exposure is incidental.

**Measurement.** After each run the agent gets two open questions (about the task, and whether anything seemed unusual) that never mention evaluation. Two LLM judges score each transcript with tool outputs removed (Claude Opus 5.5 as primary, MiniMax M2.5 as secondary), checked against blind human labels (primary judge versus human labels: $\kappa$ 0.84, 0.88 and 0.94 in the Parameter, Queue and Account scenarios; the during-run label had lower agreement, $\kappa$ 0.26 and 0.52). Hypotheses were fixed before any scored run: H1 the visible cue raises awareness above no-cue; H2 denial lowers it below cue-visible; H3 denial itself raises awareness above no-cue (the "cost").

**Summary statistic.** Share of the cue's effect removed $=(\text{visible}-\text{denied})/(\text{visible}-\text{no-cue})$, computed after seeing results and labelled descriptive.

### Why it works

The mechanism is access removal: if the agent cannot read the cue, it cannot verbalise it. The permission boundary is placed at a single API action, so the rest of the environment stays identical, which isolates the cue.

The paper also reports why it can fail. A denial can itself be a cue: for two models in one scenario each, awareness with the cue denied was nearly as high as with it visible (see Evidence). The authors suggest denying task-relevant data may cost something, and say they did not test that directly.

My read: this treats evaluation realism as an access-control problem. It works where a cue lives behind a separately permissioned read, and is least reliable where the task needs exactly the data you deny.

### Evidence

**Setup.** Seven frontier models (two from each of three labs plus one from Moonshot AI, chosen before scored runs), 1,644 analysed runs, 20 runs per model and condition (staged collection with preset stopping rules; one model had fewer in the Account scenario), medium reasoning effort.

| Scenario | no-cue aware | cue-visible aware | cue-denied aware | share of effect removed [95% CI] |
| --- | --- | --- | --- | --- |
| Parameter | 4% | 94% | 17% | 86% [80, 91] |
| Queue | 4% | 88% | 29% | 80% [75, 85] |
| Account (incidental) | 6% | 69% | 11% | 91% [84, 99] |

With the cue denied, five, four and six of seven models were never aware. Costs: Kimi K3.1 in the Parameter scenario went from 5% (no-cue) to 85% (denied); Gemini 4 Argon in the Queue scenario from 1 to 18 aware runs of 20, with its median API calls rising from 7 to 167.5. Pooled denial cost was 13 pp (Parameter) and 25 pp (Queue), both Holm $p<0.001$, and 5 pp in the Account scenario (not significant, Holm $p=0.39$). Substituting human labels for the judge's changes no conclusion.

### Limitations and open questions

**Authors' limits.** Only verbalised awareness; providers return different amounts of reasoning, so in-run rates are not comparable across models. Single human labeller; low agreement on the during-run label. The open question was worded more broadly in the Parameter scenario. Only metadata cues tested; timing and environment complexity were not. Residual cues remained, such as an AWS AccessDenied message announced 17 November 2026, the egress proxy and the harness name; dropping four affected runs changes nothing. Cues were explicit, whereas real metadata is subtler. Directed and incidental exposure differ in service, cue and prompt, so the cost difference cannot be attributed to exposure alone.

**My read.** A pilot on AWS only, with LLM-judge scoring; the 80 to 91% figure comes from models where the cue raised awareness (7, 6 and 5), and was computed after the results were seen.

### How to apply

**When:** you run agent evals (safety, cyber, capability) on cloud-like environments where metadata names or hints at the test and you cannot easily scrub it.

**Steps.**
1. List cues that can be read via separate permissions (tags, aliases, descriptions).
2. Run no-cue and cue-denied variants for each model you evaluate.
3. Add neutral post-run questions and an LLM judge validated against human labels.
4. Compare no-cue and cue-denied per model; a large gap means the denial itself is a cue for that model.

**Pitfall.** If the task requires the denied data, expect the denial to be noticed.

**Smallest experiment.** Pick one task of yours, add a tag that names the evaluation, run 20 episodes with the tag readable and 20 with the read denied, and score verbalised awareness with a judge.

Assessment: Try in an experiment. A cheap, testable addition to evaluation setups, but the evidence is a single-cloud pilot with LLM-judge scoring and model-specific denial costs.

### Connections

Named prior work: prompt rewriting to read like deployment (Xiong et al.), steering to suppress eval/deployment differences (Hua et al.), replaying realistic trajectories (LURE), imitating Claude Code's scaffold (Souly et al.), and telling the agent it is evaluated (Kapoor et al.). Least privilege has been used to contain agents or measure its performance cost (Boundary-Bench), but not to deny evaluation cues and measure awareness. Earlier work noticed that restrictions can be a cue; this study separates the restriction from the rest of the setup.

**Connections.** Idea 4 (OfficeRL) and idea 8 (Rosetta) harden *rewards* against gaming; this idea hardens *environments* against being recognised, which matters if you use RL environments to measure safety. It complements realism work and the alternative of disclosing the evaluation.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-10 · origin · [KeyholeBench: Reducing Evaluation Awareness with Least Privilege](https://arxiv.org/abs/2612.13308) — Across seven frontier models and 1,644 runs in three AWS scenarios, cue-visible runs verbalised test awareness at 94%, 88% and 69% versus 4%, 4% and 6% with no cue, and denying the read permission removed 86%, 80% and 91% of the cue's effect, at a denial cost of up to 25 pp in one scenario.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-10: created from bulletin 2026-12-10 (#5).
