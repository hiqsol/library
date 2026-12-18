---
title: Great AI-Era Engineers Delegate Code Without Delegating Judgment
author: Mitchell Hashimoto
channel: Ryan Peterman
url: https://youtu.be/qHrXR1KYVjg?is=MSAXJ9VG32hYO58B
date: 2026-12-14 00:00
tags: ai, development, technology
---

# Great AI-Era Engineers Delegate Code Without Delegating Judgment

[article](../../articles/mitchell-hashimoto/2026-12-14-great-engineer-ai-era.md)

Mitchell Hashimoto rejects universal rules for reviewing AI-generated code. Scrutiny should follow
specification quality, verification strength, architectural role, blast radius, and recovery cost.
Not reading code must be earned by strong evidence, not granted because a frontier model wrote it.

He reads generated bindings around mature, reference-checkable behavior less closely, but reviews
foundational `libghostty` code carefully. His reported near-100% issue-finding rate is an unaudited
personal metric, not a general defect rate.

AI slop is useful for disposable prototypes that test an idea quickly. It becomes harmful when teams
mistake demo quality for production excellence. Making one outcome is easier; building an "outcome
machine" that repeatedly produces coherent, secure, maintainable products remains difficult.

Hashimoto calls current models technically senior but junior in empathy. His examples encompass
product taste: anticipating user friction, solving the general problem, remembering every platform,
understanding tradeoffs, and knowing when another cleanup pass has become purposeless churn.

His software factory treats agents like an organization. A strong model plans more than one hundred
small tasks, workers run across platform-appropriate machines, outputs enter a review inbox, and an
an adversarial agent checks accepted work. Humans still allocate attention and own the whole.

The workflow is a practitioner account, not a productivity benchmark. No public acceptance rate,
defect rate, compute cost, or controlled comparison supports one multiplier. Research results
also vary by task, experience, tool, and whether the goal is output or learning.

An Anthropic randomized study found no significant speed improvement on one unfamiliar-library task,
but the AI group scored 50% versus 67% on an immediate mastery quiz. Its small, junior-heavy sample
and non-agentic interface do not settle long-term learning or multi-agent development.

He advises learning computers, operating systems, and networks alongside agent orchestration.
Fundamentals reveal what is possible, where abstractions
leak, what evidence is missing, and which product requirements can be made confidently.

Rex's handling of remote `localhost` links shows this. Existing networking primitives
can be composed into a feature that simply works. One correction: the equivalent OpenSSH direction
for opening a remote service locally normally uses `-L`, not the interview's `-R`.

Ghostty's PTY work shows AI finding a path rather than replacing engineering. Fable found a
bottleneck; Hashimoto validated it and hand-wrote the final pipeline. Public benchmarks show
25–55% gains on three macOS workloads, not a universal 2x improvement.

The durable AI-era profile combines first-principles depth, delegation, evidence-weighted review,
product taste, empathy, organizational awareness, and accountability. Agents multiply output and the
judgment behind it. Great engineers know what to delegate without delegating responsibility.