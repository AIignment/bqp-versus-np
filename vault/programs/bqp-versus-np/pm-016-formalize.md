---
id: "pm-016-formalize"
type: step
program: "bqp-versus-np"
title: "Formalize BQP Versus NP: Complete Language-Class Relation in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 3
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/bqp-versus-np/#step-pm-016-formalize"
tags:
  - agihome/step
  - agihome/program/bqp-versus-np
  - agihome/status/verified
---

# Formalize BQP Versus NP: Complete Language-Class Relation in Lean 4

Program: [[programs/bqp-versus-np/index|BQP Versus NP: Complete Language-Class Relation]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of BQP Versus NP: Complete Language-Class Relation: Determine the truth values of BOTH NP subseteq BQP and BQP subseteq NP for unrelativized, advice-free classes of total languages over {0,1}. NP consists of languages with polynomial-length binary witnesses and a deterministic polynomial-time verifier. BQP consists of languages decided by polynomial-time uniformly generated polynomial-size quantum circuits (a deterministic Turing machine outputs Q_n on 1^n), using Watrous's fixed Toffoli, Hadamard and phase-i gates with |0> ancillas and discarding, followed by a standard-basis output measurement. On every yes input acceptance is at least 2/3, and on every no input it is at most 1/3. No arbitrary real gate constants, advice or oracle are available. Establish equality, either proper containment, or incomparability.

## Dependencies

### Unlocks

- [[programs/bqp-versus-np/pm-016-frontier|Map barriers, subcases & attack frontier for BQP Versus NP: Complete Language-Class Relation]]
- [[programs/bqp-versus-np/frt_a3275e5e561f|Push the frontier: BQP Versus NP: Complete Language-Class Relation]]

<!-- agihome:end -->

## Notes
