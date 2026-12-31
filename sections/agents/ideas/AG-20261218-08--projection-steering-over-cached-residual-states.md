---
id: AG-20261218-08
title: Projection steering over cached residual states reuses tool KV caches after context compaction
tldr: Caching tool-response residual states, subtracting the old prefix direction and steering tokens along the new prefix direction, reuses KV and recurrent states after context compaction within 1.66% of full recomputation.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [kv-cache, cost-reduction, long-horizon-agents, memory-systems]
aliases: [Reprise, projection steering, decontextualization and recontextualization, residual-stream cache reuse, position-independent caching for hybrid attention, sparse replay]
status: emerging
scores: {novelty: 4, leverage: 3, evidence: 4, generality: 3, actionability: 2, surprise: 4}
power: 68
evidence: B
first_seen: '2026-12-18'
last_updated: '2026-12-31'
sources:
- {arxiv: '2612.25827', title: Recovering Tool Caches from Mutable Contexts via Projection Steering, role: origin}
related:
- {id: AG-20261218-02, rel: combines-with}
- {id: AG-20261231-07, rel: combines-with}
superseded_by: null
---

## Summary

When an agent compacts its context, earlier history is rewritten (prefix P_o -> P_n) while identical tool outputs reappear, and 38.9-49.5% of tool calls in Codex and Pi on BrowseComp-Plus land under a changed prefix, forcing full re-prefill. Position-independent caching methods fail on hybrid full-and-linear-attention models because the recurrent states irreversibly entangle the old prefix with the tool output. Reprise caches token-indexed residual-stream hidden states and, during initial prefill, removes the old prefix's influence from tool tokens in proportion to their attention mass on that prefix, extracted for free from FlashAttention log-sum-exp values. When the tool output reappears under a new prefix, it recomputes the leading 20% of each 256- or 1,024-token chunk, measures their mean hidden-state shift, steers the remaining tokens along that shift's projection on the new prefix direction, and runs a sparse replay that writes only KV and recurrent states. Across Pi and Codex on Qwen3.5-9B and Qwen3.8-27B over 100 SWE-Bench Pro and BrowseComp-Plus tasks, accuracy stays within 1.66% of full recomputation, beating the best LinearKV selector by +4.00% (Pi) and +8.00% (Codex) on SWE-Bench Pro while cutting recontextualization latency 1.46x. Use it when you self-host open-weight hybrid models for long-horizon coding or research agents that compact context and repeated tool outputs exceed roughly 30% of prefill tokens. The main caveat is that it needs a modified inference server (vLLM), 8-32 GB of reserved GPU memory, and no code release yet, and only Qwen hybrid models were evaluated.

## Detail

### Problem

In long-horizon coding and research agents, tool outputs account for 60–80% of all prompt tokens. When periodic context compaction rewrites earlier history, identical tool responses reappear after a brand-new prefix—38.9% of tool calls in Codex and 49.5% in Pi on BrowseComp-Plus—forcing expensive full re-prefill. Existing position-independent caching (PIC) methods fail on hybrid full-and-linear-attention models (like Qwen3.5) because recurrent states irreversibly entangle the old prefix with the tool output.

### Mechanism

**Context compaction** summarizes or evicts older turns to keep an agent inside its context window, changing the token prefix $P_o \to P_n$ ahead of retained or repeated tool responses $T$. **Hybrid models** interleave full softmax attention layers (with KV caches) and linear/recurrent attention layers (with fixed-size compressed states). **RoPE (Rotary Position Embedding)** encodes token positions inside attention keys and queries.

**Reprise** operates inside vLLM on token-indexed **residual-stream hidden states** $h_t^\ell \in \mathbb{R}^d$ rather than post-projection KV or recurrent states, adapting both full and linear attention layers uniformly:
1. **Prefix direction:** Maintain an online per-layer running mean $\mu^\ell(P) = \frac{1}{|P|}\sum_{t\in P} h_t^\ell$ for the old prefix ($\mu_o^\ell$) and new prefix ($\mu_n^\ell$), and define vector projection $\Pi_\mu(x) = \frac{x^\top \mu}{\|\mu\|_2^2}\mu$.
2. **Decontextualization (during initial prefill of $P_o \| T$):** Remove the old prefix's influence from $T$'s cached hidden states proportional to each token's head-averaged attention mass $a_t^\ell \in [0, 1]$ on $P_o$:
$$\tilde{h}_t^\ell = h_t^\ell - \lambda\, a_t^\ell\, \Pi_{\mu_o^\ell}\!\left(\bar{h}_T^\ell\right),$$
where $\bar{h}_T^\ell$ is the mean hidden state of $T$ and $\lambda \in [0,1]$ controls strength. Crucially, $a_t^\ell$ is extracted as a free by-product of FlashAttention log-sum-exp values (linear-attention layers borrow $a_t^\ell$ from the nearest subsequent full-attention layer).
3. **Recontextualization (when $T$ reappears after $P_n$):** Split $T$ into chunks $T_1 \|\dots\| T_M$ of size $w$ (256 or 1,024), recompute only the leading $r = 20\%$ tokens $\Omega_j$ of each chunk under $P_n$, measure their mean shift $\delta_j^\ell = \frac{1}{|\Omega_j|}\sum_{t\in\Omega_j}(\hat{h}_t^\ell - \tilde{h}_t^\ell)$, and steer every unselected token $t \in T_j \setminus \Omega_j$ via
$$\hat{h}_t^\ell = \tilde{h}_t^\ell + \Pi_{\mu_n^\ell}(\delta_j^\ell).$$
A **sparse replay** then executes only the KV and recurrent-state write operations for unselected tokens, skipping query projections, output gates, attention outputs, and FFNs.

### Why it works

Because cached tool states already encode $P_o$, simply re-applying RoPE leaves stale cross-prefix contamination—especially in linear-attention layers where recurrent states cannot be sliced by token index. Subtracting the rank-1 projection along $\mu_o^\ell$ cleans the residual stream while preserving useful task conditioning, and steering unselected tokens with $\Pi_{\mu_n^\ell}(\delta_j^\ell)$ aligns all tokens to $P_n$ before rebuilding both KV and recurrent states.

### Evidence

Evaluated in vLLM v0.27.1 on 1x A100 80GB across two coding/research harnesses (Pi and Codex), two hybrid models (Qwen3.5-9B and Qwen3.8-27B), and 100 sampled tasks each from SWE-Bench Pro and BrowseComp-Plus (3 seeds, $r = 0.2$):
- **Accuracy vs. full recomputation:** Across Pi and Codex on both benchmarks, Reprise stays within **1.66%** mean accuracy of full recomputation (only **0.67%** and **1.33%** below full recomputation on SWE-Bench Pro with $w = 1024$, while improving Pi Pass@3 by +2%). On Qwen3.8-27B, Reprise reaches **38.33%** mean accuracy and **57%** Pass@3, surpassing full recomputation while cutting tokens per success by **8.9%**.
- **vs. SOTA cache reuse:** Outperforms LinearKV with its best selector (EPIC, CacheBlend, ProphetKV) by **+4.00%** (Pi) and **+8.00%** (Codex) on SWE-Bench Pro, and reduces agent timeout rates by up to **47.17%** (LinearKV + CacheBlend/ProphetKV raise timeouts by 17.33–17.66% on 27B).
- **Latency (200 replayed SWE-Bench Pro trajectories, tool outputs $\ge 4096$ tokens):** Log-sum-exp attention extraction cuts decontextualization latency from 251.85 ms to **45.74 ms** ($5.51\times$ faster than naive, $18.32\times$ faster than oracle). Sparse replay cuts recontextualization from 437.50 ms to **330.53 ms**, **$1.46\times$ faster** than the fastest baseline (LinearKV + EPIC).

### Limitations and open questions

Requires modifying a self-hosted inference server (vLLM) and reserving GPU memory for cached unselected residual states (8–32 GB budgets tested); commercial API users cannot apply it directly. Only Qwen hybrid models were evaluated after OLMo-Hybrid-7B and Nemotron-3-Nano-4B performed poorly even with full recomputation, and no code repository is linked yet. My read: as hybrid linear/full-attention architectures become standard for long-context open agents, residual-stream steering is a clean, mathematically grounded serving primitive.

### How to apply

If you self-host open-weight hybrid or transformer models (via vLLM/SGLang) for long-horizon coding or deep-research agents that compact context: first measure your repeated tool-response token rate after compaction (the authors saw 67.8–71.0% token-weighted tool-cache hit rates). If repeated tool outputs exceed ~30% of prefill tokens, implement Reprise's two-hook vLLM path: (1) track online prefix mean $\mu^\ell(P)$ and extract $a_t^\ell$ from FlashAttention LSE to cache decontextualized residual states for tool blocks $\ge 1024$ tokens; (2) on cache hit under a new prefix, recompute $r = 0.2$ leading tokens per $w = 1024$ chunk, steer unselected tokens via $\Pi_{\mu_n^\ell}(\delta_j^\ell)$, and run sparse replay skipping Q/FFN ops. Smallest experiment: instrument your agent's prefill logs for 100 sessions to measure what fraction of post-compaction prefill tokens are verbatim repeated tool outputs.

Assessment: Watch. Strong vLLM-level serving technique for hybrid long-horizon agents; watch for open-source code release before investing in custom kernel integration.

### Connections

Prior position-independent caching methods (EPIC, CacheBlend, ProphetKV, LinearKV) either require offline precomputation, fail to update linear-attention recurrent states, or leave unselected tokens unsteered. Reprise is the first on-the-fly residual-stream projection steering method that recovers both KV caches and recurrent states across mutable compaction prefixes.

**Connections:** Directly complements Idea 2 (Frames avoids prefix mutations at the API layer; Reprise recovers prefill cost inside a self-hosted serving stack when compaction forces prefix mutation) and contrasts with Idea 7 (which trains weights to ignore obsolete context rather than compacting and steering cached states).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-18 · origin · [Recovering Tool Caches from Mutable Contexts via Projection Steering](https://arxiv.org/abs/2612.25827) — In vLLM on two Qwen hybrid models across Pi/Codex harnesses and 100 SWE-Bench Pro and BrowseComp-Plus tasks each (3 seeds), projection steering of cached tool residual states stays within 1.66% mean accuracy of full recomputation, beats the best LinearKV selector by +4.00% (Pi) and +8.00% (Codex) on SWE-Bench Pro, and cuts decontextualization latency from 251.85 ms to 45.74 ms and recontextualization from 437.50 ms to 330.53 ms.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-31: +relation combines-with AG-20261231-07.
- 2026-12-18: created from bulletin 2026-12-18 (#8).
