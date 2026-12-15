---
title: Numbers Can Be Shadows, but the Absolute-Shtuka Link Is Still Speculative
author: some math.
channel: some math.
url: https://youtu.be/Y8WgOTEpIss?is=oRBTu5zUnnzpS8rE
date: 2026-12-15 02:16
tags: ai, technology
---

# Numbers Can Be Shadows, but the Absolute-Shtuka Link Is Still Speculative

[article](../../articles/some-math/2026-12-15-numbers-shadows-absolute-arithmetic.md)

## Core idea

- The video asks whether integers are projections of richer geometric objects.
- Its exact model is `(t-1)^2 + 4t = (t+1)^2`, which becomes `1+8=9` at `t=2`.
- Evaluation hides variation, so a number can genuinely be a "shadow" of many polynomials.
- The lift is not canonical and cannot preserve all integer arithmetic nontrivially.
- Preserving `1*1=1` on a connected parameter space forces 1, then every integer, to be constant.

## What the extra variable buys

- The Mason-Stothers theorem is the polynomial analogue of abc.
- Differentiation detects repeated polynomial factors through the gcd with the derivative.
- Degree counting then bounds a coprime identity `A+B=C` by the distinct factors of `ABC`.
- This is more than "having a slope" and does not directly transfer to integer abc.

## Pasten and arithmetic derivatives

- Hector Pasten's "integers are a shadow" remark was speculation about Alpöge's claims.
- Pasten did rigorously define equation-dependent arithmetic derivatives on the integers.
- He proved that sufficiently small such derivatives are equivalent to a version of abc.
- That equivalence explains the function-field analogy but does not independently prove abc.

## Shtukas and the missing bridge

- Classical shtukas use Frobenius-twisted bundle data with controlled modifications on a curve.
- The video's two-dial sheet is an analogy, not a mathematical definition.
- No theorem justifies `shtuka -> slope -> polynomial abc -> integer abc`.
- An "absolute shtuka" means a hoped-for arithmetic analogue, roughly over `Spec(Z)`.
- Peter Scholze treats this as a research program, not an established completed object.
- He says Diophantine applications may depend more on the ambient Weil-like space and its
  differentials than on the shtukas themselves.
## Updated claim status

- At recording time, Alpöge's 41 Lean files contained statements with `sorry` placeholders.
- On December 14, public proof replacements for all 41 targets passed independent kernel checks.
- The corpus has about 14.6 million lines across 15 Lean projects.
- This is strong formal evidence; the targets can no longer be described as unproved statements.
- Human review must still confirm that custom definitions match their standard mathematical intent.
- The release has no absolute-shtuka definition and no conventional paper explaining one method.
- Scholze reports that Alpöge confirmed the shtuka definition is not in the Lean proofs.

## Bottom line
The polynomial-shadow example is correct and illuminates why function-field analogies matter.
The leap from that example to absolute shtukas is still speculative. The public Lean corpus changes
the status of the 41 formal claims dramatically, but it does not establish that one new geometric
object caused or explains them. Machine verification, semantic validation, conceptual explanation,
peer review, and community acceptance remain separate stages.