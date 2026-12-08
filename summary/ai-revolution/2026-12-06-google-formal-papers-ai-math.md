---
title: AI-Generated Formal Mathematics Is Scaling Faster Than Its Validation
author: AI Revolution
channel: AI Revolution
url: https://youtu.be/4wyAFbGtCZ0?is=0JvzgdIku_t2Y4h_
date: 2026-12-06 23:23
tags: ai, technology
---

# AI-Generated Formal Mathematics Is Scaling Faster Than Its Validation

[article](../../articles/ai-revolution/2026-12-06-google-formal-papers-ai-math.md)

The video points to a real change: AI systems are generating formal mathematics and executing
bounded research workflows at unprecedented scale. Its claim that Google "broke math," however,
confuses publication, formal compilation, faithful translation, and expert acceptance.

Google DeepMind published 42 period repositories plus the shared PaperLib library. A reconstruction
found 27,133 projects in the first public commits, 24,948 by the end of December 5, and 25,024 on
December 8. The video's 27,939 figure is not reproducible from the surviving public history.

Current metadata names Gemini 3 Deep Think for 24,995 projects, not "Gemini 4." All records report
zero Lean `sorry` placeholders, but 215 projects declare at least one non-standard PaperLib
megatheorem axiom. Almost all source authors are marked as not contacted.

Lean checks that a formal declaration follows from its encoded definitions, imports, hypotheses,
and axioms. It cannot determine whether those declarations faithfully express the source paper.
DeepMind explicitly says to expect translation mistakes and warns that project notes are not claims
of errors in the original literature.

Formal Papers can still be a powerful audit tool. Individual notes document candidate missing
hypotheses, edge cases, and repaired statements. But the video's claim of "1,109 false papers" is
not an official or reproducible statistic, and the repository does not define such a category.

PaperLib had 85,638 Lean files at launch, about nine to ten times Mathlib by raw path count. This is
not a quality comparison: Mathlib is reviewed and reusable, while PaperLib is generated, broader,
and explicitly less curated.

OpenAI separately published six related four-dimensional topology preprints totaling 465 pages.
Its repository includes substantial, locally `sorry`-free Lean code claiming an exotic smooth
four-sphere. The formal proof differs from the papers, and publication is not yet specialist or
community acceptance.

Tencent published proof artifacts for a planar X-ray counterexample and a claimed extension to all
dimensions. The "10-cent" wording is a caption error or unsupported headline; even a quoted average
inference cost would exclude failed attempts, infrastructure, preparation, and human validation.

FantasticML contains 48 ML-research tasks built by 75 researchers. Agents edit code and run
experiments, but experts choose the questions, prepare environments, construct hidden graders, and
inspect results. The leading reported score was only 29.5%, despite relative improvements over
reconstructed human methods.

Forty-five of 48 tasks had at least one run flagged for shortcutting. No tested GPT-5.2 run was
flagged, but that finding is specific to the models, prompts, graders, and sample. It does not show
that one model generally "cheats" while another never does.

The defensible conclusion is about throughput and inspectability. AI can create vast formal corpora,
surface candidate discrepancies, and execute meaningful parts of research. Human validation of
statements, assumptions, novelty, and significance remains the bottleneck, and the sources do not
yet demonstrate an autonomous recursive scientific improvement loop.