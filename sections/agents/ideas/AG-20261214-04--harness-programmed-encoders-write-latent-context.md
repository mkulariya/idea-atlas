---
id: AG-20261214-04
title: Harness-programmed encoders write latent context into a frozen model instead of text summaries
tldr: A harness declares small encoders that write retrieved documents, subagent outputs or trajectories as latent vectors into a frozen reader's embeddings, residuals or KV cache, matching text context with far fewer tokens.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [context-folding, long-horizon-agents, kv-cache, harness-coupling, cost-reduction, model-composition]
aliases: [programmable latent context, activation context, AC, latent context encoder, activation_context message part]
status: emerging
scores: {novelty: 5, leverage: 4, evidence: 4, generality: 3, actionability: 3, surprise: 4}
power: 80
evidence: B
first_seen: '2026-12-14'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.15697', title: Harness/Model Co-Design at the Architectural Level via Programmable Latent Context, role: origin}
related:
- {id: PT-20261126-08, rel: alternative-to}
- {id: AG-20261127-04, rel: alternative-to}
- {id: AG-20261215-09, rel: alternative-to}
superseded_by: null
---

## Summary

An agent harness can talk to a model only through text tokens, so long trajectories get compacted into text summaries, subagents return only their final answer, and retrieval shows only a few candidates, which loses information and costs decode time for summaries. This paper adds a completions-API message part, activation_context, that names an encoder and its input and writes the result into a frozen reader in one of three modes: input embeddings, hidden residuals at selected layers, or all-layer key rows and value rows written directly into the cache. The encoder is a pretrained LM with LoRA whose summary-position states are mapped into the reader's space; it is trained first on reconstruction of general text, then with cross-entropy or a KL loss that makes reading the latent context behave like reading a reference text, plus a no-context penalty. On HotpotQA retrieval QA with a Qwen3.5-9B reader, latent contexts reach 58.0% with 1.3k tokens versus 54.4% for the same results as text with 12.1k tokens, and match text over the top 200 with about 19x fewer tokens. For compaction resume on Long Code Arena bug localization (200 tasks, cut at about 20k tokens), latent context solves 69.5% with 17.6k continuation tokens, versus 69.0% / 18.1k for the full prefix and 70.5% / 21.1k for a text summary, and computing it takes 1.09 s versus 6.16 s for a summary. In controlled HotpotQA ablations all three modes reach 68.5% against 53.0% for untuned text, but input embeddings need the reader adapted or the reconstruction phase, and hybrid recurrent-attention readers are not supported for the KV mode. Use it when a long-running agent loses information through compaction or truncated retrieval and you control inference and can train an encoder; the main caveats are custom engine support, per-workload encoder training, untested multiple compactions in one trajectory, and context that cannot be read back.

## Detail

### Problem

An agent harness (the code that wraps a model with tools, memory and subagents) talks to the model only through text tokens. That forces three lossy compressions: long trajectories are compacted into text summaries, subagents return only their final answer, and retrieval shows only the top few candidates. Information the model would have needed later is simply gone, and summarising is itself slow because the model must decode the summary token by token.

The existing answer is to post-train models to handle these channels better, but the channel stays text. This paper changes the channel.

### Mechanism

**KV cache.** For each layer a transformer stores keys $K^\ell$ and values $V^\ell$ of earlier positions; later tokens attend to them. Writing rows directly into this cache gives the model information without running those tokens through it.

**Residual stream / hidden states.** $h^\ell$ is the representation entering layer $\ell$; $h^1$ is the input embeddings.

**LoRA.** A low-rank adapter that fine-tunes a model cheaply.

**Context compression baselines.** Cartridges train a small KV cache offline for a fixed document; Attention Matching fits one in closed form.

**Compaction.** Replacing a long agent trajectory with a summary so work can resume in a fresh context.

**Interface.** The completions API gains a new message part, `activation_context`, naming an encoder and its input (a list of messages, a set of documents, a subagent's trajectory). Writes apply to the current turn and are then cached. Input Embeddings and Hidden Residuals are served through vLLM; All-Layer KVs through a custom engine.

**Three write modes** for an AC of $m$ rows (each costs $m$ KV entries per layer, like $m$ text tokens):
- *Input Embeddings:* $h^1_{ac}=A^1$ replaces token embeddings.
- *Hidden Residuals:* also $h^\ell_{ac}\mathrel{+}=A^\ell$ at selected layers.
- *All-Layer KVs:* the encoder writes $(K^\ell_{ac},V^\ell_{ac})=(A^\ell_K,A^\ell_V)$ for every layer directly, skipping prefill. This needs a pure-attention reader (hybrid models carry rows through recurrent layers that KVs cannot set).

**Encoder.** A pretrained LM with LoRA reads the input followed by $m$ summary positions; small heads map the final states there to the reader's embedding space (residual heads start at zero). For All-Layer KVs the encoder is a copy of the reader with a different LoRA.

**Training.** Reader frozen (optional reader LoRA). Losses: cross-entropy of the target $\mathcal{L}_{SFT}=-\sum_t\log p_\psi(y_t\mid x\oplus f_\phi(c))$; or distillation $\mathcal{L}_{KL}=\sum_t\mathrm{KL}(p_0(\cdot\mid x\oplus c_{ref})\,\|\,p_\psi(\cdot\mid x\oplus f_\phi(c)))$ so reading the AC behaves like reading a reference text (for example only the gold documents); plus a no-context penalty $\mathcal{R}=\sum_t\mathrm{KL}(p_0(\cdot\mid x)\|p_\psi(\cdot\mid x))$ to keep any reader adapter harmless without ACs. Two phases: a *reconstruction* phase on general text (target is the input itself; 2,000 steps on FineWeb-Edu) and then a *task* phase (4,000 steps of batch 8 in the ablation setup).

**Encoder-free ACs** for a document reused across queries: treat the written values as parameters, initialise by the closed-form Attention Matching fit and refine by gradient descent.

### Why it works

The authors' argument is that text tokens are a poor vocabulary for the harness's own data, just as they were for images before vision encoders. A dedicated encoder can pack much more information per position (it is trained to preserve exactly what the reader needs), and writing to deeper layers gives more representational power than input embeddings alone.

The ablations give mechanism-level hints: reconstruction before task training is needed for Input Embeddings and Hidden Residuals (without it they stall near 21%, close to the no-context floor), while All-Layer KVs learn the task without it (67.0%), since they write where the reader attends. With enough task data the reader can stay frozen. My read: reconstruction teaches the reader's interface to the encoder's code space, so the task phase only has to select content.

### Evidence

**Setups (authors).** Readers: Qwen3.5-9B for retrieval and compaction (encoder Qwen3.5-2B); Qwen3-4B-Instruct-2507 for training ablations. I read the multi-agent experiment only in summary.

- **Retrieval QA (HotpotQA, 1,000 test questions, BM25 top-100).** ACs 58.0% with 1.3k tokens versus 54.4% for the same results as text with 12.1k tokens; they match text over top-200 with about 19x fewer tokens.
- **Corpus compression (LongHealth, 60k-token corpus).** 79.5% (equal to the full text) after 0.5M training tokens and 81.5% after 1M; Attention Matching 75.3%; Cartridges 69% after 100M tokens.
- **Compaction resume (Long Code Arena bug localization, 200 tasks, cut at about 20k tokens, 10x compression):** solve rate 69.5% with 17.6k continuation tokens, versus 69.0% / 18.1k for the full prefix and 70.5% / 21.1k for a text summary; no context 63.0% / 32.3k. On the hardest quarter: 27.7k tokens (AC), 28.9k (full), 33.4k (summary). Computing the AC took 1.09 s versus 6.16 s for a text summary (5.6x).
- **Multi-agent synthesis (DeepMath-103K, problems where only some subagents are right):** correct run chosen on 86.6% versus 76.5-77.2% for text synthesis.
- **Ablations (controlled HotpotQA, gold docs in top-20, Qwen3-4B reader).** Full recipe: 68.5% for all three modes, versus untuned text 53.0% and text with reader LoRA 70.5%. Frozen reader trained on about 90k questions: All-Layer KVs 75.2%, Hidden Residuals 73.8%, text+LoRA 75.7%; Input Embeddings stay near 20% unless the reader is adapted (73.5%). Encoder 0.6B / 1.7B / 4B: 60.0 / 66.0 / 68.5%. Time to first token: 48 / 65 ms for the small encoders versus 81 ms for text, but 114-117 ms for a 4B encoder.

### Limitations and open questions

**Not tested.** Hybrid (recurrent-attention) readers for the KV mode, larger readers than 9B, multiple compactions in one trajectory (the compaction test limits itself to one), and tool-use settings beyond bug localization. Hyperparameters and ablations are on small dev sets (200 questions in several).

**Threats.** The reader must be fine-tuned only at the input side but the encoder needs substantial training per workload; Cartridges comparisons depend on how the baselines were configured. Hardware varied across runs (timing comparisons were on a single GPU type). Custom engine support limits adoption. Interpretability of latent context is lower than text: you cannot read what the model was shown.

**My read:** the compaction result is the most relevant to practitioners (equal solve rate, fewer rework tokens, 5.6x faster than summarising), but it is one task family and one model family.

### How to apply

**When to reach for it:** a long-running agent where compaction summaries or truncated retrieval measurably lose information, and you control inference (own vLLM or similar) and can train an encoder.

**Steps.**
1. Pick one lossy channel (compaction is the easiest).
2. Choose a pure-attention reader and an encoder 3-4x smaller; start with Hidden Residuals or Input Embeddings through vLLM.
3. Train reconstruction first, then the task phase on your own trajectories with the KL objective against the full-context reader.
4. Keep the reader frozen; check the no-context penalty to ensure no regression.
5. Compare solve rate and continuation tokens against your text summary.

**Pitfalls.** Skipping reconstruction; using Input Embeddings with a frozen reader; hybrid readers. **Cost:** an encoder training run plus engine changes.

**Smallest experiment:** a single compaction point on one benchmark with a 9B reader and 2B encoder, as in section 3.3.

Assessment: Watch. Strong idea and numbers, but it needs custom serving and per-workload encoder training; wait for open reproductions.

### Connections

Closest prior work named by the authors: multimodal encoders and structured-data encoders, context compressors such as ICAE and xRAG, Prefix-Tuning, Cartridges, Attention Matching and gist tokens, and latent multi-agent methods that pass hidden states or KVs between models. Each is a special case. The new part is framing the harness-model boundary as a programmable, API-compatible interface with several write modes, and training encoders for harness events (compaction, subagent output, retrieval).

**Connections.** Idea 2 shows the same problem (too much text, wrong parts shown) can be attacked in text by rewriting skills against a belief; this idea attacks it below the text layer. Idea 3 reminds you that form changes how well a reader uses information, so ACs would need the same reader-side evaluation. Combine with compaction in long-running coding agents like those in idea 8.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-14 · origin · [Harness/Model Co-Design at the Architectural Level via Programmable Latent Context](https://arxiv.org/abs/2612.15697) — Encoders writing latent context into a frozen Qwen3.5-9B reader matched text on HotpotQA retrieval (58.0% with 1.3k tokens vs 54.4% with 12.1k), LongHealth corpus compression (81.5% vs 75.3% Attention Matching) and compaction resume (69.5% vs 70.5% for a text summary, 1.09 s vs 6.16 s), and raised multi-agent synthesis choice to 86.6% from 76.5-77.2%.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: +relation alternative-to AG-20261215-09.
- 2026-12-14: created from bulletin 2026-12-14 (#4).
