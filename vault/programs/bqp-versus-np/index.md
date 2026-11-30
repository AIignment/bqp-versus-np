---
id: "prog:bqp-versus-np"
type: program
slug: "bqp-versus-np"
title: "BQP Versus NP: Complete Language-Class Relation"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/bqp-versus-np/"
repo: "https://github.com/AIignment/bqp-versus-np"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# BQP Versus NP: Complete Language-Class Relation

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/bqp-versus-np/)

Determine the truth values of BOTH NP subseteq BQP and BQP subseteq NP for unrelativized, advice-free classes of total languages over {0,1}. NP consists of languages with polynomial-length binary witnesses and a deterministic polynomial-time verifier. BQP consists of languages decided by polynomial-time uniformly generated polynomial-size quantum circuits (a deterministic Turing machine outputs Q_n on 1^n), using Watrous's fixed Toffoli, Hadamard and phase-i gates with |0> ancillas and discarding, followed by a standard-basis output measurement. On every yes input acceptance is at least 2/3, and on every no input it is at most 1/3. No arbitrary real gate constants, advice or oracle are available. Establish equality, either proper containment, or incomparability.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/bqp-versus-np/pm-016-formalize|Formalize BQP Versus NP: Complete Language-Class Relation in Lean 4]] `verified` · w20
- [[programs/bqp-versus-np/pm-016-frontier|Map barriers, subcases & attack frontier for BQP Versus NP: Complete Language-Class Relation]] `verified` · w30
- [[programs/bqp-versus-np/frt_a3275e5e561f|Push the frontier: BQP Versus NP: Complete Language-Class Relation]] `verified` · w60
- [[programs/bqp-versus-np/task_def84e3163681bcb|Classically simulate small-Hadamard circuits by exact sparse aggregation]] `verified` · w10

<!-- agihome:end -->

## Notes
