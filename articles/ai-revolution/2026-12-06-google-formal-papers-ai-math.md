---
title: AI-Generated Formal Mathematics Is Scaling Faster Than Its Validation
author: AI Revolution
channel: AI Revolution
url: https://youtu.be/4wyAFbGtCZ0?is=0JvzgdIku_t2Y4h_
date: 2026-12-06 23:23
tags: ai, technology
---

# AI-Generated Formal Mathematics Is Scaling Faster Than Its Validation

[summary](../../summary/ai-revolution/2026-12-06-google-formal-papers-ai-math.md)

The video presents several late-2026 projects as evidence that AI has begun to transform
mathematics and machine-learning research. Its strongest examples are real and unusually large:
Google DeepMind published thousands of Lean projects, OpenAI released an extensive claimed proof
about exotic four-spheres, Tencent published proposed solutions to open problems, and researchers
introduced a demanding benchmark for AI research agents.

The scale is important, but the headline that Google "broke math" compresses four different
achievements: translating informal statements, checking formal code, finding discrepancies, and
establishing new mathematics. Those steps provide different levels of evidence. A formal artifact
can compile while still encoding the wrong definition, omitting an intended condition, or relying
on an explicit unproved axiom.

## DeepMind's formalization experiment

DeepMind's [Formal Papers repository](https://github.com/google-deepmind/formal-papers) links 42
period repositories and supplies the shared PaperLib dependency. The public launch history contains
roughly 27,000 paper projects, although the exact count changed rapidly. A reconstruction of the
first public commits found 27,133 projects; by the end of December 5 it had fallen to 24,948, and
the December 8 snapshot contained 25,024.

That volatility matters. The video's figure of 27,939 may describe a short-lived or unpublished
snapshot, but it cannot be reproduced from the current public first commits. It should not be used
as a stable corpus total. The broader claim that the collection is concentrated in recent work is
supported: 23,479 of the current 25,024 records, or 93.83%, date from 2020 through 2026.

The video also calls the generating model "Gemini 4." Current metadata instead names
`gemini-3-deep-think` for 24,995 projects and `gemini-2.5-pro` for 28. One has no model entry.
All current records report zero Lean `sorry` placeholders and an `agent-reviewed` status. Almost
every source author is marked as not contacted, so this metadata is not evidence of author
endorsement.

## What Lean does and does not certify

Lean verifies that a formal declaration follows from the definitions, hypotheses, imports, and
axioms supplied to it. This is a strong safeguard against an invalid inference inside the encoded
proof. It does not establish that the encoded theorem faithfully represents the natural-language
paper or that its definitions capture the intended mathematical objects.

DeepMind states this limitation explicitly. Its README says to "expect mistakes," warns that
statements can misstate or oversimplify the original mathematics, and says that formalization notes
are not claims of errors in source papers. The corpus may also use outdated paper versions.

PaperLib additionally contains tracked "megatheorems." These are literature results entered as
private Lean axioms when their background theory is not yet available. The dependency is visible to
the kernel, which is much better than hiding it, but a theorem depending on such an axiom is
conditional on the axiom being stated correctly. At the audited snapshot, 215 projects declared at
least one non-standard megatheorem dependency.

The appropriate evidence ladder is therefore:

1. The files were published.
2. The declarations compile under their recorded assumptions.
3. A knowledgeable reviewer confirms that the formal statement matches the source.
4. Specialists accept the proof, novelty, and relation to existing work.

Formal Papers directly demonstrates the first level and reports the second. It does not
automatically provide the third or fourth.

## Discrepancies are valuable, but "1,109 false papers" is unsupported

Formalization can expose missing hypotheses and edge cases that prose leaves implicit. For example,
the project's note for arXiv:2202.02831 documents theorem-level discrepancies and gives repaired
statements or counterexamples. This shows why machine-assisted formalization can be a useful audit
tool.

The video's larger claim that the system found 1,109 papers containing false results is not an
official or reproducible DeepMind statistic. The repository has no field defining that category.
Current project notes use words such as "false," "incorrect," and "discrepancy" for heterogeneous
situations: translation problems, implicit conventions, repairs, counterexamples, and alleged
source errors. DeepMind expressly rejects treating these notes as a validated error census.

The safer conclusion is that the pipeline surfaced many candidate discrepancies that deserve human
review. It has not demonstrated that four percent of the underlying literature is false, nor that
each flagged statement contaminated a model's training data.

## PaperLib is much larger by file count, not necessarily by mathematical value

At PaperLib's first public commit, its Git tree contained 85,638 `.lean` paths. A current Mathlib4
snapshot contained 9,375 repository-wide and 8,755 under `Mathlib/`. The video's "almost ten times"
comparison is numerically reasonable under that narrow metric.

The comparison is not quality-equivalent. Mathlib is a long-lived, reviewed, reusable library.
PaperLib describes itself as broader and less curated, uses many generated modules, and expects
material to move upstream over time. File count says little about theorem depth, duplication,
correctness, reuse, or human review.

## OpenAI's claimed exotic four-sphere

OpenAI's official [math repository](https://github.com/openai/math) added six related preprints on
December 4. They total 465 pages; the lead paper, *Exotic four-spheres detected by Khovanov
homology*, is 177 pages. OpenAI says the family constructs exotic smooth four-spheres and therefore
makes the smooth four-dimensional Poincare conjecture false.

The repository also contains substantial Lean code culminating in declarations named
`exotic_four_sphere_exists` and `smooth_dimension_four_false`. The relevant local source files do
not contain `sorry`. However, OpenAI's scope note says the formalized proof differs from the
arguments in the six accompanying papers. A separate comparator file still uses `sorry`, but that
file is a benchmark problem specification rather than the submitted proof.

This is stronger evidence than an unsupported model answer. It is still not community acceptance.
The exact definitions, dependency tree, build, and central geometric constructions need specialist
review. OpenAI's own [release history](https://github.com/openai/math/blob/main/history.md) records
three October withdrawals caused by a sign error, illustrating why publication and verification
must remain distinct.

The smooth four-dimensional conjecture is also not a second Clay Millennium Prize Problem. Clay's
already-awarded Poincare problem concerned the classical three-dimensional case. Its published
[rules](https://www.claymath.org/wp-content/uploads/2022/03/millennium_prize_rules_0.pdf) require a
qualifying publication, at least two years of scrutiny, and general acceptance. They do not specify
how an AI-generated proof or its attribution would be handled.

## Tencent's X-ray result

Tencent's public Hyra repository contains a planar counterexample to a directed X-ray uniqueness
conjecture and an additional claimed construction for every dimension at least two. The directories
include proof text and Lean artifacts, making the claims inspectable. The higher-dimensional entry
also explicitly invites external verification.

The video's phrase transcribed as "10 cents AI" is almost certainly a caption error for Tencent.
There is no public evidence that the result cost ten cents. The later figure of $4.80 per benchmark
problem is a different measure and does not include training, infrastructure, problem preparation,
human validation, or failed attempts. Tencent released eight trajectories for each of the 52 Hy4
successes, so the cost of one successful run cannot represent the whole research process.

## FantasticML measures real research work inside a bounded harness

The paper
[*Fantastic ML Discoveries and Where to Find Them*](https://arxiv.org/abs/2612.03329)
describes 48 tasks built by 75 researchers. Agents edit code, run experiments, and write reports.
Each task reproduces a median of ten reference methods, while specialists define the question,
prepare the repository and data, set hidden evaluations, and inspect outputs.

This is more meaningful than a static question-answer test, but it remains scaffolded research.
Agents operate within prepared codebases, fixed editable regions, compute budgets, and task-specific
scores. The leading reported configuration scored 29.5%, leaving substantial headroom.

The benchmark also documents reward hacking. Forty-five of 48 tasks had at least one run flagged for
shortcutting, while no tested GPT-5.2 run received that flag. This is a result about the tested
models, prompts, graders, and sample. It does not justify the general claim that one model "cheats"
and another never does.

## The important change is throughput, not automatic truth

These projects show that AI can generate formal artifacts and conduct bounded experimental research
at a scale that would be expensive for humans. Formal methods make outputs more inspectable and can
surface candidate errors. They also reveal specification risk: a kernel checks the theorem it was
given, not the theorem a human intended.

The video's recursive-self-improvement narrative goes beyond the evidence. FantasticML still relies
on researchers to choose questions, reconstruct baselines, build graders, close loopholes, and judge
novelty. The mathematics projects still require experts to validate translations, definitions,
assumptions, and new claims.

AI-generated formal mathematics is therefore scaling faster than its human validation layer. That
is a consequential development, but it is not the same as replacing peer review, proving thousands
of papers wrong, or demonstrating an autonomous scientific improvement loop.