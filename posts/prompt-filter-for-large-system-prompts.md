---
title: "When the system prompt gets too big, part 1: a prompt filter for ReAct agents"
description: Why large system prompts make agents worse, why skills don't scale as the fix, and the design of a prompt filter I'm about to benchmark with a System One model against embeddings.
date: 2026-12-18
tags: [agentic-systems, building-with-llms, context-engineering]
draft: true
---

Every agent I've worked on has the same life story. It starts with a tidy system prompt: a role, a few rules, the output format. Then production happens. A customer finds an edge case, so a rule gets added. Legal wants a policy in. Someone adds three worked examples because the agent kept getting refunds wrong. Six months later, the system prompt is 25,000 tokens of rules, policies, procedures and examples, and the agent follows them *less* reliably than when it was short.

The usual answer is "move it into skills". I don't think that scales either, and this post explains why.

What I want instead is a **prompt filter**: a component that sits in the ReAct loop and decides, before each model call, which parts of a large system prompt actually apply right now. Only those go to the model.

This is part 1 of 2. It covers the problem, the research, skills versus a filter, and the design. In part 2 I'll benchmark two ways of making the selection, embedding similarity and a System One decision model, against sending the whole prompt and against skills.

## The problem: everything, every step

A ReAct agent ([Yao et al., 2022](https://arxiv.org/abs/2210.03629)) calls the model once per step, and every call carries the full system prompt:

```
[ role | 140 rules | 30 policies | 12 procedures | 25 examples | output format ]   ← every step
+ conversation and steps so far
+ step n: thought → (model call) → next action
```

At any given step, maybe five of those rules matter. The agent processing a refund needs the refund policy, the identity check and the output format. It doesn't need the baggage rules, the loyalty tiers or the twelve examples about rebooking. But it gets all of them on every step, and it has to work out for itself which ones apply.

## Why a bigger system prompt makes the agent worse

It's tempting to think a long-context model just ignores what it doesn't need. The research says otherwise:

- **More instructions, lower compliance.** IFScale tested 20 models with up to 500 simultaneous instructions. Even the best reached only about 68% accuracy at 500, and models showed a bias toward earlier instructions ([Jaroslawicz et al., 2025](https://arxiv.org/abs/2507.11538)). ManyIFEval found the same "curse of instructions": the chance of satisfying *all* instructions drops quickly as their number grows ([Harada et al., 2025](https://arxiv.org/abs/2509.21051)).
- **Perfect compliance disappears early.** In a controlled study varying rule count from 10 to 160, the rate of fully compliant responses fell to zero by 80 rules for every model, format and placement tested ([Prompt Design at Scale, 2026](https://arxiv.org/abs/2607.19257)).
- **Position matters.** Models use information at the start and end of a long prompt better than in the middle ([Liu et al., 2023](https://arxiv.org/abs/2307.03172)). In a 25K-token system prompt, most rules live in the middle.
- **Irrelevant text distracts.** Unrelated material lowers accuracy even when the right answer is still in the prompt ([Shi et al., 2023](https://arxiv.org/abs/2302.00093)), and performance gets less reliable as input grows ([Context Rot, Chroma, 2025](https://research.trychroma.com/context-rot)).
- **Static prompts contradict themselves.** A big system prompt written for every situation will contain rules that don't fit, or even conflict with, the current one ([ITR, 2026](https://arxiv.org/abs/2602.17046)).

And you pay for all of it on every step. Prompt caching softens the price, but not the accuracy.

## Isn't this what skills are for?

[Agent Skills](https://agentskills.io/) are the most common answer to "my system prompt is too big". You package instructions as folders with a short name and description. Only those descriptions sit in context from the start, and the agent loads a skill's full body when it decides the skill is relevant ([Anthropic](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)). It's a good design for some things. As a general way to handle a large system prompt, it has four problems.

### 1. Loading is the model's decision, so it's non-deterministic

Whether a skill loads is decided by the model reading descriptions, not by your code.

- **The same input can load different skills.** When skills have similar descriptions, they start triggering interchangeably, and behaviour varies between runs of the same input ([O'Reilly, 2026](https://www.oreilly.com/radar/agent-skills-work-but-the-research-shows-most-teams-are-building-them-wrong/)).
- **It depends heavily on the model.** In one auditing study, with the same harness and the same 83 skills exposed, one model triggered skills in all 40 audits and another in none. At most 27 of the 83 skills were ever used ([2026](https://arxiv.org/abs/2609.29454)).
- **It's hard to test or audit.** There's no threshold to tune and no single place in your code where the decision happens.

For a rule like "never refund more than $500 without a supervisor", "the model usually remembers to load it" isn't good enough.

### 2. The agent can't load a rule it doesn't know applies

Skills are *pulled* by the agent. That works when the agent knows what it's missing ("I need to make a PDF, let me load the PDF skill"). It fails for conditional rules, whose whole point is that the agent wouldn't think of them unprompted. "Basic economy fares can't be changed" only helps if it's in front of the agent at the moment a tool result shows the booking is basic economy. The agent has no reason to go looking for it.

### 3. More skills means more context, and worse choices

- **The catalogue grows with every skill.** Each skill's name and description costs about 50–100 tokens and is in context from the start ([Agent Skills spec](https://agentskills.io/)). Turn a 200-rule system prompt into 200 skills and you've spent 10,000–20,000 tokens just advertising them, on every step.
- **Choosing gets harder as the list grows.** For tools, which work the same way, Anthropic's docs say selection accuracy degrades past 30–50 tools ([Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)).
- **Even unused skills change behaviour.** Descriptions in context shift what the agent does when no skill is ever invoked. *The Regression Tax* calls this "skill description osmosis", and found that regressions caused by skills offset 59% of their gains ([Tank and Nama, 2026](https://arxiv.org/abs/2607.22520)).

### 4. Loaded skills stay loaded

Once a skill body is in the history, it's carried forward on every later step, whether it still applies or not. Load five skills over a long task and you've rebuilt the large system prompt, one piece at a time. In one empirical study, 43 of 46 context-overhead failures came from skill bodies ([Agent Skills Can Be Harmful, 2026](https://arxiv.org/abs/2608.11888)).

Together, this is why skills don't scale as a way to manage a large system prompt. The more you add, the more context you spend advertising them, the less reliably the right one loads, and the more they pile up once loaded.

### When to use skills and when to use a prompt filter

| | Skills | Prompt filter |
|---|---|---|
| **How content arrives** | Pulled: the agent decides to load it | Pushed: your code selects it before each call |
| **Who decides** | The agent model, by reading descriptions | Code, at a fixed point, with thresholds you set |
| **Behaviour** | Varies by model, phrasing and run | Repeatable and logged: you can see why a rule was or wasn't included |
| **Granularity** | A whole bundle | A single rule, policy, procedure or example |
| **Cost of unused content** | A description per skill, on every step | Zero |
| **Once loaded** | Stays for the rest of the task | Re-selected every step; drops out when it stops applying |
| **Best for** | A modest number of self-contained capabilities, often with scripts or files, that the agent knows when to reach for ("build a spreadsheet", "run the release checklist") | Large sets of rules, policies, procedures and examples that must apply *when the situation matches*, not when the agent remembers to look |
| **Avoid when** | You have dozens of overlapping skills, or rules that must be followed every time | Your system prompt is small enough to follow reliably as it is |

They also combine well. When a skill catalogue itself gets too long, a filter can choose which skill descriptions to show at each step, the same way tool search does for tools.

## What the filter has to get right

Selecting parts of a system prompt isn't new. [ITR](https://arxiv.org/abs/2602.17046) retrieves system-prompt fragments and tools per step, and reports large token and cost savings on its own benchmark. [Signals and Queries](https://arxiv.org/abs/2610.29326) trains small per-policy classifiers to decide which policies to load each turn. Choosing few-shot examples by similarity to the input goes back to [Liu et al., 2021](https://arxiv.org/abs/2101.06804). From that work and from running agents, I want six things:

1. **Missing a rule is worse than including an extra one.** Selection has to favour recall for rules and policies, and can be stricter for examples and reference material.
2. **Some things are never optional.** Identity, safety rules and the output format are always in.
3. **Select on the situation, not just the user's request.** The rule that matters is often triggered by a *tool result* ("this booking is basic economy"), not by what the user said.
4. **Rules come with dependencies.** A policy that refers to "eligible members" needs the definition of eligible members.
5. **Don't flicker.** If a rule appears on step 4, disappears on step 5 and comes back on step 6, the agent's behaviour will wobble with it.
6. **Don't break the cache.** Changing the start of the prompt invalidates the provider's prompt cache for everything after it. Manus calls KV-cache hit rate the single most important metric for a production agent ([Manus, 2025](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)).

## The design

### Split the system prompt into sections

The system prompt is written as sections, each with a little metadata:

```yaml
- id: refunds.over_limit
  kind: policy            # policy | procedure | example | reference | style | safety
  text: "Refunds over $500 need supervisor approval. Call request_approval before issue_refund."
  tools: [issue_refund]   # tools this section governs
  requires: [refunds.definitions]
  pinned: false
```

- **Pinned sections:** role, safety rules, output format, how to call tools. Always sent.
- **Everything else:** a candidate the filter selects from at each step.

### Build a query from the current situation

The filter scores sections against what's happening now, not the original task alone:

- the latest user message,
- the agent's latest thought,
- the last action and a short excerpt of its result (this is where "basic economy" shows up),
- an optional `focus` field the agent writes with each action.

### Score each section

```
score(s) = relevance(s, situation)     # the pluggable part: embeddings or System One
         + prior(s.kind)               # policies get a recall bonus, examples don't
         + tool_link(s)                # s governs a tool used recently
         + stickiness(s)               # s was selected in the last few steps
```

Then the filter adds whatever the selected sections require, and fills a token budget. Rules and policies have a low inclusion threshold, because missing one is the expensive mistake. Examples only get the top one or two. Reference material fills whatever budget is left.

### Catch what selection missed, just before acting

Selection happens before the model call, so the filter can't know which action the agent is about to take. So there's a second, deterministic check *after* the model proposes an action and *before* it runs. If the action's tool has linked sections that weren't in the prompt (say, `issue_refund` without `refunds.over_limit`), the step is re-run once with those sections added. It costs an extra call only when selection missed something, and it guarantees that every tool call is made with its own rules in view.

### Put the selected sections where they help and keep the cache

- **Top of the prompt:** the stable core (pinned sections and tool definitions), which never changes, so it stays cached along with the history behind it.
- **Bottom:** the selected sections go in a short "guidance for this step" block just before the model's turn. That's where models pay the most attention, and since the block isn't saved into the history, it doesn't pile up the way loaded skills do.

```
[ pinned core: role, safety, format, tools ]   ← stable, cached
[ conversation and steps so far ]              ← append-only, cached
[ guidance for this step: 4–8 selected sections ]  ← rebuilt each step, small
```

### Keep a way back

The agent sees a one-line index of section titles and can call `read_guidance(id)` if it knows it needs something. That's deliberately skill-like, but it's the fallback, not the main path. Part 2 measures how often it's used, and whether the index is worth its tokens.

### Make every decision auditable

Every step logs which sections were selected, their scores and why. When the agent breaks a rule, the first question has an answer: was the rule in front of it? "Not selected at step 7, score 0.12" is a fixable bug. "The model didn't load the skill" usually isn't.

### In code

```python
def build_guidance(sections, situation, scorer, budget, recent):
    candidates = [s for s in sections if not s.pinned]
    relevance = scorer.score(situation, candidates)            # embeddings or System One

    chosen = {s.id for s in candidates
              if relevance[s.id] + prior(s.kind) + tool_link(s, recent) + stickiness(s, recent)
                 >= threshold(s.kind)}
    chosen |= required_by(chosen, sections)                    # pull in dependencies
    return fit_to_budget(chosen, sections, budget, keep_examples=2)

def guard_action(action, guidance, sections):
    missing = linked_sections(action.tool, sections) - guidance
    return missing  # non-empty → re-run the step once with these sections added
```

In LangGraph, `build_guidance` sits in a model-call hook that adds the guidance block to the messages sent to the model, without writing it into the graph state. `guard_action` sits between the model node and the tool node.

## Two ways to judge relevance

### Embeddings

Embed each section once, embed the situation at each step, and use cosine similarity. It's cheap, fast, deterministic and what most people reach for.

The weakness is that similarity measures *topic*, not *applicability*. "Basic economy fares can't be changed" and "how to change a flight" are similar topics. But whether the first rule applies depends on a fact buried in a tool result, not on how similar the wording is.

### A System One decision model

System One models are a newer class of model that return typed, calibrated decisions instead of text: pick one option, yes or no with a probability, or a position on levels you describe. They answer in a few hundred milliseconds, at a price closer to embeddings than to an LLM call. I'm using **Jev** from TypeSafe AI. It offers three primitives: Choice, Noul (the probability that a condition holds) and Score (a position on ordered levels).

That lets the filter ask its real question directly, for every section, in one batched call:

```python
from typesafe_sdk import Noul, TypeSafeClient

def system_one_relevance(client, situation, sections):
    result = client.system_one(
        state={"user_message": situation.user_message,
               "latest_thought": situation.thought,
               "last_result": situation.last_result_excerpt,
               "sections": {s.id: s.text for s in sections}},
        questions={s.id: Noul(
            instructions=f"Does `sections.{s.id}` apply to what the agent must do next, "
                         f"given `user_message`, `latest_thought` and `last_result`?")
            for s in sections},
    )
    # answer field names follow the jev-code examples; check them against the SDK version you install
    return {sid: answer.probability for sid, answer in result.nouls.items()}
```

Because the answer is a calibrated probability, the inclusion threshold means something: "include any policy with at least a 20% chance of applying" is a decision you can reason about and tune. The decision still runs at a fixed point in my code, with thresholds I set and log. That's the difference from a skill: a model informs the decision, but it doesn't decide whether the decision happens.

There's early evidence for this kind of selection. In a pre-registered study of agent memory, Jev matched an LLM reranker at about a third of the latency ([2026](https://arxiv.org/abs/2609.34227)). Lyzr ran 21,314 routing and reranking calls for $0.72 ([Lyzr](https://www.lyzr.ai/blog/jev-as-an-ai-router-and-controller/)). Neither selected system prompt sections inside a ReAct loop, which is what part 2 tests.

## The study

Five setups, all with the same agent model, tools and tasks:

| | Setup | What it tells us |
|---|---|---|
| **A** | Full system prompt, no filter | The control: what you get if you do nothing |
| **B** | Skills: each section becomes a skill the agent can load | The common alternative this post argues against |
| **C** | Filter + embeddings | The standard way to judge relevance |
| **D** | Filter + Jev | The System One approach |
| **E** | Filter + embeddings shortlist, Jev on borderline sections | Whether Jev is worth paying for on every section |

C, D and E share everything except the relevance scorer, so any difference between them comes from that.

**Tasks.** Three suites:
- **τ²-bench** (airline, retail and telecom), the successor to [τ-bench](https://arxiv.org/abs/2406.12045): tool-using customer-service agents that must follow a long natural-language policy document.
- **A synthetic rule-scaling suite:** a system prompt grown from 20 to 500 conditional rules, with tasks that each trigger a known handful. This gives the chart I care about most: compliance against number of rules, for each setup.
- **A coding suite:** a small set of coding tasks under a large house-style and conventions guide, scored on both solving the task and following the conventions.

**Metrics:**
- **Outcomes:** task success and policy violations. τ²-bench's own pass^k measures consistency across repeated runs.
- **Compliance:** how many of the rules a task triggered were followed, and how many irrelevant rules were wrongly applied.
- **Selection quality:** recall and precision of selected sections against the ones that actually applied (known by construction in the synthetic suite).
- **Consistency:** run the same input five times and measure how much the selected (or loaded) content changes. This tests the non-determinism claim directly.
- **Cost and speed:** system-prompt tokens per step, total cost including the scorer, cache hit rate, latency, and how often the action guard and `read_guidance` fire.

**What I expect:**
1. With the full prompt, compliance falls as rules grow, as the instruction-scaling research predicts. The filters keep it much flatter, and their tokens per step stay roughly constant.
2. Skills get worse as the catalogue grows and vary more from run to run in what they load.
3. Jev beats embeddings on selection recall, especially for rules triggered by facts in tool results rather than by the wording of the request.
4. The action guard catches most of what selection misses, at a small extra cost.

**Two caveats up front.** Jev is in early access, so I'll pin and report the version. And sending your system prompt and conversation to a third-party API is a real data-exposure question for production workloads.

## What this isn't about

This filter is about the *instructions* side of the prompt. Agents have a second bloat problem: tool output piling up in the history. That has its own good research, from observation masking ([The Complexity Trap](https://arxiv.org/abs/2508.21433)) to Anthropic's [context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing), and it's a topic for another post.

## What's next

Part 2 will have the numbers: selection quality on the synthetic suite first, then success, compliance, consistency and cost for all five setups, with the cases where each approach got it wrong.

If you've tamed a large system prompt in production, especially if skills worked better for you than I'm expecting, I'd like to hear about it on [LinkedIn](https://www.linkedin.com/in/hrishikeshbharadwaj).

## References

**Instruction scaling and long prompts**
- Jaroslawicz et al., [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538), 2025
- Harada et al., [When Instructions Multiply (ManyIFEval)](https://arxiv.org/abs/2509.21051), Findings of EMNLP 2025
- [Prompt Design at Scale: How Format, Instruction Count, and Context Length Shape Instruction Adherence](https://arxiv.org/abs/2607.19257), 2026
- Liu et al., [Lost in the Middle](https://arxiv.org/abs/2307.03172), 2023
- Shi et al., [Large Language Models Can Be Easily Distracted by Irrelevant Context](https://arxiv.org/abs/2302.00093), 2023
- Hong, Troynikov and Huber, [Context Rot](https://research.trychroma.com/context-rot), Chroma, 2025

**Selecting prompt content**
- [Dynamic System Instructions and Tool Exposure for Efficient Agentic LLMs (ITR)](https://arxiv.org/abs/2602.17046), 2026
- [Signals and Queries: Token-Efficient Agentic Context Discovery](https://arxiv.org/abs/2610.29326), 2026
- Liu et al., [What Makes Good In-Context Examples for GPT-3?](https://arxiv.org/abs/2101.06804), 2021
- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), 2025
- Yichao Ji, [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus), 2025

**Skills and tools**
- Anthropic, [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills), 2025
- [Agent Skills specification](https://agentskills.io/)
- Anthropic, [Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)
- [Agent Skills Can Be Harmful: An Empirical Study of Skill-Induced Failures in LLM Agents](https://arxiv.org/abs/2608.11888), 2026
- Tank and Nama, [The Regression Tax: Decomposing Why Skills Help and Hurt LLM Agents](https://arxiv.org/abs/2607.22520), 2026
- [Demystifying Agent Skills for Smart Contract Auditing](https://arxiv.org/abs/2609.29454), 2026
- [Agent Skills Work but the Research Shows Most Teams Are Building Them Wrong](https://www.oreilly.com/radar/agent-skills-work-but-the-research-shows-most-teams-are-building-them-wrong/), O'Reilly, 2026

**System One models**
- TypeSafe AI, [Jev documentation](https://docs.typesafe.ai/llms.txt)
- [When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model](https://arxiv.org/abs/2609.34227), 2026
- Lyzr, [Benchmarking Jev as an AI Router and Controller](https://www.lyzr.ai/blog/jev-as-an-ai-router-and-controller/), 2026

**Agents and benchmarks**
- Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629), 2022
- Yao et al., [τ-bench](https://arxiv.org/abs/2406.12045), 2024
- Lindenbauer et al., [The Complexity Trap](https://arxiv.org/abs/2508.21433), 2025
