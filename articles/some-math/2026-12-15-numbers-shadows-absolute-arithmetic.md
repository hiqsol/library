---
title: Numbers Can Be Shadows, but the Absolute-Shtuka Link Is Still Speculative
author: some math.
channel: some math.
url: https://youtu.be/Y8WgOTEpIss?is=oRBTu5zUnnzpS8rE
date: 2026-12-15 02:16
tags: ai, technology
---

# Numbers Can Be Shadows, but the Absolute-Shtuka Link Is Still Speculative

[summary](../../summary/some-math/2026-12-15-numbers-shadows-absolute-arithmetic.md)

The video asks whether ordinary integers might be "shadows" of a richer mathematical object. It
uses an exact polynomial identity to show how one numerical equation can arise by specialization,
then connects the added variable to differentiation and the polynomial analogue of the abc
conjecture. Finally, it proposes absolute shtukas as a possible hidden structure behind recent
AI-assisted claims by Levent Alpöge and an unnamed collaborator.

The first two layers are valuable mathematics and pedagogy. The final connection remains
speculative. Public Lean proofs now establish all 41 announced formal statements, including an
explicit abc statement, under Lean's standard trust boundary. They do not publish an
absolute-shtuka definition or show that one such object generated the proofs.

## An equation as a specialization

The video's central example starts with

```text
1 + 8 = 9.
```

It then replaces the three numbers with polynomials:

```text
A(t) = (t - 1)^2
B(t) = 4t
C(t) = (t + 1)^2.
```

These satisfy the exact identity

```text
(t - 1)^2 + 4t = (t + 1)^2.
```

Setting `t = 2` gives `1 + 8 = 9`; setting `t = 3` gives `4 + 12 = 16`. Evaluation
at a chosen value of `t` preserves addition and multiplication. The numerical equation is therefore
a specialization, or "shadow," of a polynomial identity carrying an extra direction.

This is a sound illustration of information loss. Just as a top-down projection can hide the slope
of a ramp, evaluating a polynomial at one point hides how it varies elsewhere.

It is not a new foundation for all integers. Many polynomials evaluate to 9 at `t = 2`, so there is
no canonical curve "behind" the number 9. More strongly, any unital ring map from the integers to
another ring is fixed by the image of 1. If all integer additions and multiplications must be
preserved, the ordinary lift sends each integer to the corresponding constant.

The video's own identity `1 * 1 = 1` recovers this rigidity. A continuous function representing 1
would have to be pointwise idempotent and therefore, on a connected parameter space, constant.
Every positive integer then becomes a constant sum of copies of 1.

The polynomial construction is thus a local model for one relation, not the missing global geometry
of arithmetic.

## Why a variable helps with polynomial abc

For coprime integers satisfying `a + b = c`, the abc conjecture compares the size of `c` with the
product of the distinct primes dividing `abc`. Repeated prime powers make the numbers large without
adding new primes, so the conjecture says unusually extreme repetition is rare in a precise
asymptotic sense.

The polynomial analogue is the Mason-Stothers theorem. For pairwise coprime nonconstant
polynomials `A + B = C` over a characteristic-zero field, it bounds their maximum degree using the
distinct irreducible factors of `ABC`.

Differentiation is central because it detects repeated factors. If `(t-r)^m` divides a polynomial,
then `(t-r)^(m-1)` divides its derivative. The gcd of a polynomial and its derivative therefore
captures multiplicity. A proof combines this observation with coprimality, the relation `A+B=C`,
and degree counting.

The video describes the added variable as a "dial" that brings a slope. That is a useful intuition
for Mason-Stothers, but slope alone is not the proof. Nor does the polynomial theorem provide a way
to attach a canonical nonconstant curve to every integer.

## Pasten's actual arithmetic derivatives

The video's shadow language comes from number theorist Hector Pasten speculating in press coverage
about what Alpöge might have discovered. It is not a named Pasten conjecture and does not specify a
mathematical object or projection map.

Pasten's established work is more precise. In
[*Arithmetic derivatives through geometry of numbers*](https://arxiv.org/abs/2106.16165),
he constructs derivatives on the integers that satisfy the Leibniz rule and are additive for one
chosen equation `a+b=c`. The construction is equation-dependent rather than one globally additive
derivative of all integers.

Pasten proves that sufficiently strong bounds on such derivatives are equivalent to a version of
abc. This formalizes the analogy with function fields, but it does not independently prove abc. The
required smallness condition carries essentially the same difficulty as the conjecture.

These arithmetic derivatives are closer to a rigorous version of the video's missing-slope idea
than the animated polynomial curves. They are also deliberately more limited.

## What a shtuka is

A classical shtuka belongs to arithmetic geometry over function fields. In simplified terms, it
uses bundle or sheaf data on a curve, an identification with a Frobenius pullback away from marked
"legs," and controlled modifications at those legs.

The video's sheet with two dials, a twist, and lines where patterns may change loosely evokes a
product space, Frobenius action, and modifications. It is not a definition. Frobenius is a discrete
algebraic endomorphism, not an ordinary continuous parameter or derivative.

This distinction breaks the video's most tempting causal chain:

```text
shtuka -> dial -> slope -> polynomial abc -> integer abc.
```

No theorem supplies those arrows. Mason-Stothers uses a derivation; a shtuka packages
Frobenius-twisted geometric data. Constructing one does not automatically produce the derivative
needed by the polynomial proof.

## "Absolute shtuka" remains a research program

Alpöge announced "a plausible candidate notion of absolute shtuki." Peter Scholze later explained
that this meant what he calls a shtuka over `Spec(Z)`, a hypothetical arithmetic counterpart to the
function-field construction.

Scholze also stressed the uncertainty. He did not know the mathematical content of Alpöge's claim
or whether the announced "key definition" was a shtuka definition. For Diophantine applications,
he suggested that the more relevant object might be the Weil-like space on which such shtukas live,
with a usable notion of differentials and an arithmetic Kodaira-Spencer class.

After the Lean proofs were released, Scholze reported that Alpöge told him the definition of shtukas
was not in them. The public evidence therefore does not support saying that absolute shtukas proved
abc, the extended Riemann hypothesis, or the other announced statements.

"Absolute" is also not one settled theory. It often refers to programs seeking geometry beneath or
across `Spec(Z)`, sometimes expressed through the "field with one element," `F_1`. Several precise
frameworks exist, but no unique accepted `F_1` geometry turns the metaphor into a ready-made object.

## The video's status report became obsolete within hours

At recording time, the 41 released Lean files contained exact statements followed by `sorry`,
Lean's placeholder for a missing proof. There was no conventional paper explaining the common
method and no file defining an absolute shtuka. The video's statement that there was "no definition,
no proof, no paper" was reasonable for that snapshot.

The proof status changed on December 14. Andrew Sutherland's
[independent verification](https://math.mit.edu/~drew/alpoge-anon-claude) reports 15 projects,
100,327 modules, and 14,577,554 lines of Lean. All 41 published targets matched proved theorems,
depended only on Lean's three standard classical axioms, and passed the kernel checks that finished.

That is strong formal evidence. It is no longer accurate to call the 41 statements proofless claims.
The verifier also states the remaining boundary clearly: Lean acceptance proves the published formal
statements, while whether every custom definition expresses the intended conventional mathematics
is a separate review question.

The original statement archive is documented in
[Alpöge's 41 Lean files](https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements).
It includes abc over the rationals and number fields, extended Riemann, Artin holomorphy, effective
Mordell and Roth results, Vojta-type statements, and many corollaries. The announced absolute-shtuka
candidate has no corresponding statement file.

There is also no conventional Alpöge paper explaining the unified method behind abc and the other
40 targets. Public proof code, kernel verification, semantic auditing, human-readable explanation,
peer review, and community assimilation are distinct milestones.

## What the metaphor contributes

The shadow metaphor accurately conveys that a structure-preserving map can discard information.
The polynomial example demonstrates this concretely, and Mason-Stothers shows that a genuine
geometric direction can make an arithmetic analogue easier.

The metaphor becomes unreliable when it is treated as evidence that the integers are already known
to be projections of one deeper object. Pasten's comment was a guess. Absolute shtukas remain a
hypothetical framework. The verified Lean corpus does not reveal the announced definition or its
relationship to that framework.

The strongest conclusion is narrower and more interesting: AI-assisted formalization has produced
an extraordinary body of machine-checked results, while the conceptual explanation has not caught
up. The next mathematical task is not only to rerun the kernels, but to identify the common ideas,
connect custom definitions to standard ones, and determine whether a new arithmetic geometry
actually explains why the proofs work.