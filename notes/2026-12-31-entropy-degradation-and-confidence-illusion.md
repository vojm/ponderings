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
> 2. Could a general engine visualize and analyze arbitrary correlations between things, regardless of whether they seem related?
>
> **Framing:** *Entropy degradation and confidence illusion* — how weakening the randomness of computer-generated numbers (PRNG entropy) can trick correlation analysis into giving false confidence.

---

## Core Intuition

- Computers are deterministic machines, so normal random number generators (PRNGs — pseudo-random number generators) actually use math formulas that only *look* random.
- If a generator's randomness quality breaks down (entropy degradation)—for example, from a weak formula that repeats quickly, picking bad starting numbers (seeds), accidentally giving parallel workers related seeds, or sloppy rounding/shuffling—hidden patterns sneak into the numbers.
- When you run statistical simulations (like Monte Carlo trials or random reshuffling checks / permutation tests) on top of flawed randomness, those hidden patterns can create **fake correlations** or make results look way more certain than they really are—producing a **confidence illusion**.

---

## Watch-Outs & Risks

- **Most failures today come from misuse, not bad math:** Modern random generators (like PCG or cryptographic generators / CSPRNGs) are actually very solid on their own. Real bugs usually come from how programmers use them—reusing seeds, giving parallel threads seeds like `1, 2, 3`, or naive remainder tricks (`rand() % N` modulo bias).
- **Even *perfect* randomness creates fake patterns:** If you test enough random pairs of variables, some will look strongly correlated purely by coincidence (the multiple-testing / look-elsewhere problem). Any experiment here needs to separate *"coincidence from testing too many things"* from *"bias caused by weak randomness."*

---

## Open Questions

- If we deliberately step down randomness quality from strong to broken (modern cryptographic RNG → standard RNG → weak textbook formula → reused seeds), how fast do fake correlations and overconfident error estimates (miscalibrated p-values) blow up?
- Could we build a small visual sandbox that shows both the hidden geometric patterns inside weak generators (like classic 3D striping / hyperplanes) and how badly they skew correlation charts?
- Where do everyday ML or data pipelines quietly suffer from correlated randomness bugs (like parallel data loaders or repeated sampling)?

---

## Keywords & Leads to Look Up Later

- **Search terms:** PRNG vs. CSPRNG, entropy degradation, modulo bias, multiple-comparisons problem, p-value calibration.
- **Classic examples & test suites:** *RANDU* (famous flawed generator that lined up into 3D planes), *TestU01* / *PractRand* (stress tests for randomness).
