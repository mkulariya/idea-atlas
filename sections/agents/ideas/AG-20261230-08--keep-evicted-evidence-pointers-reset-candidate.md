---
id: AG-20261230-08
title: Keep evicted evidence as pointers and reset candidate-specific judgments on hypothesis switch
tldr: Replacing context summaries with re-readable pointers to exact source spans and resetting candidate-scoped beliefs on hypothesis switch raises long-horizon search accuracy and evidence grounding.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [context-folding, long-horizon-agents, memory-systems, training-free, data-provenance, harness-coupling]
aliases: [TETHER, Source-Anchored Evidence Views, S-AEV, Candidate-Scoped State Updates, C-SSU, epistemic decoupling, tethering]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 5, surprise: 4}
power: 79
evidence: B
first_seen: '2026-12-30'
last_updated: '2026-12-30'
sources:
- {arxiv: '2612.44278', title: 'Don''t Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent', role: origin}
related:
- {id: AG-20261210-02, rel: variant-of}
- {id: AG-20261127-04, rel: alternative-to}
superseded_by: null
---

## Summary

Long-horizon search agents fill their context with search results and page reads, so older observations get summarized or evicted, dropping the exact qualifier or source ID that later proves decisive (evidence evaporation) and letting judgments about a rejected candidate leak into the next one (hypothesis contamination); the paper calls the gap between evidence and answers epistemic decoupling. TETHER keeps retrieved documents in an external workspace and exposes only a bounded character window around the line with the highest lexical overlap with the question and current query, registering every exposed passage as an immutable pointer, so eviction keeps the pointer and the agent can dereference it for the exact original text. It also keeps a structured verification state bound to the current candidate answer, and on a candidate switch clears candidate-specific assessments and citations while keeping reread coordinates so interrupted verification resumes. With DeepSeek-V4.1-Flash it reaches 84.54 BrowseComp-Plus accuracy and 78.40 evidence recall against 51.55 and 49.92 for Search-o1, and 64.95 MuSiQue accuracy with 68.71 support F1 against 54.64 and 21.61 for ACON, ranking first on accuracy and grounding in all six benchmark-backbone settings. Tightening the compaction watermark from 196k to 64k and 32k tokens it still leads, and at 32k it beats every full-context baseline while the gap to the no-dereference ablation widens. Use it in deep-research or multi-hop agents that already compact context: store documents externally with stable IDs and offsets, add a reread(pointer) tool, and require final answers to cite pointers. Caveats: two backbones, three QA benchmarks, accuracies consistent with small evaluated subsets, some baselines run in the authors' harness, and lexical-overlap window selection can miss paraphrased evidence.

## Detail

### Problem

Long-horizon search agents (deep research, multi-hop QA over large corpora) fill their context with search results and page reads, so they must evict or compress older observations. Two things go wrong. **Evidence evaporation:** a summary written before the agent knows what will matter drops the exact qualifier, alias or source ID that later turns out to be decisive. **Hypothesis contamination:** the agent tests candidate A, rejects it, moves to B, but its history still carries judgments about A that leak into B's evaluation. The paper calls the resulting gap between evidence and answers *epistemic decoupling*: agents answer right without support, or fail despite retrieving the right documents. In one BrowseComp-Plus example a baseline retrieves 83% of the gold evidence documents and still stops without an answer.

### Mechanism

**Context compaction.** Replacing older parts of an agent's context with shorter versions (summaries) when a token budget is reached.

**Pass-by-reference.** Storing a pointer to data instead of a copy, so the original can be read again exactly.

**Lexical scoping.** A programming-language rule where variables live only inside the block that defines them; leaving the block discards them.

**Support F1.** Overlap between the documents an agent cites and the gold supporting documents.

TETHER has two modules that run in a loop at each step $t$ under a shared request budget.

1. **Source-Anchored Evidence Views (S-AEV).** Retrieved documents go into an external workspace $W_t$. For each top-ranked document, the agent shows only a bounded character window around the line with the highest lexical overlap with the question and current query, within a token budget; this is the active view $V_t$. Every exposed passage is registered as an immutable, provenance-verified pointer in a registry $D_t$. When context fills, *reversible context projection* evicts bulky text but keeps the pointers, and the agent can dereference any pointer to get the exact original text back.
2. **Candidate-Scoped State Updates (C-SSU).** The agent keeps a structured verification state $N_t$ bound to the current candidate answer: assessments, citations (as pointers), unresolved verification gaps and planned rereads. Each proposed update is validated before merging. When the candidate changes, a **scoped reset** clears candidate-specific assessments and citations before merging new observations, but keeps validated reread coordinates so interrupted verification can resume.
3. The agent submits an answer together with supporting source spans.

### Why it works

The design separates two things that summaries mix: *what the evidence says* (kept verbatim, by reference, always recoverable) and *what the agent currently believes* (kept compact, scoped and resettable). Summaries are lossy in exactly the wrong way because relevance is only known later; pointers make eviction reversible, like virtual memory paging. Scoped resets stop stale conclusions from one hypothesis acting as evidence for another, while keeping the to-do list of checks. The ablation without pointer dereferencing loses more as the context budget tightens, which supports the first mechanism.

### Evidence

Benchmarks: BrowseComp-Plus (fixed web corpus), MuSiQue-Ans (2-4 hops) and HotpotQA fullwiki; backbones DeepSeek-V4.1-Flash and Qwen3.8-27B; seven baselines (ReAct, IRCoT, Search-o1, MemSearch-o1, ACON, ReadAgent, DR-DCI). Table 2, DeepSeek-V4.1-Flash:

| Method | BC+ Acc | BC+ evidence recall | MuSiQue Acc | MuSiQue S-F1 | HotpotQA Acc |
|---|---|---|---|---|---|
| Search-o1 | 51.55 | 49.92 | 46.39 | 13.83 | 59.80 |
| ACON | 49.48 | 48.87 | 54.64 | 21.61 | 64.32 |
| DR-DCI | 41.24 | 68.72 | 41.24 | 41.04 | 76.38 |
| TETHER | 84.54 | 78.40 | 64.95 | 68.71 | 81.41 |

On Qwen3.8-27B, BrowseComp-Plus accuracy is 64.95 versus 47.42 for the best baseline (ACON). TETHER ranks first on accuracy and grounding in all six benchmark-backbone settings, with gains of up to 32.99 points in BrowseComp-Plus accuracy and 20.35 points in MuSiQue support F1 over the strongest baselines. Tightening the compaction watermark from 196k to 64k and 32k tokens, TETHER still leads; at 32k it beats every full-context baseline on both metrics, and the gap to the no-dereference ablation widens. The authors also report zero stale-pointer leakage across candidate switches and test a tenfold larger corpus (100K to 1M documents).

### Limitations and open questions

The method is a hand-engineered scaffold; results come from two backbones and three QA-style benchmarks. BrowseComp-Plus accuracies such as 84.54 and 41.24 suggest a small evaluated subset (they are consistent with about 97 questions; my inference, not stated in what I read), so differences of a few points are a few questions. Some baselines are run in the authors' harness, and baseline numbers vary a lot between backbones (DR-DCI drops from 41.24 to 18.56), which hints at harness sensitivity. The S-AEV window selection uses lexical overlap, which can miss paraphrased evidence.

My read: the two failure modes are real and widely seen; the specific gains are probably inflated by small samples and baseline tuning, but the design pattern is sound.

### How to apply

Use this in any deep-research or long-horizon search agent that compacts context.

1. Store every fetched document in an external store; in context, keep only short windows plus stable IDs (doc ID, character offsets).
2. Give the agent a "reread(pointer)" tool that returns the exact span.
3. Keep a structured per-candidate state (claims, cited pointers, open checks). On candidate switch, clear claims and citations, keep open checks.
4. Require final answers to cite pointers, and verify them mechanically.

Cost: mostly engineering; no training. **Smallest experiment:** on 50 multi-hop questions, compare your agent with summary-based compaction against pointer-based compaction at a tight budget (for example 32k tokens), measuring accuracy and cited-evidence recall.

Assessment: Try in an experiment. A training-free scaffold pattern with large reported gains, worth testing in your harness even though the evaluation sets look small.

### Connections

Prior agents interleave reasoning and retrieval (ReAct, IRCoT, Search-o1), compress history (MemSearch-o1, ACON) or keep document stores (ReadAgent, DR-DCI). TETHER's difference is combining verbatim pointer-based recovery with candidate-scoped state and explicit reset rules, and showing that each baseline family fails in one of the two named ways (compressors lose provenance; unscoped workspaces suffer contamination).

**Connections:** Idea 1 shows that in agent *teams*, results travel without evidence; TETHER is the single-agent counterpart that keeps evidence attached to claims. The two suggest one design rule: never pass a conclusion without a dereferenceable pointer to its source. It complements memory approaches that summarize (MemGPT-style paging is the closest analogy, which the authors draw via virtual memory).

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-30 · origin · [Don't Summarize, Tether: Breaking Epistemic Decoupling in Long-Horizon Search Agent](https://arxiv.org/abs/2612.44278) — TETHER reaches 84.54 BrowseComp-Plus accuracy and 78.40 evidence recall on DeepSeek-V4.1-Flash versus 51.55/49.92 for Search-o1, plus 64.95 MuSiQue accuracy and 68.71 support F1 versus 54.64/21.61 for ACON, and still leads every full-context baseline at a 32k watermark with the gap to the no-dereference ablation widening.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-30: created from bulletin 2026-12-30 (#8).
