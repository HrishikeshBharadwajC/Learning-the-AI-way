---
title: "When the system prompt gets too big, part 1: filtering what your agent reads"
description: Long system prompts make agents worse, and skills don't fix it at scale. Here's the design of a prompt filter I'm going to test with a System One model and with embeddings.
date: 2026-12-18
tags: [agentic-systems, building-with-llms, context-engineering]
draft: true
---

Every agent I've worked on follows the same path. It starts with a short system prompt: a role, a few rules and an output format. Then it meets real users. Someone finds an edge case, so you add a rule. Legal sends a policy, so you add that too. The agent keeps getting refunds wrong, so you add three examples. Six months later the system prompt is 25,000 tokens long, and the agent follows it *worse* than when it was short.

The usual advice is "move it into skills". I don't think that works at scale either, and this post explains why.

What I want instead is a **prompt filter**. Before each call to the model, it picks the parts of the system prompt that matter right now and sends only those.

This is part 1 of 2. It covers the problem, what the research says, skills versus a filter, and the design. In part 2 I'll test two ways of picking the right parts, and compare them with sending the whole prompt and with skills.

## The problem: the whole prompt, every step

Most agents work in a loop called ReAct ([Yao et al., 2022](https://arxiv.org/abs/2210.03629)). At each step the model thinks, picks an action such as calling a tool, sees the result, and goes again. Every step is a new call to the model, and every call includes the full system prompt:

```
[ role | 140 rules | 30 policies | 12 procedures | 25 examples | output format ]   ← sent every step
+ the conversation and steps so far
+ next step: think → act
```

At any single step, maybe five of those rules matter. An agent handling a refund needs the refund policy, the identity check and the output format. It doesn't need the baggage rules or the twelve examples about rebooking. But it gets all of them, every step, and has to work out for itself which ones apply.

## Why a longer prompt makes the agent worse

You might expect a model with a big context window to ignore what it doesn't need. It doesn't:

- **More rules, fewer followed.** IFScale gave 20 models up to 500 instructions at once. Even the best followed only about 68% of them, and models favoured the ones near the top ([Jaroslawicz et al., 2025](https://arxiv.org/abs/2507.11538)). ManyIFEval found the same thing: the more instructions you give, the less likely the model is to follow *all* of them ([Harada et al., 2025](https://arxiv.org/abs/2509.21051)).
- **Getting everything right stops early.** In one study that grew a prompt from 10 to 160 rules, no model got every rule right once it reached 80 rules ([Prompt Design at Scale, 2026](https://arxiv.org/abs/2607.19257)).
- **The middle gets lost.** Models pay most attention to the start and end of a long prompt ([Liu et al., 2023](https://arxiv.org/abs/2307.03172)). In a 25,000-token system prompt, most of the rules sit in the middle.
- **Extra text distracts.** Unrelated text lowers accuracy even when the answer is still there ([Shi et al., 2023](https://arxiv.org/abs/2302.00093)), and models get less reliable as the input gets longer ([Context Rot, Chroma, 2025](https://research.trychroma.com/context-rot)).
- **Rules clash.** A prompt written to cover every situation will have rules that don't fit the current one, or even contradict it ([ITR, 2026](https://arxiv.org/abs/2602.17046)).

You also pay for every one of those tokens on every step.

## Isn't this what skills are for?

[Agent Skills](https://agentskills.io/) are the most common fix for a big system prompt. You split instructions into skills. Each one has a short name and description that the agent always sees. When the agent decides a skill is relevant, it loads the full text ([Anthropic](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)).

That works well for some things. But as a general way to handle a big system prompt, it has four problems.

### 1. The model decides, so results vary

Whether a skill gets loaded is up to the model, not your code.

- **Same input, different result.** When two skills have similar descriptions, the agent picks between them almost at random, so the same input can behave differently from run to run ([O'Reilly, 2026](https://www.oreilly.com/radar/agent-skills-work-but-the-research-shows-most-teams-are-building-them-wrong/)).
- **Different models, very different behaviour.** In one study, with the same setup and the same 83 skills, one model used skills in all 40 runs and another in none. Across all runs, at most 27 of the 83 skills were ever used ([2026](https://arxiv.org/abs/2609.29454)).
- **Hard to test.** There's no setting to tune and no single place in your code where the choice is made.

For a rule like "never refund more than $500 without a manager", "the model usually remembers to load it" isn't good enough.

### 2. The agent can't ask for a rule it doesn't know it needs

With skills, the agent has to go and get what it needs. That's fine when it knows what's missing: "I need to make a PDF, so I'll load the PDF skill." It fails for rules that only apply in certain situations. Take "basic economy tickets can't be changed". That rule only helps if it's in front of the agent at the moment a tool result shows the ticket is basic economy. The agent has no reason to go looking for it.

### 3. More skills means more tokens and worse choices

- **The list costs tokens.** Each skill's name and description is about 50–100 tokens, and the agent sees them all from the start ([Agent Skills spec](https://agentskills.io/)). Turn 200 rules into 200 skills and you spend 10,000–20,000 tokens just listing them, on every step.
- **Long lists are harder to choose from.** Tools work the same way, and Anthropic's docs say models start choosing the wrong tool once there are more than 30–50 to pick from ([Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)).
- **Even unused skills change behaviour.** Just having the descriptions in the prompt changes what the agent does, even if it never loads a skill. One paper found that the tasks skills broke cancelled out 59% of the tasks they fixed ([Tank and Nama, 2026](https://arxiv.org/abs/2607.22520)).

### 4. Once loaded, a skill never leaves

When a skill is loaded, its text stays in the conversation for the rest of the task, whether it still applies or not. Load five skills over a long task and you've rebuilt the giant system prompt, one piece at a time. In one study, 43 of 46 cases of context overload came from skill text ([Agent Skills Can Be Harmful, 2026](https://arxiv.org/abs/2608.11888)).

Put together, this is why skills don't scale as a fix for a big system prompt. The more you add, the more tokens you spend listing them, the less reliably the right one loads, and the more they pile up once loaded.

### When to use skills and when to use a prompt filter

| | Skills | Prompt filter |
|---|---|---|
| **How it works** | The agent asks for what it needs | Your code picks what to send before each call |
| **Who decides** | The model, by reading descriptions | Your code, using scores and cut-offs you set |
| **Same input, same result?** | Not always. Varies by model, wording and run | Yes, and every choice is logged |
| **Size of each piece** | A whole bundle | One rule, policy, procedure or example |
| **Cost of unused parts** | One description per skill, every step | Nothing |
| **After it's used** | Stays for the rest of the task | Picked again each step, and dropped when it stops applying |
| **Good for** | A handful of self-contained jobs, often with scripts or files, that the agent knows when to reach for ("build a spreadsheet", "run the release checklist") | Many rules, policies and examples that must apply *whenever the situation matches*, not when the agent remembers to look |
| **Not good for** | Dozens of overlapping skills, or rules that must be followed every time | A system prompt that's short enough to follow as it is |

You can also use both. When the list of skills gets too long, a filter can choose which skill descriptions to show at each step, the same way tool search does for tools.

## What the filter needs to get right

Others have tried picking parts of the prompt before. [ITR](https://arxiv.org/abs/2602.17046) picks pieces of the system prompt and tools at each step. [Signals and Queries](https://arxiv.org/abs/2610.29326) trains a small classifier for each policy to decide whether to include it. Picking examples that look like the current input goes back to [Liu et al., 2021](https://arxiv.org/abs/2101.06804). Based on that work and my own agents, the filter needs to do six things:

1. **Prefer including too much over missing a rule.** Leaving out a rule that applies is worse than including one that doesn't. Examples and background material can be cut harder.
2. **Always include the basics.** The role, safety rules and output format are always sent.
3. **Look at what's happening, not just what the user asked.** The rule that matters is often triggered by a tool result ("this ticket is basic economy"), not by the user's words.
4. **Bring along what a rule depends on.** A policy that mentions "eligible members" needs the definition of an eligible member.
5. **Don't flip-flop.** If a rule shows up on step 4, vanishes on step 5 and comes back on step 6, the agent's behaviour will wobble too.
6. **Keep the cache working.** Model providers save the start of your prompt from one call to the next, so repeated calls are cheaper and faster. That only works if the start doesn't change. Manus calls this the most important number for an agent in production ([Manus, 2025](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)).

## The design

### Write the system prompt as sections

Each section gets a few labels:

```yaml
- id: refunds.over_limit
  kind: policy            # policy, procedure, example, reference, style or safety
  text: "Refunds over $500 need manager approval. Call request_approval before issue_refund."
  tools: [issue_refund]   # tools this section is about
  requires: [refunds.definitions]
  pinned: false
```

- **Pinned sections** (role, safety, output format, how to call tools) are always sent.
- **Everything else** is a candidate the filter can pick from.

### Describe what's happening right now

At each step, the filter builds a short description of the current situation from:

- the user's latest message,
- the agent's latest thought,
- the last action and a short piece of its result (this is where "basic economy" shows up),
- an optional `focus` note the agent writes with each action.

### Score each section

```
score = how well it matches the situation   # the part I'm testing: embeddings or System One
      + a bonus by kind                      # policies get a boost, examples don't
      + a bonus if it's about a tool used recently
      + a bonus if it was picked in the last few steps
```

Then the filter adds anything the chosen sections depend on, and stops when it hits a token budget. Rules and policies get in with a low score, because missing one is costly. Only the best one or two examples get in. Background material fills whatever space is left.

### Check again before the agent acts

The filter runs before the model call, so it can't know which tool the agent is about to use. So there's a second check after the model picks an action and before it runs. If the tool has sections that weren't sent (say, `issue_refund` without the refund-limit rule), the filter adds them and the step runs again. That extra call only happens when the filter missed something, and it means every tool call is made with its rules in view.

### Put the chosen sections at the end

- **At the top:** the pinned sections and tool list. They never change, so the cache keeps working.
- **In the middle:** the conversation so far. It only grows at the end, so it stays cached too.
- **At the bottom:** the sections picked for this step, in a short "guidance for this step" block. Models pay most attention to the end, and because this block isn't saved into the conversation, it doesn't pile up the way loaded skills do.

```
[ pinned: role, safety, format, tools ]          ← never changes, cached
[ conversation and steps so far ]                ← only grows at the end, cached
[ guidance for this step: 4–8 chosen sections ]  ← rebuilt each step, small
```

### Leave a way back

The agent also sees a one-line list of section titles, and can call `read_guidance(id)` if it knows it needs one. That's the skills approach, but only as a backup. Part 2 will check how often it's used, and whether the list is worth its tokens.

### Log every choice

Each step records which sections were sent, their scores and why. When the agent breaks a rule, you can answer the first question straight away: did it see the rule? "Not picked at step 7, score 0.12" is a bug you can fix. "The model didn't load the skill" usually isn't.

### In code

```python
def build_guidance(sections, situation, scorer, budget, recent):
    candidates = [s for s in sections if not s.pinned]
    match = scorer.score(situation, candidates)            # embeddings or System One

    chosen = {s.id for s in candidates
              if match[s.id] + kind_bonus(s) + tool_bonus(s, recent) + recent_bonus(s, recent)
                 >= cutoff(s.kind)}
    chosen |= dependencies(chosen, sections)
    return fit_to_budget(chosen, sections, budget, max_examples=2)

def check_before_acting(action, guidance, sections):
    missing = sections_for_tool(action.tool, sections) - guidance
    return missing  # if anything is missing, add it and run the step again
```

In LangGraph, `build_guidance` runs just before each model call and adds the guidance block to what the model sees, without saving it to the agent's history. `check_before_acting` runs between the model and the tools.

## Two ways to score a section

### Embeddings

An embedding turns text into a list of numbers, so that texts with similar meaning get similar numbers. You embed each section once, embed the situation at each step, and measure how close they are. It's cheap, fast, gives the same answer every time, and it's what most people use.

The catch is that embeddings measure whether two texts are *about the same thing*, not whether a rule *applies*. "Basic economy tickets can't be changed" and "how to change a flight" are about the same thing. But whether the rule applies depends on a fact in a tool result, not on how alike the words are.

### A System One model

System One models are a new kind of model that don't write text. They answer questions you define, in a fixed format: pick one option, yes or no, or a position on a scale you describe. Each answer comes with a probability you can trust: when the model says 80%, it should be right about 80% of the time. They answer in a few hundred milliseconds and cost closer to embeddings than to a normal LLM call.

I'm using **Jev** from TypeSafe AI. It has three kinds of question: Choice (pick one), Noul (yes or no, with a probability) and Score (a position on a scale).

That lets the filter ask exactly what it wants to know, for every section, in one call:

```python
from typesafe_sdk import Noul, TypeSafeClient

def system_one_match(client, situation, sections):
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
    # field names follow the jev-code examples; check them against the SDK version you install
    return {sid: answer.probability for sid, answer in result.nouls.items()}
```

Because the answer is a real probability, the cut-off means something. "Include any policy with at least a 20% chance of applying" is a rule you can reason about and tune. And the check still happens at a fixed point in my code, with cut-offs I set and log. That's the difference from skills: a model helps make the choice, but it doesn't decide whether the choice gets made.

There's early evidence this works. In one study of agent memory, Jev picked as well as an LLM at about a third of the time ([2026](https://arxiv.org/abs/2609.34227)). Lyzr ran 21,314 routing and ranking calls on it for $0.72 ([Lyzr](https://www.lyzr.ai/blog/jev-as-an-ai-router-and-controller/)). Neither tested picking parts of a system prompt inside an agent loop, which is what part 2 does.

## The test

I'll compare five setups. All of them use the same agent model, tools and tasks:

| | Setup | What it shows |
|---|---|---|
| **A** | Full system prompt, no filter | What happens if you do nothing |
| **B** | Skills: each section becomes a skill the agent can load | The common alternative |
| **C** | Filter, scored with embeddings | The usual way to score |
| **D** | Filter, scored with Jev | The System One way |
| **E** | Embeddings pick a shortlist, Jev decides the unclear ones | Whether Jev is worth running on every section |

C, D and E are identical except for how sections are scored, so any difference between them comes from the scoring.

**Tasks.** Three sets:
- **τ²-bench** (airline, retail and telecom), the follow-up to [τ-bench](https://arxiv.org/abs/2406.12045). Customer-service agents use tools and must follow a long policy document.
- **A rule-scaling set I'll build.** The system prompt grows from 20 to 500 rules, and each task triggers a known handful. This gives the chart I care about most: how well each setup follows rules as the number of rules grows.
- **A coding set.** Coding tasks under a long style guide, scored on whether the task is solved and whether the style rules are followed.

**What I'll measure:**
- **Results:** tasks solved and policies broken. For τ²-bench, also how often the agent solves the same task on every repeated try.
- **Rule-following:** of the rules a task triggered, how many were followed, and how often a rule was applied where it shouldn't be.
- **Picking:** of the sections that applied, how many the filter sent, and how many of the sent sections actually applied. In the rule-scaling set, I know the right answer for every task.
- **Consistency:** run the same input five times and see how much the chosen (or loaded) sections change. This tests the claim that skills vary from run to run.
- **Cost and speed:** prompt tokens per step, total cost including the scorer, how much of the prompt was served from the cache, time taken, and how often the pre-action check and `read_guidance` were used.

**What I expect:**
1. With the full prompt, the agent follows fewer rules as rules are added, as the research above predicts. The filters hold up much better, and their prompt size stays about the same.
2. Skills get worse as the list grows, and change more from run to run.
3. Jev picks the right sections more often than embeddings, especially for rules triggered by a fact in a tool result rather than by the user's words.
4. The pre-action check catches most of what the filter misses, for little extra cost.

**Two warnings.** Jev is in early access, so I'll fix and report the version I use. And sending your system prompt and conversations to another company's API is a real privacy question for production use.

## What this post isn't about

This filter is about the *instructions* side of the prompt. Agents have a second problem: tool results piling up in the conversation. That has its own research, such as hiding old tool results ([The Complexity Trap](https://arxiv.org/abs/2508.21433)) and Anthropic's [context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing). It's a topic for another post.

## What's next

Part 2 will have the numbers: how well each scorer picks sections on the rule-scaling set, then results, rule-following, consistency and cost for all five setups, with examples of where each one went wrong.

If you've tamed a big system prompt in production, especially if skills worked better for you than I expect, I'd like to hear about it on [LinkedIn](https://www.linkedin.com/in/hrishikeshbharadwaj).

## References

**Long prompts and many instructions**
- Jaroslawicz et al., [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538), 2025
- Harada et al., [When Instructions Multiply (ManyIFEval)](https://arxiv.org/abs/2509.21051), Findings of EMNLP 2025
- [Prompt Design at Scale: How Format, Instruction Count, and Context Length Shape Instruction Adherence](https://arxiv.org/abs/2607.19257), 2026
- Liu et al., [Lost in the Middle](https://arxiv.org/abs/2307.03172), 2023
- Shi et al., [Large Language Models Can Be Easily Distracted by Irrelevant Context](https://arxiv.org/abs/2302.00093), 2023
- Hong, Troynikov and Huber, [Context Rot](https://research.trychroma.com/context-rot), Chroma, 2025

**Picking what goes in the prompt**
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
