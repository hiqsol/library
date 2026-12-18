---
title: Great AI-Era Engineers Delegate Code Without Delegating Judgment
author: Mitchell Hashimoto
channel: Ryan Peterman
url: https://youtu.be/qHrXR1KYVjg?is=MSAXJ9VG32hYO58B
date: 2026-12-14 00:00
tags: ai, development, technology
---

# Great AI-Era Engineers Delegate Code Without Delegating Judgment

[summary](../../summary/mitchell-hashimoto/2026-12-14-great-engineer-ai-era.md)

Mitchell Hashimoto rejects both simple rules for AI-generated code. Reading every line can become
micromanagement, but trusting every generated line abandons engineering responsibility. The right
amount of scrutiny depends on risk, specification quality, verification, architectural role, and
recovery cost.

His broader argument is that AI moves engineering leverage upward. The scarce skill is less often
producing another line and more often deciding what to build, dividing work, constructing evidence,
reviewing at the right level, and preserving product coherence. Agents increase output; they do not
supply calibrated judgment automatically.

## Not reading code must be earned

Hashimoto still reads and writes code, but less than before. He does not apply one review policy to
an entire repository. He asks several questions first:

- Is the desired behavior specified precisely?
- Can tests, fuzzing, formal methods, or reference implementations verify it?
- Is this repetitive glue or a foundational component?
- What is the blast radius if it is wrong?
- Can the system recover cheaply after deployment?
- Is the code a disposable prototype or production infrastructure?

His example is Rex, Superlogical's terminal and multiplexer product. Rex uses Swift bindings around
`libghostty`, the reusable terminal core shared by Ghostty's native applications. Hashimoto says he
reads relatively little binding code because mature implementations provide behavioral references
and the layer can be tested against them.

He applies the opposite policy to `libghostty`. It is a low-level building block used by multiple
products, so he reviews generated changes closely and says he frequently finds logical problems.
That near-100% review hit rate is a personal report without a published sample or severity rubric.
It should not be read as a general defect rate for AI-written code.

The distinction is not between human and machine authors. It is between work surrounded by strong
evidence and work whose correctness still depends heavily on expert inspection.

## Prototypes and production need different standards

Hashimoto is comfortable with "AI slop" when it tests an idea cheaply. An experiment that once took
weeks should now be demonstrated quickly, even if its implementation will be discarded. That speed
helps teams discover whether an idea deserves investment.

The failure begins when prototype quality becomes the definition of finished quality. Functioning
software can still feel incoherent, add unnecessary configuration, ignore a platform, special-case
one bug report, or fit badly with the rest of the product.

Hashimoto argues that the industry has overvalued making things work and undervalued making them
work well. AI makes isolated feature outcomes cheaper, but it does not make an "outcome machine"
cheap: the culture, architecture, process, and organization that repeatedly produce coherent,
secure, maintainable products.

This explains his apparently contradictory position. Disposable demo slop can be useful. Demo slop
presented as excellent production software reflects failed judgment.

## Models can be technically senior and product-wise junior

Hashimoto describes frontier coding models as very senior in technical breadth but junior in
empathy. By empathy, he means more than friendliness. His examples include anticipating user
friction, recognizing downstream human costs, understanding organizational tradeoffs, and knowing
when another cleanup pass has become purposeless churn.

A model may solve the explicit task while making onboarding harder. It may repair the reported case
instead of the general problem, or support macOS and Linux while forgetting Windows. More prompting
can improve the result, but coaching consumes human time and still requires someone who can see what
is missing.

This is close to product taste: the ability to distinguish "works" from "works well" and to fit
features into a whole experience. It also supplies a stopping rule. Repeatedly asking an agent to
clean code can eventually produce rearrangement rather than improvement.

Hashimoto does not claim that models can never learn these qualities. His narrower claim is that
current systems do not exhibit them reliably enough to own the final product decision.

## The software factory is a management system

Hashimoto's agent workflow resembles an engineering organization more than a chat session. For a
large objective, a strong orchestrator first writes a detailed plan. A plan may contain more than
one hundred tasks because each task must remain small enough to understand and review.

Workers are dispatched across Mac, Windows, Linux, and FreeBSD machines according to platform and
load. Benchmarks go to quiet machines; many file-editing jobs can share another host. Results arrive
in a numbered review inbox.

When Hashimoto accepts a task, a separate adversarial-review agent examines it. Only after that pass
does the branch advance. Some low-risk work can run end to end; foundational work receives granular
inspection. Human and model review are layers, not competing ideologies.

The workflow captures several reusable practices:

1. Separate planning from execution for ambiguous work.
2. Decompose changes into atomic, reviewable units.
3. Give every worker a way to verify its output.
4. Match tasks to machines and platforms deliberately.
5. Treat bug reports as symptoms; reproduce from first principles.
6. Add an independent adversarial pass after initial acceptance.
7. Spend human attention according to risk rather than output volume.
8. Retain responsibility for the whole system.

More agents do not by themselves imply more productivity. Hashimoto publishes no acceptance rate,
defect rate, compute cost, or controlled comparison for this later factory. The workflow is a useful
practitioner account, not a measured productivity study.

## AI productivity does not have one multiplier

Hashimoto gives round-number examples in which a three-week prototype becomes a day and a six-month
implementation becomes a month. These describe his expectations, not externally established rates.
Project maturity, task selection, review, security, and quality thresholds change the result.

Current research is mixed for the same reason. An Anthropic randomized study of 52 mostly junior
Python developers found that AI users finished a learning task only two minutes faster, a difference
that was not statistically significant. They scored 50% on an immediate mastery quiz versus 67% for
the hand-coding group. Participants who used AI to build comprehension retained more than those who
mostly delegated.

The study used a small sample, one unfamiliar library, an immediate quiz, and a non-agentic coding
interface. It does not settle long-term learning or his multi-agent workflow. It does support
his concern that output speed and skill formation are separate outcomes.

METR also withdrew confidence in a current single speedup estimate. Its later experiment suffered
selection bias because enthusiastic AI users and high-uplift tasks were less likely to accept a
no-AI condition. The defensible conclusion is heterogeneity, not one universal multiplier.

## Fundamentals become steering knowledge

Hashimoto advises new engineers to learn computers, operating systems, and networks while becoming
excellent at directing agents and agent swarms. He does not defend fundamentals because humans must
continue typing every implementation detail.

First-principles knowledge lets engineers infer what a system can do, locate constraints, recognize
bad abstractions, and issue confident product requirements. Syntax becomes less important; a mental
model of the machine becomes more important.

Rex's remote `localhost` behavior illustrates this. A remote development server prints a URL. Rex
detects that the session is remote, establishes a tunnel, and opens the link in a local browser.
The underlying networking is not new; the product removes manual composition.

The interview names SSH `-R` as the analogous flag, but for a remote service opened through a local
browser the usual OpenSSH direction is local forwarding with `-L`. Rex can implement a custom
mechanism, yet the command-line analogy reverses the conventional flag.

Someone who understands terminals, SSH, sockets, and forwarding can demand "clicking this should
just work" before knowing the implementation. Agents may build the plumbing, but technical depth
makes the product direction legible.

## Ghostty shows AI finding a path, not replacing engineering

Hashimoto's performance story offers a concrete model of human-agent collaboration. Ghostty's PTY
reader was constrained by small kernel reads on macOS. An agent called Fable identified a promising
path, but produced questionable, non-idiomatic code. Hashimoto validated the observation and rewrote
the solution by hand.

The resulting pipeline lets one thread drain the PTY into larger buffers while another parses the
previous batch. Ghostty's pull request reports gains of 25–30% for ASCII, 55% for Unicode, and 45%
for DOOM-Fire-Zig on an M4 Max. It explicitly says Linux still required verification.

That evidence is narrower than the interview's recollection of roughly doubling every terminal
workload. Other parser changes achieved larger workload-dependent gains, but the published figures
do not establish a universal 2x improvement.

The important process survives the correction. An agent searched a neglected optimization space,
found a real clue, and made human investigation worthwhile. Measurement, systems knowledge, design,
and careful implementation turned the clue into production code. AI expanded exploration without
removing the engineer.

## Product taste includes choosing constraints

Ghostty works within the inherited terminal and PTY stack. Rex owns more of the remote-session stack
and can remove intermediate layers while preserving PTYs at compatibility boundaries. Hashimoto's
product strategy is to retain proven contracts where existing programs depend on them, then simplify
accidental complexity where owning the connection enables a better experience.

He applies the same human criterion to tools. He prefers Zig to Rust because he enjoys it, not due
to any technical failing in Rust. AI lowers the cost of switching languages and APIs, leaving more
room for preference.

His caveat matters: inexperienced engineers should usually choose established ecosystems. Mature
libraries, documentation, examples, and training data provide defenses that experts can partially
replace with deeper understanding. AI lowers switching cost; it does not erase ecosystem risk.

## Depth and empathy are complements

His career advice is not to replace technical specialists with politically fluent generalists.
Pure social skill can elevate leaders without substance, while pure technical skill can miss users,
organizations, and incentives. The stronger profile combines both.

In practical terms, an AI-era engineer needs:

- first-principles technical depth;
- skill in planning, delegation, and agent orchestration;
- evidence-weighted review and stopping rules;
- empathy for users and collaborators;
- product judgment and aesthetic standards;
- awareness of organizational incentives; and
- accountability for outcomes beyond generated code.

The role is becoming more managerial, but not less technical. The engineer is responsible for making
specifications, verification systems, teams, and products fit together. Agents can multiply whatever
judgment they are given. The enduring advantage is knowing where to trust them, where to inspect,
what is worth building, and when the result is actually good.