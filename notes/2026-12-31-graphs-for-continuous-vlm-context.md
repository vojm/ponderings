---
title: "Graphs for Continuous-Frame VLM Context & Relationship Analysis"
date: 2026-12-31
status: pondering
tags:
  - vlm
  - graphs
  - video-understanding
  - computer-vision
  - memory
related:
  - "[[2026-12-31-conversation-compression-and-migration]]"
---

# Graphs for Continuous-Frame VLM Context & Relationship Analysis

## Original Question
> As agentic conversations and visual streams grow, sifting through long context reduces token and resource efficiency. What if we use an Obsidian-style vault or graph DB to store context—and more specifically, how can continuous video frames have context extracted and their relationships analyzed more efficiently with the help of graphs for vision-language models (VLMs)?

*Scope decision:* Keep the Tarot framework simple (don't force a graph vault onto it). Focus this thought specifically on **analyzing continuous video frames with VLMs**.

---

## Core Intuition

Vision models and graphs fail in opposite ways, which is why combining them makes sense:
- **VLMs** turn images into a flat list of small image tiles (patch tokens). They are great at understanding the vibe and meaning of a single moment, but bad at keeping track of the same objects over a long time, tracking who did what to whom, or holding thousands of video frames in memory at once.
- **Graphs** can't "see" subtle visual details, but they are great at keeping persistent identities, recording who interacted with what over time, and searching across long histories cheaply.

Running a heavy VLM on every video frame is way too slow and expensive. Traditional computer vision (CV) models are fast, but can't understand nuanced, contextual, or newly invented patterns. So the sweet spot is a **two-stage mix of fast CV + selective VLM reasoning**.

---

## How the Pipeline Would Work

```text
Continuous Video (e.g. 30 frames/sec)
   │
   ▼  1. Skip repetitive frames that barely changed (change-point gating)
Keyframes
   │
   ▼  2. Keep the same ID on each person/object across frames (entity tracking)
         + pull on-screen text (OCR) and speech (ASR)
Persistent Nodes
   │
   ▼  3. Record only when relationships start/stop (temporal interval edges)
         + save links back to the exact original frames (raw-frame pointers)
Timeline Graph
   │
   ▼  4. Search the graph first → send ONLY flagged raw frames to a strong VLM
Final Analysis
```

**Core rule:** Treat the graph as a **map / table of contents back to the raw video**, not a permanent replacement for the video. Every node and connection stores where to find the exact original frame and region (bounding box) so a VLM can "zoom back in" on the real pixels when needed.

---

## Watch-Outs & Risks

1. **Hidden upkeep cost:** Building and updating a graph doesn't make tokens free—it moves the work from *reading* time to *writing/indexing* time. Also, constantly reshuffling what you inject into a prompt can break the model's built-in speed/cost reuse of repeated prompt beginnings (KV prefix caching).
2. **Throwing away details too early (lossy compression):** If a fast model summarizes a frame as *"two players near a wall"* and misses a subtle symbol or gesture, the graph will never know it was there. Keeping links back to raw frames is how you fight this.
3. **VLMs blindly trusting a bad graph:** If the tracker mixes up two people or records a false connection, VLMs tend to believe the clean text graph over what is actually in the picture.
4. **Don't build what bigger models will absorb:** For simple *single-image* questions, newer VLMs already do fine without graphs. Graphs stay useful where **long time horizons, 3D worlds, or step-by-step audit trails** make stuffing raw frames into context impossible.

---

## Open Questions

- **Re-identifying things after long gaps:** If a person or object leaves the screen for two minutes and comes back from a different angle, how do we reliably reconnect it to the same graph node (re-identification)?
- **Avoiding clutter:** How do we stop the graph from filling up with thousands of useless micro-connections (*"near"*, *"next to"*) and instead group small actions into meaningful higher-level events?
- **Forgetting cleanly:** On an hours-long continuous stream, what old details can we safely summarize or delete without losing long-range cause-and-effect chains?

---

## Keywords & Papers to Look Up Later

- **Search terms:** Dynamic Video Scene Graph Generation (VidSGG), Event-Based Video Scene Graphs (EVSG), 3D Scene Graphs, Streaming Video Memory.
- **Papers / benchmarks:** *A-Mem* (NeurIPS 2025) & *FlexA-Mem* (Zettelkasten-style agent memory), *SceneGraphVLM*, *GraphThinker*, *UniGoal*, *GraphVLM*, and video benchmarks like *Action Genome*, *PVSG*, and *StreamingBench*.
