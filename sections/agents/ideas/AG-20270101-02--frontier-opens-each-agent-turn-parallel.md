---
id: AG-20270101-02
title: Frontier opens each agent turn; parallel small-model attempts finish it once entropy drops
tldr: Let the frontier model open each agent turn until its entropy stays low for 64 tokens, then finish the turn with three parallel small-model attempts, cutting cost 34-65%.
section: agents
also_in: [post-training]
subtopic: architectures-scaffolds
type: method
tags: [model-routing, cost-reduction, test-time-compute, training-free, long-horizon-agents]
aliases: [TokenArb, token arbitrage, asymmetric test-time scaling, intra-turn entropy-triggered hand-off]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 3}
power: 76
evidence: B
first_seen: '2027-01-01'
last_updated: '2027-01-01'
sources:
- {arxiv: '2612.48596', title: 'Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System', role: origin}
related:
- {id: AG-20261126-02, rel: alternative-to}
- {id: AG-20261127-07, rel: alternative-to}
superseded_by: null
---

## Summary

Long-horizon agents pay frontier prices on every turn, and with prefix caching input is cheap while output tokens, generated one at a time on the large model, dominate the bill; routers and cascades send a whole task to one model, so hard tasks routed small fail and easy tasks routed big waste money. TokenArb is a serving overlay in front of two existing deployments: the frontier model opens every turn, and the overlay tracks the mean of the top-20 next-token entropy over the last 64 tokens. When that mean falls below 0.05, the frontier request is cancelled and the transcript plus opening go to the small model as plain text for k = 3 continuations sharing one prefill; the first attempt that terminates on its own and parses as a valid action is committed, with no judge scoring quality and the frontier model seeing the result at the next turn. On terminus-2 over 225 Aider Polyglot exercises and 87 Terminal-Bench 2.1 tasks, cost per task fell 34-65% while 85.1-99.5% as many tasks were solved, solved tasks per dollar rose 1.4-2.9x with paired confidence intervals above 1 in every combination, and latency fell 17-58%. The hand-off removes 39-69% of frontier output per task, and the hedged attempts cut invalid replies by 62-64% for 2-10% extra cost. Use it when agent turns are output-heavy and tool actions are mostly reversible; the worst Terminal-Bench pair keeps only 85.1% of frontier solves, costs are GPU-time based rather than API prices, and the validity check is syntactic.

## Detail

### Problem

Long-horizon agents call a model turn after turn, and each turn adds frontier-model tokens to the bill. Input is mostly cheap now: because each prompt extends the previous one, serving engines reuse the cached keys and values of the shared prefix (**prefix caching**), and the paper cites 84.6–99.5% of agent input tokens being served from cache. Output tokens are the expensive part, since they are generated one at a time on the large model.

The usual cost levers are coarse. A **router** sends a whole task to either the big or the small model, so hard tasks routed small fail and easy tasks routed big waste money. Neither uses the fact that, within one turn, the hard part (deciding what to do) is often short and the rest (writing out the command, the code edit, the boilerplate) is predictable.

### Mechanism

**Next-token entropy** $H_t = -\sum_v p_t(v)\log p_t(v)$, where $p_t(v)$ is the model's probability for token $v$ at position $t$. It is high while several continuations are plausible and near zero when one dominates.

**Test-time scaling** means spending more inference compute, here by sampling several attempts in parallel, to raise reliability.

**Solved tasks per dollar** is the paper's "intelligence per dollar": task success rate divided by cost per task, where cost is the GPU time of the tokens times the GPU rental price.

TokenArb is a serving overlay in front of two existing deployments, a frontier model and a small model. For each agent turn:

1. **Opening.** The frontier model reads the transcript and starts generating. The overlay streams the top-20 log-probabilities per token and tracks the mean entropy over the last 64 tokens,
$$\bar H_t = \frac{1}{64}\sum_{i=t-63}^{t} H_i ,$$
where $H_i$ is estimated from the top-20 log-probabilities.
2. **Hand-off.** When $\bar H_t < \theta$, the overlay cancels the frontier request and sends the transcript plus the opening, as plain text, to the small model, asking for $k$ continuations. If $\bar H_t$ never drops below $\theta$, the frontier model writes the whole turn.
3. **Hedged offload.** The $k$ attempts share one prefill through the small model's prefix cache. The first attempt that terminates on its own with an action the agent can parse is committed and the others are cancelled. No judge scores quality; the frontier model will see the result at the next turn. If none is valid, the first that terminated is used; if none terminates, the frontier model regenerates the turn.
4. **Session affinity.** All attempts of a task go to one small-model instance so its cache keeps the transcript across turns.

Defaults used everywhere in the paper: $\theta = 0.05$, $k = 3$, window 64 tokens.

### Why it works

The frontier model still opens every turn after reading the latest tool result, so the decision-bearing tokens (what to try next, which file, which hypothesis) come from the strong model. Once a 64-token window is consistently low-entropy, the frontier model is mostly transcribing a plan it has already committed to, and a small model conditioned on that opening can finish it. Averaging over a window avoids false triggers from the many near-deterministic sub-word tokens between a few high-entropy connectives.

Small models fail in specific ways, such as repetition loops and unparsable actions; parallel attempts cost little because they share a prefill and use cheap tokens, and the validity check catches exactly those failure modes. My read: this is speculative decoding's intuition (cheap model for easy tokens) moved from token level to segment level, with correctness supervised by the agent loop rather than by exact verification.

### Evidence

**Setup.** Frontier: GLM-5.3 (4 AMD MI355X) and DeepSeek-V4-Pro (8 MI355X); small: Gemma 4 31B and Qwen3.8-27B (1 MI300X each, at a second provider). Agent: terminus-2 on the 225 Aider Polyglot exercises and the 87 Terminal-Bench 2.1 tasks that do not need hardware virtualization. Success is avg@3 (mean over three runs of every task).

**Results** (Figure 5, all eight model-benchmark combinations):

| Metric | vs. frontier alone |
|---|---|
| Cost per task | 34–65% lower |
| Tasks solved | 85.1–99.5% as many (Aider 92.2–99.5%; Terminal-Bench 85.1–96.0%) |
| Solved tasks per dollar | 1.4–2.9× (paired 95% CI above 1 in every combination) |
| Latency per task | 17–58% lower |

The hand-off removes 39–69% of frontier output per task; the replacing small-model tokens cost 0.03–0.10× as much. Best case, GLM-5.3 with Gemma 4 31B on Aider: 65% cheaper, 99.5% as many tasks solved, while Gemma alone solves only 59% as many.

**Baselines** (GLM-5.3 + Gemma 4 31B): to match TokenArb's solves, production routers (vLLM Semantic Router, LiteLLM, NVIDIA) cost 2.8–2.9× as much on Aider and 1.4–2.1× on Terminal-Bench; at equal cost they solve 69.2–71.7% and 67.9–75.9% of GLM-5.3's tasks versus 99.5% and 86.3%. Gemma with the same 3 parallel attempts but no frontier opening costs 2% and 8% of GLM-5.3 but solves under 60% as many.

**Ablation:** hedged offload reduces invalid replies by 62–64%, and its extra attempts are 2–10% of cost per task.

### Limitations and open questions

Tested on two coding and terminal benchmarks with one agent scaffold (terminus-2); no web, GUI or long multi-agent workloads. On Terminal-Bench the solve rate falls to 85.1% of frontier in the worst pair, a real loss for high-stakes tasks. One threshold ($\theta = 0.05$) served all pairs, but the authors note the right value can depend on the models. Costs are GPU-time based, not API list prices; with API pricing the ratio depends on the provider's price gap.

My read: the validity check is syntactic, so a small model can write a parseable but wrong command; the frontier model's recovery at the next turn is the safety net, which works for reversible tool calls and less well for irreversible ones.

### How to apply

**When:** you already serve (or can call) a frontier and a small model, your agent's turns are output-heavy (code edits, commands), and tool actions are mostly reversible.

**Steps.**
1. Stream top-20 log-probabilities from the frontier endpoint; compute a 64-token running mean entropy.
2. At $\bar H < 0.05$, cancel and send transcript + opening to the small model with $n = 3$ continuations (same prefix, so one prefill).
3. Commit the first attempt that stops naturally and parses as a valid action; fall back as described.
4. Pin each task to one small-model replica for cache reuse.

**Pitfalls:** make sure the small model continues the assistant message rather than starting a new turn (chat templates matter); cap small-model max tokens to catch loops.

**Smallest experiment:** replay 50 tasks from your agent benchmark with and without the overlay at $\theta \in \{0.03, 0.05, 0.1\}$, measuring solve rate, frontier output tokens and dollars. A day of engineering on top of an OpenAI-compatible proxy.

Assessment: Try in an experiment. Large, well-measured savings with no training, but validate the solve-rate loss on your own workloads before defaulting to it.

### Connections

Related approaches: routers and cascades (whole task or whole query to one model), speculative decoding (token-level drafting with exact verification, same tokenizer, co-located), and parallel sampling of one model. The new element is an **intra-turn, entropy-triggered, one-way hand-off** between independent deployments, with parallel small-model completion committed without a judge. It needs no training and no serving-engine changes, only streamed log-probabilities, prefix caching, continuation from a prefix and cancellation.

**Connections.** Idea 4 attacks the same cost problem from the action-space side: fewer, shorter turns. Together they suggest cheap agents come from giving the expensive model less to write, not from picking a weaker model. It also sits next to routers rather than replacing them: the paper notes a router could select a TokenArb pair as one of its models.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2027-01-01 · origin · [Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System](https://arxiv.org/abs/2612.48596) — TokenArb hands an agent turn from a frontier model to a small model once the 64-token mean top-20 entropy falls below 0.05 and commits the first valid of three parallel attempts, cutting cost per task 34-65% while keeping 85.1-99.5% of solved tasks and raising solved tasks per dollar 1.4-2.9x across eight model-benchmark pairs.

## Revision history
<!-- Append-only. Newest first. -->
- 2027-01-01: created from bulletin 2027-01-01 (#2).
