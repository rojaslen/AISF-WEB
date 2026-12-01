---
title: "Appendix 8: HMG: Homegrown Models on Consumer Hardware"
parent: "Appendices"
nav_order: 9
---

# Appendix 8: HMG: Homegrown Models on Consumer Hardware

## Two Architectures, One Curriculum

**Author:** Leonard Rojas

**Date:** 2026-12-01

**Status:** Scaffold. Frame only; sections fill as runs complete.

**GitHub:** *Reproducibility package N/A; training data proprietary unless otherwise specified.*

---

*Screen reader users: table-heavy research data. Navigation via Regions and Headings recommended.*

{: role="main" aria-label="Abstract" }
## Abstract

*[To be written last. The question, the two architectures, the shared conditions, and the
headline measurements: what each architecture reached at each weight class, and what it cost
in wall time and energy to get there.]*

---

## 1. Background and Research Questions

*[Why build models from nothing at all, when the OLM record (Appendices 2 and 6) trains
existing ones: a model whose every training token is known, on hardware an individual can own.]*

**The question:** which architecture gives better results under these conditions, or similar
ones, on consumer-grade hardware?

*[The conditions held constant across both architectures: the same training content, the same
development environment, the same end-state deployment. What differs is the architecture.]*

*[Secondary questions as they are settled: at what weight class each architecture reaches
which capability on this content; what each costs to train and to run; what can run on a
small single-board computer.]*

## 2. Hardware and Software Environment

### 2.1 Hardware

*[The development machine, as Appendix 2, Section 2.1 records its predecessor: two consumer
GPUs, their memory and interconnect, and the display card's reserve for the desktop and
assistive technology.]*

### 2.2 Software

*[The training and evaluation stack: AIST and AISE (Appendix 7), and the shared code both
apps run on.]*

## 3. Training Content

*[The curriculum both architectures train on: its groups, its sources, the cleaning passes, the
English-only selection, and the corpus record each model carries in its weights. The arrival
of web-crawl text, and the effect of the cleaning that followed it.]*

## 4. The Two Architectures

### 4.1 Transformer (Next-Token)

*[The HMG transformer: the model AIST's Custom Model builds, its sizes on the power-of-two
schema, and the decisions that shaped it.]*

### 4.2 NCM (Next-Concept, Coarse-to-Fine)

*[Next-Concept Modeling, in brief: a tokenizer that encodes text into levels of codes from
coarse to fine, and a generator that writes one level at a time. Where it came from, credited
in References; what had to be built here that the published release did not include.]*

## 5. Training Methodology

### 5.1 The Build Format

*[The training format both architectures follow after their baselines: content order, opening
phases and cycles, evaluation cadence, best-weights selection, early stop and its threshold per
architecture.]*

### 5.2 Transformer Runs

*[How the transformer models were built, and continued by CLM and SFT.]*

### 5.3 NCM Runs

*[The by-the-book feasibility run (0.1.00, the published recipe), then the runs on the
project's own format (0.2.00 onward), what changed between them, and why.]*

## 6. Instruments

*[What reads a model built from nothing: held-out loss and reconstruction, AISE's probe and
base model reading (unprompted samples and the topical prompts), the full exam once a model
can follow instructions, and energy at every stage. What no instrument here yet measures:
coherence.]*

## 7. Experiments

### 7.1 Transformer: 32M, 64M and 128M

*[Each weight class: build, reading, AISE results, wall time and energy.]*

### 7.2 NCM: Feasibility on This Hardware

*[Tokenizer 0.1.00: can this hardware build a model of this type from scratch.]*

### 7.3 NCM: The Project's Format

*[Tokenizer 0.2.00 and its successors; generators by weight class, smallest first.]*

## 8. Cross-Architecture Summary

*[One table: architecture, weight class, training tokens, wall time, energy, size on disk,
reading and AISE results, time and energy per answer.]*

## 9. Findings

*[To be written once the runs that answer the question are complete.]*

## 10. Limitations

*[What these runs cannot show, and what was not measured.]*

## 11. Conclusions

*[The answer to Section 1's question, as far as the runs support it.]*

<nav>
<div class="chapter-nav">
  <a href="/appendices">Appendices</a>
  <a href="/#toc">Table of Contents</a>
</div>
</nav>

---

## References

*[To be completed. Anticipated: A. Vaswani et al., "Attention Is All You Need" (2017); H.
Kumbong, I. S. Khare et al., "Next-Concept Modeling: Fast, Parallel Coarse-to-Fine Text
Generation," arXiv:2610.14162 (2026), with its code release; Project Gutenberg and the other
public-domain sources of the curriculum; Common Crawl.]*

<nav>
<div class="toc-link"><a href="/#toc">Table of Contents</a></div>
</nav>
