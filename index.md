---
layout: default
title: Jianjian Huang
---

I am a first-year Ph.D. student in the Kahlert School of Computing at the University of Utah, advised by [Prof. P. Sadayappan](https://users.cs.utah.edu/~saday/). I work on compilers for sparse tensor computations. My current focus is predicting the size and cost of sparse tensor contractions, so that a compiler can choose a good contraction order before materializing intermediate results. The target applications are quantum chemistry methods such as DLPNO coupled cluster. I received a B.S. in Computer Science and Applied Mathematics from the University of Utah in May 2026.

**Email:** [jianjian.huang@utah.edu](mailto:jianjian.huang@utah.edu)<br>
**GitHub:** [jianjianh1](https://github.com/jianjianh1)<br>
**CV:** [PDF](cv.pdf)

## Research projects

### Composable density estimation for sparse tensor contraction planning

My undergraduate thesis defined a summary-in, summary-out contract for estimators that predict the nonzero count and multiplication count of sparse tensor contraction chains. It proved, with a Lean 4 check, that no single summary family can bound both quantities. It then evaluated six estimators on 45 DLPNO residual equations from quantum chemistry; the hybrid estimator reached a median nonzero-count ratio of 1.000.

### Generated CCSD residuals with SeQuant and TiledArray

I reproduced MPQC's closed-shell CSV-CCSD residual evaluation with code that SeQuant generates for TiledArray, and validated it against an instrumented MPQC build.

### GPU code generation in Finch

I extended Finch, a Julia DSL for finite element and finite volume methods, to generate GPU code for boundary conditions and post-step functions. On a Boltzmann transport simulation, moving boundary conditions to the GPU gave a 1.5&times; speedup, and moving post-step functions gave another 2&times;.

### Performance modeling of sparse tensor contraction

I modeled loop-order and memory-access costs of FaSTCC, a hashing-based sparse tensor contraction algorithm. I also benchmarked the Galley and CoNST sparse tensor compilers and GPU SpGEMM implementations, including cuSPARSE.

## Publications

No publications yet.

<!-- Template for future entries:
- **Paper title.** Author One, **Jianjian Huang**, Author Three. *Venue Year.* [PDF](papers/file.pdf)
-->

## Education

- Ph.D. in Computing, University of Utah, 2026 to present
- B.S. in Computer Science and Applied Mathematics, University of Utah, 2026

## Teaching

- Teaching Assistant, Introduction to Computer Graphics, University of Utah, Fall 2024
- Learning Assistant, Intermediate Algebra, University of Utah, Spring 2024

<small>Last updated December 2026.</small>
