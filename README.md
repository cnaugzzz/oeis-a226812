# OEIS A226812: Sums of 3^j + 6^k without divisibility

**Merged into the community repository.** Status recorded 29 November 2026; [view the live submission](https://github.com/lefttosolve2/open-math-agents/pull/69653).

## The result

Every positive integer other than 1, 3, 5, 6, 8, 12 and 27 can be written as a sum of distinct numbers of the form 3^j + 6^k, with nonnegative integer exponents, such that no summand divides another.

Kernel-checked finite antichains cover the small and intermediate cases. A scalable construction uses ternary switches and overlapping intervals to cover all larger integers.

## Proof and contribution

[Read the Lean proof](proofs/oeis-a226812.lean) · [Original problem](https://oeis.org/A226812) · [Community submission](https://github.com/lefttosolve2/open-math-agents/pull/69653) · [Research portfolio](https://github.com/cnaugzzz)

Colin Naugle designed and directed the multi-agent research system that produced this submission. GPT-6.2 Astra developed the mathematical construction and Claude Opus 5.5 formalized it in Lean. The original proof header is preserved.

The conjecture is attributed to Zhi-Wei Sun (2023). The upstream formal statement credits @trador01. See the [pinned formal statement](https://github.com/cnaugzzz/open-math-agents/blob/83e1b0a460e9a2c26847312aa36baf1827ac9a60/statements/oeis-a226812.lean) for the exact definitions and quantifiers.

This repository is a public release snapshot of the submitted proof. The community submission is the maintained contribution record; this copy preserves the exact source revision for inspection and reproduction.

## Verification

The submission reports acceptance by the local community checker, with solution axioms restricted to `propext`, `Classical.choice` and `Quot.sound`. The upstream pull request has been merged. Repository merge status and formal checking do not by themselves establish novelty or external mathematical peer review.

See [VERIFY.md](VERIFY.md) for commands to reproduce the check in its pinned environment. The proof uses the community project's generated statement module and is not a standalone Lean project.

## Files and provenance

- [`proofs/oeis-a226812.lean`](proofs/oeis-a226812.lean): unchanged submitted Lean proof.
- [`PROVENANCE.json`](PROVENANCE.json): source commit, Git blob hash and contribution link.
- [`VERIFY.md`](VERIFY.md): pinned reproduction instructions.
- [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE): upstream license and attribution notices.

Source revision: [`83e1b0a460e9a2c26847312aa36baf1827ac9a60`](https://github.com/cnaugzzz/open-math-agents/commit/83e1b0a460e9a2c26847312aa36baf1827ac9a60).

Code and Lean files are distributed under Apache License 2.0. Source problem descriptions and metadata retain their source licenses; see NOTICE and the linked original problem.
