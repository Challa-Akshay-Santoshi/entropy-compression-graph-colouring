# Entropy Compression Methods in Graph Colouring

An undergraduate research project exploring the entropy compression technique and its applications to graph colouring, under the guidance of **Prof. Rogers Mathew**.

## Overview

The Lovász Local Lemma (LLL) is a fundamental probabilistic tool for establishing the existence of combinatorial structures under certain dependency conditions. However, traditional applications of the lemma do not necessarily provide an explicit algorithm for constructing these structures.

This project studies the **entropy compression technique**, which uses information-theoretic arguments to transform probabilistic existence proofs into constructive algorithms.

The study focuses on understanding the underlying principles of entropy compression, its relationship with the algorithmic Lovász Local Lemma, and its application to graph colouring problems, particularly acyclic edge colouring.

## Project Objectives

- Understand the Lovász Local Lemma and its role in probabilistic combinatorics.
- Study Moser's entropy compression argument and its information-theoretic interpretation.
- Understand how algorithmic execution histories can be encoded and reconstructed.
- Explore the application of entropy compression to graph colouring.
- Analyze the recolouring procedure and encoding arguments used to establish termination.

## Topics Studied

### 1. Lovász Local Lemma

- Bad events and dependency graphs.
- Conditions under which the probability of avoiding all bad events is positive.
- Application to the satisfiability of k-SAT formulas.
- Connection between probabilistic existence arguments and constructive algorithms.

### 2. Entropy Compression Argument

- Information-theoretic interpretation of algorithmic termination.
- Lossless encoding of random choices and execution histories.
- Comparison between the entropy of the original random string and its compressed representation.
- Reconstruction of previous algorithmic states from the encoded execution history.

### 3. Moser's Algorithm for k-SAT

- Resampling unsatisfied clauses.
- Recursive correction of neighbouring unsatisfied clauses.
- Recording the sequence of corrections in an execution log.
- Understanding how compression of the random choices establishes termination.

### 4. Application to Acyclic Edge Colouring

An acyclic edge colouring is a proper edge colouring in which no cycle is bichromatic.

The project studies an entropy-compression-based recolouring algorithm:

- Establishing orderings over graph edges and available colours.
- Assigning colours while maintaining proper edge colouring constraints.
- Detecting bichromatic cycles and uncolouring selected edges to eliminate them.
- Recording the recolouring operations using an encoded execution history.
- Encoding bichromatic cycles through their structural representation and associated edge orderings.
- Establishing reconstruction properties that allow previous algorithmic states and random choices to be recovered.

The central idea is to show that the algorithm's execution history can be represented using fewer bits than the original random choices would require. This information-theoretic argument is used to establish that the algorithm cannot continue indefinitely.

## Academic Work

**Supervisor:** Prof. Rogers Mathew

**Deliverable:** Research poster presenting the mathematical foundations of entropy compression, Moser's algorithm, and its application to acyclic edge colouring.

[View Project Poster](./entropy-compression-poster.pdf)

## Papers and References Studied

1. **The List Chromatic Number of Graphs with Small Clique Number** — Michael Molloy (2018).
   - Studied entropy compression in the context of list colouring and its connection to the Lovász Local Lemma.

2. **Acyclic Edge-Coloring Using Entropy Compression** — Louis Esperet and Aline Parreau (2013).
   - Studied the application of entropy compression to acyclic edge colouring and the associated recolouring and counting arguments.

3. **Moser's Entropy Compression Argument** — Terence Tao (2009).
   - Studied the information-theoretic intuition behind entropy compression and its relationship with constructive proofs of the Lovász Local Lemma.

4. **Acyclic Vertex-Colourings** — Jean-Sébastien Sereni and Jan Volec (2013).
   - Explored related applications of acyclic colouring and entropy compression.

## Scope and Attribution

This repository documents my academic study of entropy compression methods, the mathematical arguments explored, and the research poster prepared under the guidance of Prof. Rogers Mathew.

The referenced papers contain the original research results. This repository presents my study and understanding of their techniques and does not claim independent publication or implementation of those results.

## References

- Molloy, M. (2018). *The List Chromatic Number of Graphs with Small Clique Number*.
- Esperet, L., & Parreau, A. (2013). *Acyclic Edge-Coloring Using Entropy Compression*. European Journal of Combinatorics, 34, 1019–1027.
- Tao, T. (2009). *Moser's Entropy Compression Argument*.
- Sereni, J.-S., & Volec, J. (2013). *Acyclic Vertex-Colourings*.
