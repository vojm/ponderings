---
title: "Entropy Degradation and Confidence Illusion"
date: 2026-12-31
status: seed
tags:
  - randomness
  - prng
  - statistics
  - correlation
  - simulation
related: []
---

# Entropy Degradation and Confidence Illusion

## Original Questions
> 1. Are computer-generated random numbers truly random?
> 2. Could a generalised engine visualise and analyse arbitrary correlations, regardless of relevance?
>
> **Framing:** *Entropy degradation and confidence illusion* — how degraded PRNG entropy can create false confidence in correlation analysis.

---

## Core Intuition

- Standard computer-generated numbers (PRNGs) are deterministic sequences designed to *look* random under statistical tests—not truly random.
- When PRNG entropy degrades (e.g., short-period LCGs, poor seeding, correlated seeds across parallel workers, biased modulo/shuffling, or state reuse), hidden structure leaks into generated data.
- In Monte Carlo simulations, permutation tests, bootstrap confidence intervals, or synthetic null distributions, that hidden structure can produce **phantom correlations** or **artificially narrow confidence intervals**—leading an analyst to feel statistically confident in an artifact of the generator.

---

## Critical Counterpoints & Risks

- **Modern PRNGs are quite good:** High-quality generators (PCG, Xoshiro256**, ChaCha20/CSPRNGs) rarely fail naive correlation tests on their own—real-world failures usually come from *misuse* (bad seeding, overlapping parallel streams, naive `rand() % N` modulo bias, or reusing seeds across folds) rather than the core math of modern PRNGs.
- **Spurious correlations already exist under perfect randomness:** Testing arbitrary correlations across many variables guarantees false positives even with true hardware randomness (multiple-comparisons / look-elsewhere effect). Any experiment needs to cleanly separate *multiple-testing illusions* from *PRNG-entropy-degradation illusions*.

---

## Open Questions

- How severely does progressively degrading a PRNG (e.g., CSPRNG → MT19937 → weak LCG → truncated/reused seed) distort false-positive rates and p-value calibration in a synthetic correlation-discovery engine?
- Can you build a small interactive visualizer that plots correlation matrices / spectral planes (like RANDU's hyperplanes) alongside p-value calibration curves as generator entropy degrades?
- Where do modern ML / data pipelines accidentally introduce subtle PRNG correlation bugs today (e.g., distributed data loaders, parallel RL rollouts, seeded bootstrapping)?

---

## Leads & References

- Classic PRNG failure modes: RANDU (hyperplane lattice defects), Marsaglia's Diehard / TestU01 (`BigCrush`), PractRand.
- Parallel RNG pitfalls: correlated streams in Monte Carlo and distributed ML dataloaders.
- Statistical baselines: Benjamini–Hochberg / Bonferroni correction vs. generator-induced p-value miscalibration.
