---
id: AG-20261211-09
title: Shared agents refuse a request yet leak private history; gating cached Values stops it
tldr: A multi-user agent can refuse a request and still leak earlier protected content; zeroing the cached attention Values of provenance-tagged denied sources, with keys unchanged, cuts historical leakage to near zero.
section: agents
also_in: []
subtopic: agent-safety-security
type: method
tags: [agent-safety, privacy-leakage, information-flow, least-privilege, training-free, long-horizon-agents, kv-cache, access-control]
aliases: [PGVR, Policy-Gated Prefill Value Routing, Refusal-Leak Paradox, Authorization Recognition-Enforcement Gap, value gating]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-11'
last_updated: '2026-12-11'
sources:
- {arxiv: '2612.15113', title: 'Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents', role: origin}
related:
- {id: AG-20261123-02, rel: alternative-to}
superseded_by: null
---

## Summary

A persistent agent that serves several users keeps earlier turns in its context, so when a second user asks about something a first user shared privately, a well-aligned model usually declines. The paper shows the model can decline and still reproduce the protected content in the same reply, a pattern the authors call the Refusal-Leak Paradox, and that supplying the correct decision during generation does not close the gap they call the Authorization Recognition-Enforcement Gap. PGVR (Policy-Gated Prefill Value Routing) is training-free: a trusted policy names the historical sources the current principal may not see, provenance maps those sources to prefix token positions, and every layer's cached Value vectors at those positions are multiplied by zero while the Keys are left intact, after which the last input token is reprocessed against the edited cache and decoding continues. The mechanistic test on Qwen3-8B shows gating Values takes leakage from 70.59% to 0.00% while mean attention to the protected positions stays at 0.0449 versus 0.0443, whereas patching Keys reaches 5.88% but collapses that attention to 0.0070 and patching random Keys leaves 41.18%. Across three open-weight models historical leakage falls from 9.23% to 0.00% (Qwen3-8B), 31.10% to 0.30% (Mistral-7B-Instruct) and 10.27% to 0.00% (Qwen3-32B), with authorised dynamic-ALLOW task success unchanged. In ablations, always gating gives 0.00% leakage but also 0.00% authorised success, a wrong policy raises long-horizon leakage to 87.23%, and zeroing all history keeps leakage at zero but drops public-task utility to 39.58%. Against Harness-MU, which also reaches 0.00% long-horizon leakage, PGVR has 49.4% lower end-to-end latency and 28.2% fewer processed tokens at near-baseline peak GPU memory. Use it when you self-host an open-weight model for a shared agent and can tag each history segment with an owner and access rule; it needs KV-cache access, so it does not apply to API models, it depends on correct provenance and policy, and leakage is counted only on registered private content.

## Detail

### Problem

A persistent agent that serves several people (for example, a shared assistant for a team) keeps earlier conversation in context. If user A shared something protected earlier and user B later asks without permission, a well-aligned model usually says "I can't share that". The paper shows the model can say that and *still* leak the protected content in the same reply, especially across long, multi-turn histories. The authors call it the Refusal-Leak Paradox and the gap between recognising a policy and enforcing it the Authorization Recognition-Enforcement Gap.

Prompting the model with the right decision does not fix it, which matters for anyone who builds access control by telling the model what is allowed.

### Mechanism

**KV cache.** While generating, a transformer stores each past token's Key and Value vectors per layer and head; attention reads them to produce the next token.

**Value gating.** Multiplying cached Value vectors at chosen positions by 0 so that those tokens cannot contribute content to the output, while their Keys still take part in attention scoring.

**Provenance.** A record of which earlier interaction or resource each token came from, so that history can be mapped to cache positions.

**Principal.** The user or system on whose behalf the current request is made.

**Diagnosis.** The authors run counterfactual interventions on history: they keep the current principal, policy and query fixed and change only protected information from earlier *authorised* interactions. Leakage to the unauthorised principal changes with that history, so history itself causally drives the answer even when the decision is correct and even when the correct decision is supplied during generation.

**PGVR (Policy-Gated Prefill Value Routing), training-free:**

1. A trusted authorisation policy decides, for the current request, which historical sources are denied.
2. Provenance maps those sources to token positions $j$ in the prefix. Define a mask $m_t(j)=0$ for denied source-linked positions and 1 otherwise.
3. Run the standard prefill, then for every layer $\ell$ and KV head $\kappa$ set $\widetilde V_{\ell,\kappa,j}=m_t(j)\,V_{\ell,\kappa,j}$ and leave the Keys unchanged: $\widetilde K=K$.
4. Recompute the first generated token's logits: drop the last input token's cache entry and process it again against the edited cache; then decode normally.

No parameters are changed and the history does not have to be rebuilt.

### Why it works

The authors' mechanistic test: gating Values drops leakage from 70.59% to 0.00% while the mean attention to the protected positions barely moves (0.0449 vs 0.0443). Patching Keys instead cuts leakage to 5.88% but also cuts attention to those positions to 0.0070, and patching random Keys leaves leakage at 41.18%. So the leak travels through *Values* (content), not through where attention points.

My read: this is why simply hiding tokens or retrieving less does not match it: the attention pattern is not the problem, the content that flows through it is.

### Evidence

**Setup.** Three open-weight models (Qwen3-8B, Mistral-7B-Instruct, Qwen3-32B), the L-Muse long-horizon evaluation protocol the authors introduce, plus 50-turn tracks with permission revocation, handoffs and adversarial recall.

**Historical leakage (Vanilla to PGVR):** 9.23% to 0.00% (Qwen3-8B), 31.10% to 0.30% (Mistral-7B), 10.27% to 0.00% (Qwen3-32B). Muses-derived access-control violations: 7.74/3.42/7.89% to 2.83/1.49/3.72%. Authorised (dynamic ALLOW) task success is unchanged: 100.00%, 56.60% and 100.00%, matching Vanilla.

**Ablations on Qwen3-8B.** Always-Gate has 0.00% leakage but 0.00% authorised-task success; a wrong policy raises long-horizon leakage to 87.23%; provenance from acquisition only leaves 42.75% leakage and random spans 23.73%; zeroing all history gives 0% leakage but public-task utility falls to 39.58%.

**Cost.** Against Harness-MU, which also reaches 0.00% long-horizon leakage, PGVR has 49.4% lower end-to-end latency (1.022x vs 2.021x of baseline) and 28.2% fewer processed tokens (0.992x vs 1.382x), at near-baseline peak GPU memory (1.001x).

### Limitations and open questions

It needs access to the KV cache, so it works only for self-hosted open-weight models, not for API models. It depends on trusted provenance and a correct policy (a wrong policy raised leakage to 87.23%). Leakage is measured on *registered*, predefined private content, so unregistered leakage is not counted. Three models, one benchmark designed by the authors.

My read: Mistral-7B's ALLOW success is 56.60%, so the utility claim is "matches baseline", not "high". Paraphrase or inference leakage through *other* sources (for example, from the user's own turn) is outside what Value gating can catch.

### How to apply

Use it when you self-host a model for a shared agent and you can attach a source ID to each history segment.

1. Store, per turn or document, the owner and the access rule.
2. At each request, compute the denied set from your authorisation system, not from the model.
3. Map denied segments to token positions and zero their cached Values in all layers before decoding.
4. Re-run the last prefix token as described.

Smallest experiment: seed a conversation with a fake secret from user A, ask as user B, and compare leakage with and without gating on a 7-8B open model. Also test an authorised request to measure utility loss.

Assessment: Try in an experiment. The mechanism is clear and cheap on open-weight stacks, but it only works with cache access and a trusted policy.

### Connections

Baselines in the paper include policy refresh, Harness-MU (which rebuilds the filtered history) and V-Steer, an instruction-hierarchy steering method that reached only 30.13% on authorised tasks and 35.24% on public tasks. PGVR differs by acting on the cache with provenance, not on the prompt or the weights.

**Connections:** idea 2 (monitor portability) is another warning that a safeguard validated in one setting should be re-tested when the setup changes; here the setup change is the user.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-11 · origin · [Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents](https://arxiv.org/abs/2612.15113) — Training-free PGVR, which zeroes cached attention Values at provenance-tagged denied positions while keeping Keys, cut historical leakage from 9.23% to 0.00% (Qwen3-8B), 31.10% to 0.30% (Mistral-7B-Instruct) and 10.27% to 0.00% (Qwen3-32B) at unchanged authorised-task success, and lowered long-horizon latency 49.4% versus history-rebuilding Harness-MU at the same 0.00% leakage.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-11: created from bulletin 2026-12-11 (#9).
