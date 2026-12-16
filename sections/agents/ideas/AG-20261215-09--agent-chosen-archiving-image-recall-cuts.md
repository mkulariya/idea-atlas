---
id: AG-20261215-09
title: Agent-chosen archiving with image recall cuts long-horizon token use
tldr: Keeping a directory and image-rendered archive in a VLM agent's context and letting it choose when to archive and recall cuts cumulative tokens while raising accuracy.
section: agents
also_in: []
subtopic: memory-context
type: method
tags: [context-folding, long-horizon-agents, memory-systems, cost-reduction, agent-rl, agent-fine-tuning, harness-coupling]
aliases: [ActiViM, active memory, optical memory archive, image recall, visual archive recall]
status: emerging
scores: {novelty: 3, leverage: 3, evidence: 4, generality: 3, actionability: 3, surprise: 3}
power: 64
evidence: B
first_seen: '2026-12-15'
last_updated: '2026-12-15'
sources:
- {arxiv: '2612.18158', title: 'ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents', role: origin}
related:
- {id: AG-20261127-04, rel: variant-of}
- {id: AG-20261210-02, rel: variant-of}
- {id: PT-20261215-07, rel: combines-with}
- {id: AG-20261214-04, rel: alternative-to}
superseded_by: null
---

## Summary

Long-horizon agents accumulate tool outputs and reasoning, and rereading the growing history on every call makes cumulative token cost grow with episode length; optical memory renders history as images a VLM reads cheaply, but earlier pipelines compress on a fixed schedule, so what is irrelevant now may matter ten steps later while only the summary remains. ActiViM keeps the task, recent steps, summaries and an archive directory (IDs, topics, covered ranges) in working context, lets the agent choose when to archive and which interval, has a compressor write the summary and directory topic, and stores the original interval as a rendered image. A recall call with an archive ID puts that image into the input again, so detail stays recoverable and costs fewer tokens than restoring text. One policy plays both agent and compressor, trained by dual-role SFT on demonstrations from a larger model and then online GRPO on complete trajectories with task success and cost. On Qwen3.5-4B and 9B across BrowseComp-Plus, NovelQA, InfiniteBench, LongMemEval-S and ALFWorld, ActiViM reports the highest accuracy on all five at both scales, and on 9B BrowseComp-Plus scores 48.00% against 28.00% for ReAct and 42.00% for ACM, using 1,209.2K cumulative tokens against 2,786.7K. Ablations on 4B show passive compression instead of agent-chosen archiving lowers accuracy by 3.20-8.66 points and raises tokens 13.6-31.6%, removing recall lowers accuracy 0.75-4.00 points, and text recall costs 39.4-53.5% more tokens than visual recall for an accuracy change of -0.60 to +1.50 points. Use it when a long-horizon agent runs on a VLM backbone where context cost dominates and tasks revisit earlier details; ablations use only 4B with no seeds or intervals reported, and the approach needs a VLM, a fixed renderer and a training pipeline with a large teacher model.

## Detail

### Problem

Long-horizon agents accumulate tool outputs and reasoning, and every later model call rereads the growing history, so cumulative token cost grows quickly with episode length. Optical memory (render history as images a vision-language model reads cheaply) reduces cost, but earlier pipelines compress on a fixed schedule: after every interaction or as text arrives. Information that is irrelevant now may matter again ten steps later; keeping it in every input costs tokens, and dropping it without a source leaves the agent with only the summary.

### Mechanism

**Optical memory.** Rendering text history into an image so that a VLM reads it with fewer tokens than the raw text.

**Archive and directory.** The span of history that is moved out of working context, plus a short directory listing archive IDs, topics and covered ranges that stays in context.

**Compressor.** The same model prompted to write a summary and directory topic for a chosen span. **Passive compression:** archive only when the context limit is reached. **Cumulative tokens:** total input plus output tokens summed over every call in the episode.

**Working context.** The agent sees the task, recent steps, summaries that replaced archived intervals, and the directory.

**Archive operation.** The agent chooses *when* to archive and *which* interval. The compressor writes a summary and a directory topic; a fixed renderer saves the original interval as an external image. The summary replaces the interval in working context.

**Recall operation.** When a later decision needs the details, the agent calls recall with an archive ID, and the image replaces the active image in the input. Visual tokens then count against every input that contains it.

**Training.** One shared policy plays both roles. Dual-role SFT first (demonstrations from a larger model: successful trajectories with tool use and compressor outputs), then online GRPO on complete trajectories with task success and cost (see idea 7 for the objective). Each token is evaluated under its original multimodal input and prefix, preserving the information available when the decision was made, even though later contexts are rewritten by archiving.

### Why it works

The authors' argument: memory decisions affect the cost of subsequent calls (archiving costs one compressor call but shortens later inputs; a recalled image adds tokens), so a good policy must pick spans and timing by task progress. Keeping source detail recoverable means a lossy summary does not become an irrecoverable choice. Recall as an image costs fewer tokens than restoring text because a page of text renders to fewer visual tokens than its text tokens.

My read: the three pieces (agent-chosen timing, recoverable archives, image recall) each address a distinct failure: wasteful schedules, irreversible loss, and expensive re-reads.

### Evidence

**Setup.** Qwen3.5-4B and 9B on BrowseComp-Plus, NovelQA, InfiniteBench, LongMemEval-S and ALFWorld; comparisons against ReAct, FIFO, LLMLingua-2, ACM, AgentOCR and MemOCR.

**Headline (authors report).** Highest accuracy on all five benchmarks at both scales, and fewer cumulative tokens than ReAct in nine of ten scale-task pairs. 9B on BrowseComp-Plus: 48.00% against 28.00% for ReAct and 42.00% for ACM's publicly released post-trained model, using 1,209.2K tokens against 2,786.7K (56.6% fewer). Gains reach InfiniteBench and LongMemEval-S, which were excluded from training. Only 9B LongMemEval-S uses slightly more tokens than ReAct.

**Training stages.** Dual-role SFT improves the harness by 1.75-8.67 points across all ten scale-task pairs; GRPO adds 1.32-10.66 points beyond SFT and cuts tokens 4.7-38.8%.

**Interface ablations (4B).**
- Passive compression instead of agent-chosen archiving: accuracy lower by 3.20-8.66 points and 13.6-31.6% more tokens on all five tasks. On BC+: 30.67% vs 39.33% accuracy, 1,934.0K vs 1,383.3K tokens.
- No recall: accuracy lower by 0.75-4.00 points on all five.
- Text recall instead of visual recall: 39.4-53.5% more tokens, accuracy change -0.60 to +1.50 points; visual recall uses 29.6-47.1% fewer FLOPs.

AgentOCR struggled with large visual-history inputs, producing incoherent responses in the authors' tests.

### Limitations and open questions

No dedicated limitations section appears in the text I read. Ablations use only the 4B model; no seeds or confidence intervals are reported in the text; the benchmark accuracies move in steps consistent with small test sets. Visual rendering depends on a fixed renderer and a VLM backbone.

My read: gains are against baselines re-implemented by the authors with their interface (each variant gets its own demonstrations), and training uses a 397B-parameter teacher for SFT data, which is not free. Whether the learned archive policy transfers to domains outside the three training tasks is only partly tested through the two held-out benchmarks.

### How to apply

**When:** you run a long-horizon agent on a VLM backbone where context cost dominates, and tasks may revisit earlier details.

**Steps:**
1. Add `archive(start, end)` and `recall(id)` actions plus a directory in context, with a fixed renderer for archived spans.
2. Start with prompting only (the paper's "harness" variant) to see whether the agent uses the tools.
3. Fine-tune on successful trajectories (both agent and compressor roles) and then run GRPO with a cost-aware objective.

**Smallest experiment:** on 100 long tasks you already have, compare (a) your current truncation or summarization, (b) agent-chosen archive with text recall, (c) with image recall; report accuracy and cumulative tokens per task. Expect most gain from agent-chosen timing and recall, per the authors' ablations.

**Pitfall:** text recall returns long passages to context and wipes out most savings.

Assessment: Watch. The ablations are coherent, but the evidence is on small models without variance, and the approach needs a VLM and a training pipeline.

### Connections

Closest prior work named by the authors: AgentOCR and MemOCR (optical memory built on prescribed schedules), ACM (a context-management baseline with a released trained model), FIFO truncation and LLMLingua-2. The step beyond them is agent control over *when and which* history to archive, an archive that remains recoverable, and training the whole loop with trajectory-level outcome and cost.

Connections: the objective side is idea 7; the memory pattern is a practical alternative to retrieval-only memory and to other harness-level context managers. Together with idea 1's finding that agents act on what the interface shows, it warns that what you hide from context changes behaviour.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-15 · origin · [ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents](https://arxiv.org/abs/2612.18158) — On Qwen3.5-4B and 9B across five benchmarks, agent-chosen archiving with image-rendered recall beat ReAct (9B BrowseComp-Plus 48.00% vs 28.00% at 1,209.2K vs 2,786.7K cumulative tokens) and passive fixed-schedule compression (4B: 39.33% vs 30.67% accuracy, 1,383.3K vs 1,934.0K tokens).

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-15: created from bulletin 2026-12-15 (#9).
