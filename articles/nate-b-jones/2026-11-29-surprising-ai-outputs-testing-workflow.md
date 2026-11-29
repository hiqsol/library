---
title: Surprising AI Outputs Are Useful Only When Humans Can Test Them
author: Nate B. Jones
channel: AI News & Strategy Daily | Nate B Jones
url: https://youtu.be/3RthLAVII2E?is=q3okL4gOAFoeYfvD
date: 2026-11-29 18:00
tags: ai, technology
---

# Surprising AI Outputs Are Useful Only When Humans Can Test Them

[summary](../../summary/nate-b-jones/2026-11-29-surprising-ai-outputs-testing-workflow.md)

When an AI proposes something unexpected, immediate acceptance and immediate rejection make the same
mistake: neither examines whether the proposal contains a useful idea. Nate B. Jones presents a
better workflow: leave room for an independent approach, locate the disagreement, test the valuable
part, and use the result to ask a sharper question.[1]

The workflow is sound, but the examples support it at different levels. Jenny Xu's multi-agent game
studio is a practitioner account from a promotional post. Jones's own automation comparison is a
single personal experiment. Matt Landreman's plasma-physics work is much stronger evidence for the
narrow claim that an expert can recognize and verify a useful result inside an imperfect model
answer. None of them establishes that surprising output is usually correct or valuable.

## Ask for an outcome without prescribing every step

Jones distinguishes between two weak delegations. An exact implementation plan leaves the model
little room to discover another approach, while “make everything better” leaves it guessing about
the objective. His alternative is to state the desired outcome, evidence, constraints, and success
criteria while withholding a preferred solution when independence matters.

That is especially useful when the human already has a habitual answer. Comparing an independent
proposal with one's own plan can reveal hidden assumptions. It does not require treating novelty as
quality: the model still needs boundaries, source access, and a way to return evidence.

The Monster Walk example makes the distinction concrete. One public review praised being able to
walk without keeping the app open and play later. Another said that the player's thumb obscured the
avatar.[2] A prompt aimed only at increasing app opens could optimize against the first user's
stated preference. A better question asks how to make the walk rewarding while preserving the
phone-in-pocket experience.

The broader lesson is to define the experience or result, not only the engagement proxy. Metrics
remain useful, but they should not silently replace the product goal.

## Xu's bot team is a first-party workflow account

The person named in the video is Jenny **Xu**, not “Jenny Shu.” Xu is Talofa Games' founder and CEO.
Talofa says it partners with Cognition, the company behind Devin; public evidence supports “works
with Cognition,” not the video's stronger wording that she works *at* Cognition.[3][4]

In a November 2026 LinkedIn post, Xu described herself as the studio's only human employee and said
she worked with about 20 AI teammates. The same post describes:[4]

- SuperPM, which ranks daily fixes from metrics, reviews, and trends;
- SuperQA, which runs real-device tests and returns video proof; and
- SuperSupport, which drafts store-review replies for Xu's approval.

These details support Jones's examples of proposing fixes from feedback, testing on physical phones,
and preserving a human approval point. They remain Xu's own operational and promotional account,
not an independent audit of staffing, quality, reliability, or business outcomes.

The video's claim that the bots sent more than 700 messages a day could not be verified in that
source. Xu instead says she once had about 700 backlog tickets and that bots reduced the backlog to
zero in about two days.[4] Without another source, the daily-message number may be a conflation and
should not be treated as established.

The workflow still illustrates an important control principle. A proposal should return in a form
that exposes the decision: what changed, what evidence motivated it, what happened in the test, and
what remains for the human to approve. A screen recording can show an avatar's position, but it
cannot by itself reveal whether a player's thumb blocks the view. The test must reproduce the human
interaction that matters.

## Disagreement can expose the real objective

Jones also recounts asking Codex and Claude Fable 5 to identify something in his business worth
automating. He preferred Codex's smoother run, but concluded that Fable found the larger problem:
ideas repeatedly appearing in different places and requiring repeated sorting.[1][5]

This is documented first-person experience, not a controlled model comparison. Jones himself notes
that one experiment cannot distinguish a durable model difference from a harness difference, a
lucky run, or some combination. The evidence supports introspection about evaluation, not a general
claim that Fable finds higher-leverage work.

The useful method is to separate two questions:

1. Which system was more pleasant to use?
2. Which result better served the stated objective?

Friction, permission requests, and presentation can affect both safety and user preference. They
should be evaluated, but not allowed to become an unnoticed substitute for task value.

## The plasma result shows expert verification, not automatic discovery

The video's strongest example concerns Matt Landreman, a University of Maryland plasma physicist.
Landreman asked GPT-6 Astra Pro for an explicit smooth, non-axisymmetric magnetic field on a solid
torus satisfying ideal magnetohydrodynamic equilibrium conditions. He also preferred a nonidentity
one-turn return map, meaning field lines would not return to the same cross-sectional point after
one toroidal circuit.[6][7]

After 20 minutes and 34 seconds, the model produced an exact family and disclosed that its return
map was the identity. Every field line closed after one circuit, so the answer missed the requested
extra property. It nevertheless gave a smooth, non-axisymmetric equilibrium with nested flux
surfaces, nonconstant pressure, and nonzero rotational transform. Landreman recognized this narrower
construction was still mathematically important and could be checked.[6]

A follow-up conversation initially reported that one attempted route had not produced a verified
solution and explained why. The published work eventually included a second family whose rotational
transform varies between surfaces, producing both closed and non-closing field lines.[6][7]

Landreman's preprint says the solutions were discovered using GPT-6 Astra Pro, which also drafted
parts of the manuscript, and that he manually confirmed every equation. His public repository
contains the conversations, symbolic and automatic-differentiation notebooks, a Mathematica
notebook, and numerical comparison files.[6][7]

That is substantial evidence of AI-assisted mathematical work, but the result has limits:

- the paper was a September 2026 preprint under consideration, not completed peer review;
- the checks are analytic, symbolic, and numerical, not a theorem-prover certification;
- exact force balance does not establish plasma stability, practical coils, particle confinement,
  reactor feasibility, or safer experiments; and
- an expert formulated the problem, noticed value in an answer that missed a preference, requested
  the harder case, and checked the equations.

The video's statement that this “ultimately leads to safer and more stable fusion experiments” goes
beyond what the paper demonstrates. The exact solutions are useful mathematical examples and
potential numerical benchmarks; their engineering consequences remain to be established.

## The 1967 history needs a priority qualification

Harold Grad's 1967 paper argued that broad classes of smooth toroidal equilibria were unlikely to
exist, and later work turned related statements into what is commonly called Grad's conjecture.[8]
The label does not refer to one universally identical formal statement.

Landreman's first model-generated family is a counterexample to a modern formulation. It was not,
however, the first 2026 work to refute the conjecture. Javier Gómez-Serrano, Siegfried Liehr, and
Antonella Taylor submitted a separate 147-page paper one day before Landreman's submission. Their
construction includes Lean-certified components. Landreman acknowledges that work and distinguishes
his contribution as explicit elementary-function families, including the sheared case.[6][9]

It is therefore fair to say that the imperfect answer contained a counterexample with independent
mathematical value. It is misleading to imply that this answer alone first overturned an uncontested
belief the field had retained unchanged since 1967.

## AlphaGo supplies an analogy, not evidence for language-model reliability

Jones frames the workflow with two verified moments from the 2016 Lee Sedol match. AlphaGo's move 37
in game two was highly unlikely under human play and became valuable as the game developed. Two
games later, Lee's move 78 helped him win game four, his only victory in AlphaGo's 4–1 match
win.[10]

The symmetry is a useful reminder that both model and human can contribute unexpected moves. Go,
however, offers fixed rules, an observable state, and a decisive outcome. Product design, business
automation, and physics research have incomplete objectives, delayed feedback, and consequences that
are harder to score. The analogy motivates investigation; it does not validate a proposal.

## A practical protocol for surprising outputs

A disciplined version of Jones's method is:

1. **State the outcome and non-negotiable constraints.** Avoid embedding the preferred method unless
   it is itself a requirement.
2. **Provide relevant evidence.** Include artifacts, feedback, measurements, and source identifiers;
   do not expect the model to infer private context.
3. **Ask for an independent proposal.** Require assumptions, cited evidence, expected benefits,
   risks, and uncertainty.
4. **Locate the disagreement.** Determine whether the conflict concerns facts, objectives,
   constraints, values, or predicted consequences.
5. **Inspect primary sources.** A fluent explanation may rest on a bad reading or fabricated detail.
6. **Build the smallest revealing test.** Use a reversible copy, explicit baseline, and an
   observation that actually measures the desired experience.
7. **Keep judgment at named control points.** Define permissions, escalation rules, approval gates,
   and the evidence needed for a human decision.
8. **Use the result to refine the next question.** Preserve what worked, describe the observed
   failure precisely, and update the hypothesis rather than merely requesting another answer.

The key principle is not to trust “alien intelligence.” It is to design work so that an unfamiliar
proposal can become inspectable evidence. Surprise expands the search space; verification determines
whether anything useful was found.

## Sources

1. Nate B. Jones, “The #1 AI Skill You Need in 2027,” YouTube, November 29, 2026.
   [Video](https://youtu.be/3RthLAVII2E?is=q3okL4gOAFoeYfvD)
2. Apple, Monster Walk customer-review feed.
   [Review feed](https://itunes.apple.com/us/rss/customerreviews/id=6742330045/json)
3. Talofa Games, “Devin for Gaming Cohort 1.”
   [Announcement](https://talofagames.com/blog/devin-for-gaming-cohort-1/)
4. Jenny Xu, SuperJenny workflow post, LinkedIn, November 17, 2026.
   [Post](https://www.linkedin.com/feed/update/urn:li:activity:7528501881103601665)
5. Nate B. Jones, “I Asked Fable and Codex What My Business Should Automate,” July 17, 2026.
   [Article](https://natesnewsletter.substack.com/p/let-ai-pick-what-to-automate)
6. Matt Landreman, “Analytic toroidal 3D MHD equilibria,” arXiv:2609.26742.
   [Preprint](https://arxiv.org/abs/2609.26742)
7. Matt Landreman, analytic 3D equilibria repository.
   [Repository](https://github.com/landreman/analytic_3d_equilibria)
8. Harold Grad, “Toroidal Containment of a Plasma,” *Physics of Fluids* 10, 1967.
   [Paper](https://doi.org/10.1063/1.1761965)
9. Javier Gómez-Serrano, Siegfried Liehr, and Antonella Taylor,
   “Counterexamples to Grad's conjecture,” arXiv:2609.24739.
   [Preprint](https://arxiv.org/abs/2609.24739)
10. Google DeepMind, AlphaGo.
    [Project page](https://deepmind.google/research/breakthroughs/alphago)
