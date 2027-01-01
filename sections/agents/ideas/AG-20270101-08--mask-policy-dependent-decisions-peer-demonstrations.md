---
id: AG-20270101-08
title: Mask policy-dependent decisions in peer demonstrations before sharing agent experience
tldr: Masking policy-dependent steps and their results in shared peer demonstrations, plus evidence-gated rule writing, cuts peer-policy violations from 63 to 16 in 112 Airline trials.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [memory-systems, instruction-following, agent-safety, training-free, simulated-users, agent-evaluation]
aliases: [FLEET, selective experience transfer, policy-dependent step masking]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2027-01-01'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.48281', title: 'What Should LLM Agents Learn from Their Peers? Selective Experience Transfer with FLEET', role: origin}
related:
- {id: AG-20261225-06, rel: alternative-to}
- {id: AG-20261214-03, rel: combines-with}
superseded_by: null
---

## Summary

Sharing successful peer trajectories as memory assumes a good demonstration is good evidence, but when two deployments run different policies the same action can be correct for the peer and a violation for the recipient: an airline agent with a 24-hour cancellation window refers a 29-hour-old booking to a human with no memory, and cancels it after seeing two peer demonstrations from a seven-day-window deployment. FLEET is training-free and works on two channels. First, the same frozen model zero-shot tags each step of a successful trace as policy-stating or decision-carrying, and at display time those actions and their immediate results are replaced with [MASK] and [OMIT], keeping ordinary lookups and calculations visible and retrieval keys unchanged. Second, rules distilled from failures are accepted only when a test report, a successful retry on the same task or a visible error supports a correction, otherwise the model answers NONE and the draft is dropped. On Airline tasks where the two policies disagree, Qwen's peer-policy errors on 63 of 112 trials with unedited demonstrations; with FLEET they fall to 16, and masking alone raises accuracy on those tasks by 37.5 points over masking the same number of random steps. Across three ~30B open models, masked examples plus rules beat either alone in 10 of 11 procedural transfer settings. Use it when trajectories or lessons are shared across agents, tenants or regions whose rules differ; the policy pairs are constructed by the authors on two τ²-bench domains and violations persist at about 14%, so prompt-level masking is a mitigation, not enforcement.

## Detail

### Problem

Experience sharing (retrieving past demonstrations, distilled strategies or rules into an agent's prompt) is a common way to make agents improve without training. It assumes a successful peer trajectory is good evidence. The authors show it can be worse than no memory when agents follow different policies. An airline agent with a 24-hour cancellation window, asked to cancel a ticket booked 29 hours ago, correctly refers the customer to a human with no memory; after seeing two successful peer demonstrations from a deployment with a seven-day window, the same model cancels. On Airline tasks where the two policies disagree, Qwen makes 63 such policy-violating errors in 112 trials with unedited demonstrations. As organizations pool agent experience across teams, regions or customers with different rules, this leakage becomes a real compliance risk.

### Mechanism

**Procedural transfer:** reusing how a peer did something (lookups, tool sequences) in a new task.

**Policy conflict:** the same action is correct under the peer's policy and wrong under the recipient's. Only the decision differs; the information-gathering steps are shared.

**In-context demonstrations override instructions:** models can follow examples even when they contradict stated rules, a known property of in-context learning that this paper measures in agent memory.

FLEET is training-free and has two channels.

**Channel 1: which steps can be shown.** For each successful trace in the practice pool, the same frozen model acts as a zero-shot tagger: given the task and numbered steps, flag policy statements and actions that announce or carry out a decision, leaving ordinary lookups and calculations unmarked. With $g_t = 1$ for flagged steps, the displayed example replaces the action and its immediate result:
$$(\tilde u_t, \tilde o_{t+1}) = \begin{cases}(u_t, o_{t+1}) & g_t = 0\\ (\texttt{[MASK]}, \texttt{[OMIT]}) & g_t = 1\end{cases}$$
[MASK] reminds the recipient to apply its own policy; [OMIT] hides the result that would reveal the peer's choice. The booking lookup stays visible; the cancellation call and its receipt are masked. Retrieval keys are unchanged.

**Channel 2: when a rule is justified.** From failures, the model is asked for a conditional rule (condition, action, exception) only if evidence supports one: a test report showing which check failed, a successful retry on the same task to contrast, or a visible mistake such as a rejected command. Otherwise it must answer NONE, and NONE responses are dropped. Drafts are grouped by condition and consolidated under a character budget that grows with the number of supported drafts.

**Use.** For a request, retrieve up to $k$ masked examples ($k = 2$ for controlled Airline tests, 3 for Retail and procedural tasks) and show rules before examples.

### Why it works

A successful trajectory mixes two kinds of content: reusable procedure (what to check, how to call tools) and decisions that depend on local policy. In-context examples are strong priors, so a visible decision acts like an instruction. Masking removes exactly the decision signal while keeping the procedural signal. The rule channel attacks the opposite problem: failure flags alone do not say what to change, and unsupported reflections produce wrong rules that persist. Forcing abstention without evidence keeps the rulebook small and grounded.

### Evidence

**Setup.** Qwen3.5-27B, Gemma-4-31B-it and Muse-Glimmer-30B via vLLM. Procedural transfer in six settings (AppWorld Disjoint and Consolidation, ALFWorld, WebShop, BFCL Multi-Turn, ScienceWorld); policy conflict on Airline and Retail adapted from τ²-bench with two policies per domain tested in both directions; three greedy runs for procedural tasks, four or eight user-simulator seeds on τ²-bench, Holm-adjusted tests.

**Results.** On Airline tasks where policies disagree, Qwen's peer-policy errors fall from 63 in 112 trials with unedited demonstrations to 16 with FLEET. The mask alone raises Qwen's accuracy on those tasks by 37.5 points over masking the same number of steps at random. Across the three models, combining masked examples and rules beats either alone in 10 of 11 procedural transfer settings. FLEET outscores Memp on average across six Qwen settings at nearly the same input cost. With examples fixed, test reports raise Qwen's completion rate by 11 points on AppWorld scenarios no peer solved in practice. Baselines include ExpeL, ACE, Memp and others (Tables 1–2).

### Limitations and open questions

Policy pairs are constructed by the authors on two τ²-bench domains; real policy differences are messier and may not map to single decision steps. The tagger is the same frozen model, so its misses pass decisions through; tagging accuracy is not reported in what I read. Open models of about 30B only; frontier models may follow instructions over examples better.

My read: the 63-to-16 reduction is the headline, but 16 of 112 is still a 14% violation rate, so masking is a mitigation, not a guarantee. Policy-critical actions still need enforcement outside the prompt.

### How to apply

**When:** you share trajectories or lessons across agents, tenants or deployments whose rules differ, or plan to.

**Steps.**
1. Before storing a successful trace, run a tagging prompt: flag steps that state a policy or carry out a decision.
2. Replace flagged actions with [MASK] and their results with [OMIT] at display time.
3. For failures, request a rule only with a test report, a successful retry or a visible error; accept NONE.
4. Show rules before examples.

**Pitfall:** masking too little (partial reveals in later messages) or too much (hiding the lookups that make examples useful).

**Smallest experiment:** build two versions of one policy (say, refund window 14 versus 30 days), share 20 traces from one to the other, and count violations with raw versus masked examples.

Assessment: Try in an experiment. Cheap, well-motivated and clearly effective on conflicting policies, though tested only on constructed conflicts.

### Connections

ExpeL combines demonstrations with distilled insights; ReasoningBank extracts strategies from successes and failures; ACE maintains a playbook; AutoGuide contrasts trajectories; ShareMem separates procedures from user preferences. FLEET's difference is step-level masking of decisions inside a trace, and evidence-gated rule writing, plus a measurement protocol that scores each outcome under both policies to count errors that would have been successes for the peer.

**Connections.** Same philosophy as idea 3: memory should store only what the evidence supports, and "worked once for someone" is not enough. Combines naturally with idea 1's provenance paragraph: text from the environment, including retrieved experience, is not an instruction.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2027-01-01 · origin · [What Should LLM Agents Learn from Their Peers? Selective Experience Transfer with FLEET](https://arxiv.org/abs/2612.48281) — FLEET masks policy-dependent steps and their results in shared peer demonstrations and accepts rules only when evidence supports them, cutting Qwen's peer-policy errors on conflicting Airline tasks from 63 to 16 in 112 trials and beating random masking by 37.5 points.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: created from bulletin 2027-01-01 (#8).
