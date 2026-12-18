---
id: AG-20261204-10
title: Treat each playbook rule as an individual with leave-out utility; only gated edits survive.
tldr: Estimating each playbook rule's utility by leaving rules out under a bandit schedule and accepting edits only on a deterministic re-run cuts playbook tokens by 56-63% at similar task scores.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [scaffold-search, memory-systems, training-free, cost-reduction, agent-evaluation]
aliases: [RACE, rule-evolving agentic context engineering, per-rule leave-out utility]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 71
evidence: B
first_seen: '2026-12-04'
last_updated: '2026-12-18'
sources:
- {arxiv: '2612.03366', title: 'RACE: Rule-evolving Agentic Context Engineering', role: origin}
related:
- {id: AG-20261127-06, rel: alternative-to}
- {id: AG-20261210-09, rel: alternative-to}
- {id: AG-20261218-10, rel: alternative-to}
superseded_by: null
---

## Summary

When model weights are frozen, agents are often adapted by editing a text playbook, and both failure modes — rewriting the whole playbook or growing it append-only — come from having no per-rule measure of whether a rule helps. RACE stores rules as versioned records, and for each training example leaves out about sqrt(M) of M active rules chosen by a UCB score, runs a branching rollout under the full playbook and a deterministic rollout under the reduced one, and updates each selected rule's utility from the clipped score difference. An LLM then reflects on branches that diverge at the same decision point and proposes add, modify or delete edits, shown each rule's LCB; an edit survives only if a deterministic re-run satisfies v_post > v_pre or v_post = 1, with up to three retries before restoring the previous state. Leaving out the lowest-LCB third of rules scored higher than leaving out the highest-LCB third on all three source tasks, a mean difference of 3.69 percentage points. Against ACE with the same DeepSeek-V3.2 backbone, RACE uses 56.3%, 57.4% and 62.6% fewer playbook tokens on GDVBench, Search-QA and retrosynthesis, with mean Jaccard 46.28% versus 45.80%, Search-QA accuracy 60.0% versus 56.0% and retrosynthesis Pass@1 72% versus 69%. Use it when you maintain a growing playbook for a frozen agent; the robust claim is compactness at similar accuracy, since only the Search-QA gain has a paired 95% confidence interval above zero. The main caveat is that the gate evaluates an edit on the same example that produced it, and offline optimization costs 25-38% more time than ACE.

## Detail

### Problem

When model weights are frozen, teams adapt agents by editing a text playbook from past executions. Two failure modes are known: rewriting the whole playbook, which can erode domain knowledge the agent already relies on, and append-only growth, which inflates context and dilutes guidance. Both come from having no per-rule measure of whether a rule is helping. A playbook that grows without ever deleting a harmful rule costs tokens on every call and can quietly lower accuracy.

### Mechanism

**Playbook / context engineering.** A list of natural-language rules or lessons prepended to the agent's prompt and updated from experience instead of fine-tuning (ACE and GEPA are prior methods).

**UCB (upper confidence bound).** A bandit rule that picks the option with the highest mean estimate plus an exploration bonus that shrinks as it is tried more. LCB is the mean minus the bonus.

**Leave-out valuation.** Estimate an item's value as the change in score when it is removed.

**EMA.** Exponential moving average.

**Jaccard.** Overlap between predicted and gold sets of extracted items, intersection over union.

For each training example $(x,y)$ with a frozen agent and a rule pool $\mathcal R$:

1. **Pick rules to leave out.** Choose $k=\max(1,\lfloor\sqrt M\rfloor)$ of $M$ active rules by UCB score $\mu_i+\beta\sqrt{\log(T+1)/\max(1,n_i)}$ (unpulled rules first) and form the sub-playbook $\mathcal R^-$.
2. **Two rollouts in parallel.** A branching rollout under the full playbook gives a tree-structured trajectory and score $v_{\mathrm{pre}}$, and a deterministic rollout under $\mathcal R^-$ gives $v_{\mathrm{sub}}$. Branches share the prefix up to a split, with split probability $\min(p_{\max},1-e^{-\lambda d_t})$, where $d_t$ is the number of turns since the last split.
3. **Update utilities.** Grouped reward $q=\mathrm{clip}(0.5+0.5(v_{\mathrm{pre}}-v_{\mathrm{sub}}),0,1)$ and for each selected rule $\mu_i\leftarrow(1-\alpha)\mu_i+\alpha q$, $n_i\leftarrow n_i+1$.
4. **Reflect.** An LLM compares branches that diverge at the same decision point and extracts a compact reusable insight.
5. **Edit with a gate.** The LLM proposes Add, Modify or Delete operations, shown the rules with their LCB as a conservative score. An edit is accepted only if a deterministic post-update rollout satisfies $v_{\mathrm{post}}>v_{\mathrm{pre}}$ or $v_{\mathrm{post}}=1$; otherwise retry up to three times, then restore the previous state. A modified rule retires the old version, so utilities keep attribution. New rules start at $\mu_0=\mathrm{clip}(0.5+0.5(v_{\mathrm{post}}-v_{\mathrm{pre}}),0,1)$.

### Why it works

The authors' account: rule-level utilities give the editor an empirical signal about which rules help, contrastive branches expose which decision caused success or failure, and the gate stops edits that do not improve the example. The final LCB ranking is informative: in all three source tasks, removing the lowest-LCB third of rules from a frozen playbook scored higher than removing the same number of highest-LCB rules (groups of 14, 11 and 7 rules; the paper reports a mean difference of 3.69 percentage points).

My read: this is a bandit-flavoured, leave-some-out ablation applied to prompt rules, with a hill-climbing acceptance test on a single example. The gate uses the training example the edit was written from, so overfitting to individual examples is a risk the paper does not remove.

### Evidence

**Setup.** Same backbone for all methods (DeepSeek-V3.2), same agents, data and tools. Baselines GEPA and ACE. Tasks: GDVBench (new; gene-disease validity curation from papers; 100 train, 100 validation, 200 test), PaperSearchQA (100/100/200) and BioASQ (200 test) with Search-R1 as the base agent, Retro* (50/50/100) and ChEMBL-1000 (100 test) with Retro-R1.

**Context length.** RACE uses 56.3% fewer playbook tokens than ACE on GDVBench, 57.4% fewer on Search-QA and 62.6% fewer on retrosynthesis.

**Scores.** GDVBench mean Jaccard 46.28% (RACE) versus 45.80% (ACE), with higher precision and lower recall (Table 1). Search-QA mean accuracy rises from 56.0% (ACE) to 60.0%, +2.5 on PaperSearchQA and +5.5 on BioASQ (Table 2). Retrosynthesis mean Pass@1 is 72% versus 69% (Table 3). Only the Search-QA gain has a paired 95% confidence interval entirely above zero (Table 12).

**Ablation (Table 5).** On Search-QA: UCB alone 56.25%; plus tree rollouts 57.75%; UCB plus gate 55.75%; UCB plus tree plus gate 60.00%. So the gate helps only with tree rollouts. On GDVBench the full configuration has the highest Jaccard (46.28%), precision (52.32%) and trend accuracy (50.76%) and the lowest normalized MAE (0.1660).

**Cost.** Offline optimization takes 25% longer than ACE on GDVBench, 38% longer on Search-QA and 33% longer on retrosynthesis.

### Limitations and open questions

**Stated by the authors:** random online branching may give insufficiently diverse branches, and branches are not compressed before the LLM sees them; reflection may work poorly on examples that are too easy or too hard, so rules depend on training order and difficulty (curricula might help).

**Threats:** small train and test splits (100-200 examples); only the Search-QA improvement has a confidence interval above zero; one backbone; the gate evaluates on the same example that produced the edit; grouped leave-out gives each selected rule the same credit regardless of its individual effect; and offline optimization costs 25-38% more time.

My read: the robust claim is *compactness at similar accuracy*. The accuracy gains should be treated as promising, not established.

### How to apply

**When:** you maintain a prompt playbook for a frozen agent and it keeps growing.

**Steps:**

1. Store rules as versioned records with id, text, lineage, mean utility and pull count.
2. Per training example, leave out $\lfloor\sqrt M\rfloor$ rules chosen by UCB, run the agent with and without them deterministically, and update utilities from the score difference.
3. Show the editor each rule's LCB and require a gate: accept an edit only if a deterministic re-run improves.
4. Prune rules with low LCB. Track playbook tokens next to accuracy.

**Pitfalls:** deterministic decoding (temperature 0) for the gate; the leave-out score is noisy for single examples.

**Smallest experiment:** take your current playbook, compute leave-out utilities over 50 validation examples, remove the bottom third by LCB and compare accuracy and token count.

Assessment: Try in an experiment. The leave-out utility with a gate is easy to add to a playbook loop, but the accuracy evidence is thin.

### Connections

Closest prior work: ACE (append-only or monolithic playbook updates from execution feedback) and GEPA (reflective prompt evolution). New: rule-level versioned records with bandit-estimated utility via grouped leave-out, tree-structured rollouts for contrastive evidence, and deterministic gating of edits.

**Connections.** Alternative to idea 9 (CRISP) for improving agents from experience: CRISP changes the weights, RACE changes the context. It combines with idea 8, where refined tool docs are another form of stored knowledge, and idea 1 argues for checking such systems across task sets.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-04 · origin · [RACE: Rule-evolving Agentic Context Engineering](https://arxiv.org/abs/2612.03366) — RACE scored a mean 3.69 percentage points higher when the lowest-LCB third of playbook rules was removed rather than the highest, and matched or beat ACE on GDVBench (46.28 vs 45.80 Jaccard), Search-QA (60.0 vs 56.0 accuracy) and retrosynthesis (72% vs 69% Pass@1) with 56-63% fewer playbook tokens, at 25-38% more offline optimization time.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-18: +relation alternative-to AG-20261218-10.
- 2026-12-10: +relation alternative-to AG-20261210-09.
- 2026-12-04: created from bulletin 2026-12-04 (#10).
