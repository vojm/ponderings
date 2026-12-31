---
title: "Conversation Compression, Semantic Survival, and Parameter Golf"
date: 2026-12-31
status: seed
tags:
  - context-compression
  - information-theory
  - quantization
  - agentic-memory
  - evaluation
related:
  - "[[2026-12-31-graphs-for-continuous-vlm-context]]"
---

# Conversation Compression, Semantic Survival, and Parameter Golf

## Original Questions
> **ConvoGraph / MemPalace:** Which parts of a conversation carry the meaning, how far can it be compressed, and how do you measure what survives a migration?
>
> **Parameter Golf:** How well do ideas like bits-per-byte and quantization carry over to conversation compression?

---

## Core Intuition

- Context compaction / memory migration (moving long chat state across turns, sessions, or models) is fundamentally a **lossy compression** problem—closer to rate-distortion theory than simple summarization.
- Borrowing metrics from model/text compression (like **bits-per-byte** and **quantization**) could give a more rigorous way to measure *compression ratio vs. semantic retention* rather than relying on vibes-based summary quality.
- Not all parts of a conversation have equal entropy: decisions, constraints, unresolved bugs, and entity state carry high semantic weight, whereas phrasing, dead ends, and boilerplate carry low weight.

---

## Critical Counterpoints & Risks

- **BPE tokenizer trap:** Shorter text doesn't always equal fewer tokens—unfamiliar shorthand or aggressive abbreviation can split BPE merges and *increase* token counts while degrading model reasoning.
- **Task-dependent distortion:** What "survives" depends heavily on the *future* query, which isn't known at compression time (same lossy-compression trap as in [[2026-12-31-graphs-for-continuous-vlm-context]]).
- **Measuring semantic survival is hard:** Embedding cosine similarity often misses subtle constraint loss (e.g., dropping a single `"do not"` or an edge-case requirement barely moves an embedding vector).

---

## Open Questions

- Can we define a clean **rate-distortion curve** for conversation migration: *compressed token budget* vs. *downstream task/constraint recall* across a benchmark of migrated threads?
- What is the conversation equivalent of **mixed-precision quantization** (e.g., keeping constraints/code diffs verbatim at "FP16" while quantizing older brainstorming turns to coarse "INT4" summaries)?
- Which representation compresses better *per surviving fact*—structured graph/state notes, dense bulleted invariants, or hierarchical timelines with raw-turn pointers?

---

## Leads & References

- Information-theoretic & prompt compression: LLMLingua, AutoCompressors / ICAE, dynamic patching (Byte Latent Transformer / H-Net), SuperBPE.
- Compact structured wire formats (e.g., TSV / YAML / TOON vs. verbose JSON).
- Memory & migration benchmarks: LongMemEval, LoCoMo.
