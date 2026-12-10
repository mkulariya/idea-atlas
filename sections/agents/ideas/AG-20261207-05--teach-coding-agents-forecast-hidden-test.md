---
id: AG-20261207-05
title: Teach coding agents to forecast hidden test and render results, not the next observation
tldr: Fine-tuning a coding agent to write verified forecasts of hidden test results and rendered output into its reasoning lifts resolved tasks about 7-10 points over plain agent SFT, while observation-level forecasts hurt.
section: agents
also_in: [post-training]
subtopic: coding-agents
type: method
tags: [world-models, coding-agents, agent-fine-tuning, teacher-student, verifier]
aliases: [PreVision, product-level world model, product-level forecasts]
status: emerging
scores: {novelty: 4, leverage: 4, evidence: 4, generality: 3, actionability: 4, surprise: 4}
power: 77
evidence: B
first_seen: '2026-12-07'
last_updated: '2026-12-10'
sources:
- {arxiv: '2612.04946', title: 'Predict the Product, Not the Observation: Product-Level World Models for Coding Agents', role: origin}
related:
- {id: AG-20261204-05, rel: alternative-to}
- {id: PT-20261210-01, rel: alternative-to}
- {id: PT-20261210-07, rel: alternative-to}
superseded_by: null
---

## Summary

Agent world models usually predict the next observation, but for coding agents the observation is a poor signal: an edit returns the same confirmation whether or not it fixes the bug, and on 975 decision points right after a local test run the local result contradicts the hidden official result 56% of the time. PreVision works at training time only: a teacher model, shown only the agent's view, forecasts at key decision points whether the official tests will pass and how the program will render, and a forecast is kept only if it matches the official test result and a fixed render probe. The verified forecast is written into the agent's reasoning as a first-person judgment and Qwen3.6-27B is fine-tuned with LoRA jointly on the forecast-augmented trajectories and auxiliary world-model examples at about a 30% share. On SWE-MM and SWE-rebench V2 + ScaleSWE, PreVision beats Agent-SFT by 10.4 and 7.7 points (trial) and 7.3 and 7.0 points (task), and product-level passages alone reach 57.3 / 59.9, 2.6 / 3.0 over Agent-SFT and 6.3 / 4.5 over observation-level forecasts. Observation-level forecasting falls below Agent-SFT, and WM-Mix matches PreVision as a world model but not as an agent, so the prediction target rather than forecasting itself decides whether it helps. World-model data saturates: agent ability peaks at a 20-30% share and declines from 40%, and PreVision reaches 55.9% after 784 steps and 64.6% after 2,352 steps against 43.3% for WM-Mix-Heavy at 1,612. Use it when you fine-tune coding agents and can run official tests on trajectories; the main caveats are a single base model, SFT only, one teacher family, and the need for hidden tests plus a render probe at data-building time.

## Detail

### Problem

Agent world models usually predict the next observation. For coding agents the observation is a poor signal: an edit returns the same confirmation whether or not it fixes the bug, and local tests can disagree with official ones. The authors measure this on 975 decision points directly after a local test run: the local result contradicts the hidden official result 56% of the time (469 local failures although the issue is already resolved, 77 local passes although it is not).

### Mechanism

**World model.** A model that predicts how the environment changes after an action.

**SFT.** Supervised fine-tuning on example trajectories.

**LoRA.** Low-rank adapters, a cheap way to fine-tune.

**Product-level state.** Whether the code passes the official (hidden) tests and how the rendered program behaves.

PreVision works at training time only; no module is added at inference.

1. Take successful trajectories (545 collected by a Qwen3.8-27B agent).
2. Choose key decision points: after edits, after new feedback, before stopping.
3. A teacher model, shown only the agent's view, forecasts the hidden product state. Keep a forecast only if it matches the official test result and a fixed render probe.
4. Write the verified forecast into the agent's reasoning as a first-person judgment (evidence, forecast, decision); the original action stays.
5. Fine-tune Qwen3.6-27B with LoRA (rank 64 on all linear layers, peak learning rate $2.5\times10^{-4}$, cosine decay, batch 12, context up to 100k tokens) jointly on the forecast-augmented trajectories and auxiliary world-model examples (about 30% share).

### Why it works

The forecast is grounded in verified outcomes and placed where the agent decides, so the agent learns to rely on its own prediction instead of misleading local signals. The ablations support the authors' claim that the prediction target, not forecasting itself, decides whether it helps. World-model training alone does not make a stronger agent: WM-Mix matches PreVision as a world model but not as an agent. My read: the forecasts act as a learned, verified self-critique at stopping points.

### Evidence

**Setup.** Qwen3.6-27B with LoRA; ProWM-Bench built on SWE-MM and SWE-rebench V2 + ScaleSWE. Baselines: Agent-SFT, Obs-Think (observation-level forecasts), WM-Mix (auxiliary WM data, no judgments in trajectories), external world models.

**Numbers (authors report).** PreVision beats Agent-SFT by 10.4 and 7.7 points (trial) and 7.3 and 7.0 points (task) on SWE-MM and SWE-rebench V2 + ScaleSWE (Table 1). Product-level passages alone reach 57.3 / 59.9, 2.6 / 3.0 points over Agent-SFT and 6.3 / 4.5 over Obs-Think. Obs-Think falls below Agent-SFT. WM data share: world-model ability saturates by 20%; agent ability peaks at 20-30% and declines from 40%. PreVision reaches 55.9% on SWE-rebench V2 + ScaleSWE after 784 steps and 64.6% after 2,352 steps against 43.3% after 1,612 steps for WM-Mix-Heavy. It forecasts in 10.1% / 14.2% of turns against 2.8% / 4.0% for Agent-SFT, and 96-98% of its voluntary stops are preceded by a forecast.

### Limitations and open questions

Single base model, SFT only (no RL), and training data from one teacher family. The forecasts need hidden tests and a render probe at data-building time, which not all repositories provide. Compute and variance across seeds are not visible in my extracted text.

My read: gains are large relative to Agent-SFT but baselines are the authors' own re-implementations.

### How to apply

**When:** you fine-tune coding agents and can run official tests on trajectories.

**Steps:** pick decision points, generate and filter forecasts against test results, insert them in the reasoning, mix ~20-30% WM examples.

**Pitfalls:** more than 30% WM data hurt agent ability.

**Smallest experiment:** add verified forecasts to 500 trajectories and compare resolved rate against plain SFT on the same data.

Assessment: Try in an experiment. Large reported gains with sensible ablations, but SFT-only on one model and needs hidden-test supervision.

### Connections

Closest prior work: Code World Model (CWM; the paper mixes WM data at 30% following it) and observation-level world models for agents. The difference is the target (product state) and writing verified forecasts into the reasoning.

**Connections.** Idea 7 shows an agent that says a result is corrupt and still uses it; PreVision tries to make predicted outcomes drive actions. Idea 1 and 2 concern context and cost around the same agents.

## Evidence log
<!-- Append-only. Newest first. One line per source. -->
- 2026-12-07 · origin · [Predict the Product, Not the Observation: Product-Level World Models for Coding Agents](https://arxiv.org/abs/2612.04946) — Fine-tuning a coding agent on verified product-level forecasts written into its reasoning beats Agent-SFT by 10.4 and 7.7 points (trial) and 7.3 and 7.0 points (task) on SWE-MM and SWE-rebench V2 + ScaleSWE, while observation-level forecasts fall below Agent-SFT.

## Revision history
<!-- Append-only. Newest first. -->
- 2026-12-10: +relation alternative-to PT-20261210-07.
- 2026-12-10: +relation alternative-to PT-20261210-01.
- 2026-12-07: created from bulletin 2026-12-07 (#5).
