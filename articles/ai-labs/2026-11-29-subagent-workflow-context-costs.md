---
title: Anthropic Recommends Fewer Subagents, Not No Agents
author: AI LABS
channel: AI LABS
url: https://youtu.be/c23zV72oegc?is=t86wLBv2m4y-HWw6
date: 2026-11-29 16:00
tags: ai, development, technology
---

# Anthropic Recommends Fewer Subagents, Not No Agents

[summary](../../summary/ai-labs/2026-11-29-subagent-workflow-context-costs.md)

AI LABS argues that overusing subagents wastes context, increases latency, and loses information at
handoffs. Its practical advice—start with one agent loop, isolate only self-contained work, and
measure every architecture change—is broadly aligned with Anthropic's guidance.[1][2]

The headline, “Anthropic Says You Don't Need Agents Anymore,” is not. Anthropic says subagents
remain useful for parallel work, verification, fresh context, modular permissions, and cases where
one loop measurably degrades. The source article concerns enterprise agents built on Claude
Platform and the API; the video repeatedly turns that into universal Claude Code advice.

## The source is an enterprise migration guide

Anthropic's article begins by addressing people who built an agent in Claude Platform with multiple
subagents. It draws on enterprise deployments involving production orchestrators, MCP tools, API
schemas, harness budgets, and central teams responsible for system prompts and evaluation.[2]

Anthropic reports that a single agent with progressively disclosed skills frequently outperformed
both one-prompt and subagent designs on quality, often with lower cost and latency. These are
first-party field comparisons across several enterprise deployments, not a published benchmark of
all agent systems or coding workflows.

The article gives one specific latency result: one customer found its single-agent loop roughly
twice as fast as its multi-agent harness. The video says Anthropic saw “the same thing across
several companies,” which can make the 2× result sound general. Anthropic supplies no sample size,
absolute latency, or controlled-study design for that number.

Claude Code's own guidance still recommends subagents for research-heavy work, independent tasks,
fresh-perspective review, verification, and some pipelines.[3][4] The evidence supports simplifying
an over-structured system, not eliminating custom agents.

## Shared context reduces lossy handoffs

The strongest architectural argument is about information flow. A normal subagent has its own
context and returns a compact result. That is efficient when the parent needs only the conclusion,
but harmful when the next stage depends on the details that were compressed away.

Anthropic calls repeated exchanges between specialists a “telephone game.” It recommends dividing
work by context: each subagent should receive a self-contained component that needs little from the
rest of the system and return a compact result. Good candidates include independent research paths,
components with clean interfaces, and black-box verification.[2]

Agents that chain on each other's outputs, touch the same data, or are almost always called together
are candidates to merge. A model that writes a plan and executes it in one context can revise the
plan as evidence arrives instead of receiving only summaries from separate planners and builders.

That does not make one large context automatically better. It must still manage memory, notes,
budgets, tools, and progressive disclosure. Context bloat can itself degrade performance.

## Anthropic gives conditions, not an exhaustive pass/fail test

The video presents three cases as the only subagents worth keeping. Anthropic lists these as reasons
to retain one:[2]

1. one loop shows measurable performance degradation from context bloat;
2. several independent tasks need fresh, discardable context windows in parallel; or
3. one agent struggles to select tools or receives conflicting instructions.

The same source separately recommends verification and names black-box review as a good independent
boundary. Claude Code documentation also supports fresh-perspective review. The list is a migration
heuristic, not a theorem that every other subagent is wasteful.

The video's recommendation to keep builder and reviewer separate is therefore defensible. The
reviewer needs the artifact and criteria, not the builder's full reasoning. Its value should still
be measured: independent context can reduce anchoring, but it can miss requirements that were
never carried into the review prompt.

## Normal subagents start fresh, but startup is not empty

A normal non-fork Claude Code subagent does not inherit the conversation history, previously invoked
skills, or files already read by the parent. It receives a delegation task and starts a separate
context.[4]

The video compresses this to “all it gets is a short prompt.” A custom subagent may also receive its
own system prompt, applicable `CLAUDE.md` and `AGENTS.md` instructions, a git-status snapshot,
preloaded skills, and a sibling-agent roster. A resumed subagent keeps its earlier history.

“Every agent loads CLAUDE.md” is also too absolute. Ordinary custom subagents load the applicable
hierarchy by default, but built-in Explore, Plan, and web-fetch agents skip it. Custom definitions
can set `omitClaudeMd: true`, while managed policy may still apply.[4]

This matters for cost claims. Re-reading files and instructions can duplicate work, but token use
depends on the exact startup configuration, prompt caching, model, and task. The video gives no
measurement showing that a particular subagent topology will consume an entire usage allowance.

## The fork explanation combines two different features

The video describes a “fork” as an agent that copies the whole conversation, reuses files already
read, and costs less than a fresh agent. Claude Code has two similarly named mechanisms:[4][5]

- a conversation fork inherits the system prompt, tools, model, and full message history; and
- a skill with `context: fork` starts a **fresh** subagent whose task prompt is the rendered skill.

The second does not inherit the current conversation. The documented field is `context: fork`, not
`fork_context`. A conversation fork shares filesystem state; it does not make a separate copy of the
files. Official documentation does not promise that a fork is cheaper. Copying full history has a
cost, and any saving depends on how much rediscovery a fresh agent would otherwise perform.

## Skills and tools solve different problems

Anthropic's architecture is more specific than “turn agents into skills.” It recommends:[2]

- **skills** for procedures, ordering, rules, and domain judgment;
- **tools** for actions, live data, fixed-shape results, validation, permissions, and approval
  gates;
- **knowledge bases** for reference material needed only sometimes; and
- retained subagents for work that genuinely benefits from isolation or parallelism.

Claude Code normally exposes a compact listing of available skills and loads a skill body only when
invoked. Full skill content can instead be preloaded into a custom subagent. The video's statement
that every skill adds some context is directionally correct for the listing, but it should not be
read as every full skill body loading on every turn.[5]

Anthropic also warns that tool selection tends to degrade when 30–50 definitions sit directly in the
system prompt. This is not a hard limit on total tools. Tool search can defer definitions and expose
only a relevant subset from a much larger catalog.[2][6]

## Several command names and uses are inaccurate

The video names useful maintenance features but blurs their interfaces:

- `/skill-doctor` is a real Claude Code command for skill listing cost and usage, subject to version
  and environment requirements.[5]
- The official skill-creator is a plugin. Its explicit namespaced command is
  `/skill-creator:skill-creator`, not simply `/skill-creator`.[5][7]
- The instruction audit command is `/doctor prompt-audit [path]`, not “doctor prompt audit.”[8]
- `/claude-api prompt-audit` is a separate workflow for API-project prompts, skills, and tool
  descriptions.[5]
- Anthropic associates architecture evaluation with `/claude-api build-eval` and
  `/claude-api hillclimb`; skill-creator focuses on authoring and auditing skills.[2][5]

These corrections do not invalidate the maintenance principle. Instruction files and skill catalogs
accumulate overlap, obsolete rules, and cost, so they should be audited against observed usage and
evaluations rather than expanded indefinitely.

## Permissions are stronger than prose instructions

The video correctly distinguishes guidance from enforcement. `CLAUDE.md` can ask a model not to do
something, but tool permissions are evaluated as deny, then ask, then allow. A matching deny cannot
be overridden by a narrower allow.[9]

Hooks can inspect lifecycle events and tool calls. A `PreToolUse` hook can deny, require a prompt,
or permit progression, but it does not ordinarily override matching deny or ask rules. The full
precedence has additional caveats for installed JavaScript mods and managed enterprise settings, so
“nothing else can let it through” is safer as a description of normal permission-rule precedence,
not every extension configuration.[9][10]

## Evaluation is the real decision procedure

Anthropic recommends a shared end-to-end evaluation set plus smaller tests owned with individual
skills. Ten golden examples are enough to begin, not a magic or final sample size. Teams should
cover every production agent chain and every rule the system must not break, repeat tasks, and
inspect individual cases rather than relying only on an aggregate score.[2]

In Anthropic's sample support agent, folding one subagent into another reduced latency but broke a
previously passing delivery-date process in one of two runs. The video changes “into another” to
“into the main agent” and gives the example more statistical weight than two repetitions warrant.
The right lesson is that a speed improvement can hide a task-specific regression.

Anthropic provides a free single-agent-loop migration kit that establishes baselines, audits
subagents, and scores one change at a time.[11] Its repository also warns that it is a reference
implementation, is not maintained, and has limited real-model testing. The video omits this kit
while promoting its paid guide and includes a sponsored Stape segment; neither affects the
technical claims, but both relationships should be visible when assessing its framing.

The durable principle is narrower than the headline: begin with the simplest architecture that can
work, give isolated agents clean boundaries, move reusable procedures into skills and enforceable
actions into tools, then retain or fold each subagent according to repeated end-to-end evidence.

## Sources

1. [AI LABS, “Anthropic Says You Don't Need Agents Anymore,” YouTube](https://youtu.be/c23zV72oegc)
2. Anthropic, “Building agents: When to fold subagents into your main agent loop,” 2026.
3. Anthropic, “Subagents in Claude Code.”
   [Article](https://claude.com/resources/articles/subagents-in-claude-code)
4. [Claude Code, Subagents documentation](https://code.claude.com/docs/en/sub-agents)
5. [Claude Code, Skills documentation](https://code.claude.com/docs/en/skills)
6. Claude Platform, Tool search.
   [Documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)
7. Anthropic, official skill-creator plugin.
   [Plugin repository](https://github.com/anthropics/claude-plugins-official)
8. [Claude Code, Memory documentation](https://code.claude.com/docs/en/memory)
9. [Claude Code, Permissions documentation](https://code.claude.com/docs/en/permissions)
10. [Claude Code, Hooks reference](https://code.claude.com/docs/en/hooks)
11. Anthropic, single-agent-loop migration kit.
    [Repository](https://github.com/anthropics/single-agent-loop-kit)
