# Intelligent prompt selection in a ReAct loop

Research notes and an initial design. Draft for the blog post. Not published on the site.

## The problem

A ReAct agent rebuilds its prompt on every step:

```
system instructions + task + tool definitions
+ step 1: thought, action, observation
+ step 2: thought, action, observation
+ ...
+ step n: thought → (model call) → action
```

The history grows on every step, and most of that growth is tool output. In SWE-agent, observations are about 84% of the tokens in an average turn (Lindenbauer et al., 2025). Every token is paid for again on every later step, and long, noisy context makes the model worse, not just slower.

A **prompt filter** decides, before each model call, which parts of the accumulated prompt go in, in what form (full, trimmed, or a placeholder), and in what order. It works on content that is already in the loop. It is not skills or tool loading, which decide what new instructions to bring in.

## What the research says

### 1. More context makes models worse, even when the answer is in it

- **Lost in the Middle** (Liu et al., 2023). Accuracy is highest when the relevant passage is at the start or end of the prompt and drops when it is in the middle. [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- **Large Language Models Can Be Easily Distracted by Irrelevant Context** (Shi et al., ICML 2023). Adding irrelevant sentences to a problem sharply lowers accuracy. [arXiv:2302.00093](https://arxiv.org/abs/2302.00093)
- **Context Rot** (Hong, Troynikov, Huber, Chroma, July 2025). Across 18 models, performance becomes less reliable as input length grows, even on simple tasks, and distractors make it worse. [research.trychroma.com/context-rot](https://research.trychroma.com/context-rot)
- **Diagnosing and Mitigating Context Rot in Long-horizon Search** (2026). In search agents, a long accumulated context makes models give up or answer with low confidence early. Pruning experiments tie this to the accumulated content, not only its length. They compare seven context-management methods: more aggressive ones reduce rot but cost more. [arXiv:2606.29718](https://arxiv.org/abs/2606.29718)
- **LOCA-bench** (Zeng, Huang, He, ICML 2026). Scales agent context from 8K to 256K tokens with the task held fixed. Agents explore less and get more conservative as context grows. Tests context editing strategies such as removing stale tool results. [arXiv:2602.07962](https://arxiv.org/abs/2602.07962)

**Takeaway:** filtering is about quality, not only cost.

### 2. Simple structural filters are a strong baseline

- **SWE-agent** (Yang et al., 2024). Replaces old observations with a short "output omitted" line and keeps only the last few in full. [arXiv:2405.15793](https://arxiv.org/abs/2405.15793)
- **The Complexity Trap** (Lindenbauer et al., JetBrains Research, 2025). On SWE-bench Verified across five model setups, observation masking roughly halves cost compared with the raw agent and matches LLM summarization on solve rate, sometimes beating it. A hybrid of the two cuts cost a further 7–11%. [arXiv:2508.21433](https://arxiv.org/abs/2508.21433)
- **Anthropic context editing.** The API can clear old tool results once context passes a threshold, by default keeping the three most recent tool calls and their results, while leaving a record that each call happened. [Context editing docs](https://platform.claude.com/docs/en/build-with-claude/context-editing)

**Takeaway:** any clever filter has to beat "mask old observations, keep the last K" to be worth its cost.

### 3. Summarizing and folding history

- **Effective context engineering for AI agents** (Anthropic, 2025). Lays out compaction (summarize near the limit and restart from the summary), tool result clearing as the lightest form of compaction, structured note-taking, and sub-agents. [anthropic.com/engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **ACON** (Kang et al., ICML 2026). Optimizes the compression guideline itself. It compares trajectories where full context succeeds and compressed context fails, rewrites the guideline, then distills the compressor into a small model. Reports 26–54% lower peak tokens on AppWorld, OfficeBench and multi-objective QA while largely keeping accuracy. [arXiv:2510.00615](https://arxiv.org/abs/2510.00615), [code](https://github.com/microsoft/acon)
- **AgentFold** (Ye et al., Alibaba Tongyi, ICLR 2026). The agent edits its own context. It can fold a single step while keeping what's useful, or merge a finished subtask's steps into one summary. Stays around 7K tokens after 100 turns. [arXiv:2510.24699](https://arxiv.org/abs/2510.24699)
- **MEM1** (Zhou et al., 2025). Trains with RL to keep a constant-size internal state each turn instead of appending history. MEM1-7B beats Qwen2.5-14B-Instruct by 3.5× on performance with 3.7× less memory. [arXiv:2506.15841](https://arxiv.org/abs/2506.15841)
- **MemGPT** (Packer et al., 2023). Pages content between a small "main context" and external storage, like an operating system's virtual memory. [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)

**Takeaway:** summaries save the most tokens but are lossy and can't be undone. Learned compressors work but need training data or RL.

### 4. Scoring and extracting the relevant parts

- **Selective Context** (Li et al., 2023). Drops low self-information phrases, scored with a small language model. [arXiv:2310.06201](https://arxiv.org/abs/2310.06201)
- **LLMLingua** (Jiang et al., EMNLP 2023). Coarse-to-fine compression using a small model's perplexity, with a budget controller. [arXiv:2310.05736](https://arxiv.org/abs/2310.05736)
- **LongLLMLingua** (Jiang et al., ACL 2024). Makes compression question-aware. It scores documents against the question, then tokens, then **reorders documents so the most important are at the edges**. Up to 21.4% better on multi-document QA with a quarter of the tokens. [arXiv:2310.06839](https://arxiv.org/abs/2310.06839)
- **LLMLingua-2** (Pan et al., ACL Findings 2024). Treats compression as keep/drop token classification with a small encoder, trained on GPT-4-labelled data. 3–6× faster than earlier methods. [arXiv:2403.12968](https://arxiv.org/abs/2403.12968)
- **RECOMP** (Xu et al., 2023). Extractive (pick sentences) and abstractive (summarize) compressors for retrieved documents. [arXiv:2310.04408](https://arxiv.org/abs/2310.04408)
- **Provence** (Chirkova et al., NAVER, ICLR 2025). A reranker that also prunes irrelevant sentences from each passage in the same pass, so pruning is nearly free. Negligible accuracy loss. [arXiv:2501.16214](https://arxiv.org/abs/2501.16214), [model](https://huggingface.co/naver/provence-reranker-debertav3-v1)
- **SWE-Pruner** (2026). The coding agent states a goal ("focus on error handling") and a 0.6B "skimmer" keeps only the matching lines of tool output. 23–54% fewer tokens on agent tasks. [arXiv:2601.16746](https://arxiv.org/abs/2601.16746)
- **SWE-Pruner Pro** (2026). Finds that the agent model's own internal representations already show which lines of tool output are relevant, and prunes with them. Up to 39% fewer tokens, and +3.8% resolve rate on SWE-bench Verified with one backbone. [arXiv:2607.18213](https://arxiv.org/abs/2607.18213)
- **AttnCompress** (2026). Scores past blocks of a coding agent's history by attention from a cheaper proxy model and **re-scores as the agent's focus shifts**, so earlier content can come back. It argues static methods (observation masking, LLM summary, AgentDiet) permanently drop files that later matter. [arXiv:2609.08318](https://arxiv.org/abs/2609.08318)
- **QRAE** (2026). For deep-search agents, decides which retrieved chunks stay in context using query-relevant attention entropy, and keeps deferred chunks as raw text that can be re-scored later. [arXiv:2611.07976](https://arxiv.org/abs/2611.07976)
- **Prompt Compression for Large Language Models: A Survey** (Li et al., 2024). Overview of hard (token dropping) and soft (learned embeddings) compression. [arXiv:2410.12388](https://arxiv.org/abs/2410.12388)

**Takeaway:** goal-conditioned relevance scoring at the sentence or line level works. The newest work stresses that selection must be **re-scored over time**, not decided once.

### 5. Memory scoring and diversity

- **Generative Agents** (Park et al., 2023). Retrieves memories by a weighted sum of **recency, importance and relevance**. A good template for a scoring function. [arXiv:2304.03442](https://arxiv.org/abs/2304.03442)
- **Maximal Marginal Relevance** (Carbonell and Goldstein, SIGIR 1998). Pick items that are relevant but not redundant with what's already picked. Useful when ten observations repeat the same file listing. [doi:10.1145/290941.291025](https://doi.org/10.1145/290941.291025)

### 6. Production constraints

- **Context Engineering for AI Agents: Lessons from Building Manus** (Yichao "Peak" Ji, July 2025). KV-cache hit rate is the most important production metric, so keep the prompt prefix stable and the context append-only. Mask rather than remove. Use the file system as unlimited memory, and keep compression reversible: drop a page's content but keep its URL. Leave failed attempts in context so the model doesn't repeat them. [manus.im/blog](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- **ReAct** (Yao et al., ICLR 2023). The original thought–action–observation loop that all of this filters. [arXiv:2210.03629](https://arxiv.org/abs/2210.03629)
- **A Survey of Context Engineering for Large Language Models** (Mei et al., 2025). Broad map of retrieval, processing and management of context. [arXiv:2507.13334](https://arxiv.org/abs/2507.13334)

**Takeaway:** every time the filter changes an earlier part of the prompt, the cache from that point on is lost. Filtering has to be infrequent and append-friendly, or the cost savings disappear.

### 7. System 1 decision models

A newer class of model returns typed, calibrated decisions instead of text: pick one option, yes/no with a probability, or a position on ordered levels. They are fast (hundreds of milliseconds) and cheap, so they suit judgment calls inside a loop, such as "does the agent still need this?".

- **Jev** (TypeSafe AI, early access September 2026). Three primitives: **Choice** (one of your options), **Noul** (probability that a condition holds) and **Score** (probability-weighted position on 2–10 ordered levels you describe). Output can't fall outside your schema. Reported latency 70–500 ms. Python SDK `typesafe-sdk`, JS SDK `@typesafe-ai/sdk`, endpoint `POST /v1/systemone`. Also served through OpenRouter and Vercel AI Gateway. [TypeSafe docs](https://docs.typesafe.ai/llms.txt), [Vercel guide](https://vercel.com/kb/guide/typesafe-jev-and-ai-sdk), [Spice AI explainer](https://spice.ai/learn/typesafe-jev)
- **jev-code** (community project). Wraps Jev as classify, check, score and rank tools for coding agents. Documents per-call limits of 64 items or checks, 250 candidates and about 120K characters, and warns that confidence is calibrated but not infallible. [github.com/FrancoisChastel/jev-code](https://github.com/FrancoisChastel/jev-code)
- **Benchmarking Jev as an AI router and controller** (Lyzr). 21,314 routing, reranking and RAG-control calls for $0.72. Found it better at reranking than expected, and recommends asking all questions in one call, since separate sequential calls add about a second per turn. [lyzr.ai/blog](https://www.lyzr.ai/blog/jev-as-an-ai-router-and-controller/)
- **When Does Selection Replace Extraction? A Pre-Registered Test of Agent Memory with a Typed Decision Model** (2026). At matched context, Jev was non-inferior to an LLM reranker for agent memory selection at about a third of the latency. The closest prior result to what we'd test. [arXiv:2609.34227](https://arxiv.org/abs/2609.34227)
- **The Hitchhiker's Guide to System 1 Models** (2026). Survey of decision models. Describes an open way to read the same kind of decision from a frozen LLM in a single prefill, by scoring each option's log-probability. [arXiv:2610.33775](https://arxiv.org/abs/2610.33775)
- Community proposals to use Jev for context selection and compaction: [Spring AI #7018](https://github.com/spring-projects/spring-ai/issues/7018), [RockBot #601](https://github.com/MarimerLLC/rockbot/issues/601). The RockBot issue flags that sending agent memory to an early-access vendor is a data-exposure concern.

*Source caveat:* Jev launched after most of the literature above. Its facts here come from search results, the jev-code README and skill, and TypeSafe's SDK examples quoted in jev-code. TypeSafe's own docs and the arXiv papers couldn't be opened from this environment. Pricing is reported as about $0.042 per million input tokens with free output, from secondary sources only. Verify before publishing.

**Takeaway:** a System 1 model can ask the filter's real question ("will the next step need this?") directly, with a calibrated probability, at a cost close to embeddings. Whether that beats plain similarity is exactly what the study tests.

### What the research agrees on

1. Tool output is most of the bloat, and most of it stops mattering after a few steps.
2. Masking old observations is a strong, cheap baseline. Summaries add little on top of it.
3. Relevance should be judged against the agent's current goal, not the original task alone.
4. Decisions must be reversible. Content dropped now can matter later.
5. Position matters. Put critical items at the start or end, not buried in the middle.
6. Changing earlier prompt content breaks the KV cache, so filter in batches.

## Initial design: a reversible, goal-aware prompt filter

### Where it sits

```
agent state ──▶ Context Store (append-only, full fidelity)
                      │
                      ▼
              Prompt Filter ──▶ prompt view ──▶ LLM ──▶ thought + action (+ focus)
                      ▲                                        │
                      └──── recall(id) tool ◀──────────────────┘
```

The store never deletes anything. The filter builds a **view** for each model call. The model can bring back anything that was hidden with a `recall` tool.

### 1. Split the prompt into units

| Unit | Examples | Default treatment |
|---|---|---|
| **Pinned** | System prompt, task, tool schemas, latest user message | Always in, never altered |
| **Step header** | One step's thought and action | Kept; short |
| **Observation** | Tool output, split into chunks (lines, sentences, sections) | Filtered |
| **Notes** | Plan, to-do list, facts the agent chose to save | Kept; size-capped |
| **Errors** | Failed actions and their error messages | Kept in short form (Manus: keep failures) |

Every unit records its step number, token count, type, and a **pointer** to the full content: a store id, file path, URL, or the command that produced it.

### 2. Build the query from the current goal

Relevance is scored against the *current* goal, not only the original task:

- the task statement,
- the latest thought,
- an optional `focus` field the agent writes with each action (borrowed from SWE-Pruner), for example "find where the auth token is refreshed".

### 3. Score each unit

```
score(u) = w_rel · relevance(u, query)      # embedding or cross-encoder reranker
         + w_rec · recency(u)               # decays with steps since u
         + w_imp · importance(u)            # type-based: errors, decisions, user input score high
         + w_ref · referenced(u)            # u's files, IDs or names appear in recent steps
         − w_red · redundancy(u, selected)  # MMR: near-duplicate of something already selected
```

Start with fixed weights. Learning them is a later step.

**The relevance term is pluggable.** That one slot is what the comparative study swaps (embeddings or a System 1 model). Everything else stays the same in both arms, so any difference in results comes from the scorer.

### 4. Choose a form for each unit within a token budget

1. **Pinned units** always go in.
2. The **last K steps** go in at full fidelity (K≈3, matching Anthropic's default and SWE-agent).
3. **Older step headers** go in as-is, since they're small and keep the story coherent.
4. **Older observations** get one of three forms, chosen greedily by score per token until the budget is spent:
   - **Full:** high score and small.
   - **Pruned:** keep only the top-scoring sentences or lines (Provence / SWE-Pruner style).
   - **Masked:** a one-line placeholder, for example
     `[output of grep -r "refresh" src/ hidden: 4,210 tokens, id=obs_17. Use recall("obs_17") to see it.]`
5. If even the masked skeleton is over budget, **fold** the oldest finished subtask into a short summary (AgentFold / compaction). This is the only lossy step, and the raw steps remain in the store.

### 5. Order the view

- Keep steps in chronological order so the reasoning reads coherently.
- Pinned task at the top. Restate the current goal and the highest-scoring older evidence near the bottom, just before the new step (Lost in the Middle, LongLLMLingua).

### 6. Respect the cache

- Re-filter the older region only when the prompt crosses a soft limit (say 60% of the window) or every N steps, not on every call.
- Between re-filters, only append, so the prefix stays cached.
- When it does re-filter, change the oldest content first so the cached prefix stays as long as possible.
- Track cache hit rate next to token count, since a filter that saves tokens but breaks the cache can cost more.

### 7. Make it reversible

- `recall(id)` brings a masked or pruned unit back in full for the next step.
- A unit that is recalled gets a temporary importance boost, so it isn't masked again right away. This tackles the problem AttnCompress and QRAE raise: content that looked stale becomes relevant again.

### Sketch

```python
def build_view(store, query, budget, k_recent=3):
    pinned  = store.pinned()
    recent  = store.steps(last=k_recent)
    headers = store.step_headers(before=k_recent)
    view    = pinned + headers + recent
    remaining = budget - tokens(view)

    candidates = store.observations(before=k_recent)
    scored = sorted(candidates, key=lambda u: score(u, query, view) / tokens(u), reverse=True)

    for u in scored:
        for form in (full, pruned, masked):
            piece = form(u, query)
            if tokens(piece) <= remaining:
                view.insert_chronologically(piece)
                remaining -= tokens(piece)
                break

    if remaining < 0:
        view = fold_oldest_subtask(view, store)

    return order_for_attention(view, query)
```

## Comparative study: System 1 vs embeddings vs no filter

### Question

For a ReAct agent in LangGraph, does a goal-aware prompt filter improve cost and success over no filter? And is a System 1 decision model (Jev) a better judge of what to keep than embedding similarity, at the same token budget?

### Arms

Every arm uses the same agent model, tools, prompts, temperature and tasks.

| Arm | What it does | Why it's here |
|---|---|---|
| **A. No filter** | Full history every step | The control the user asked for |
| **B. Masking** | Last K=3 observations in full, older ones become placeholders | The literature's bar (Complexity Trap, SWE-agent, Anthropic context editing). A scorer that can't beat it isn't worth its cost |
| **C. Embeddings filter** | Prompt filter with relevance = cosine similarity between the goal query and each unit | The cheap, standard way to score relevance |
| **D. System 1 filter** | Prompt filter with relevance from Jev's typed decisions | The approach under test |
| **E. Hybrid** *(optional)* | Embeddings shortlist, then Jev decides only borderline units | Tests whether it's worth paying Jev for every unit |

C, D and E share the store, tiers, `recall`, ordering and cache policy, and differ only in the relevance scorer.

### How each scorer works

**Embeddings (C).** Embed the query (task + latest thought + `focus`) and each unit. Relevance is the cosine similarity. Map similarity to a form (full, pruned or masked) with two thresholds tuned on a small dev set. For pruning, embed sentences or lines and keep the top ones.

**System 1 (D).** One batched `system_one` call per re-filter. The state holds the evidence as named fields, and each unit gets one Score question whose levels map straight onto the filter's three forms:

```python
from typesafe_sdk import Score, TypeSafeClient

LEVELS = [
    "Not needed: superseded, duplicated, or unrelated to the next step. Safe to hide.",
    "Background: a few lines of it may matter. A short excerpt is enough.",
    "Needed now: the next step depends on facts, errors, file contents or IDs in it.",
]

def jev_relevance(client, goal, thought, focus, units):
    state = {"goal": goal, "latest_thought": thought, "focus": focus,
             "units": {u.id: excerpt(u) for u in units}}
    questions = {u.id: Score(
        instructions=f"How much does the agent need `units.{u.id}` to choose and carry out "
                     f"its next step toward `goal`, given `latest_thought` and `focus`?",
        criteria=LEVELS) for u in units}
    result = client.system_one(state=state, questions=questions)
    return {uid: result.scores[uid] for uid in questions}   # value + confidence per unit
```

*(Field names follow the jev-code SDK example. Confirm exact attribute names against TypeSafe's SDK page before running.)*

- **Batching.** Up to 64 questions and about 120K characters per call, so the filter splits candidates into chunks of 64 or fewer and sends them in parallel.
- **Excerpts.** Long tool outputs are cut to the head and tail plus the lines that match the query, so they fit the character limit. Excerpting is applied identically in C.
- **Low confidence.** When Jev's confidence is low, the unit is kept in pruned form rather than masked. That keeps the cheaper mistake.
- **Line-level pruning.** For a "Background" unit, a second batched call can rank its lines (one Noul per line) to choose the excerpt.

### LangGraph integration

- **Agent:** the prebuilt ReAct agent (LangChain v1 `create_agent`, built on LangGraph).
- **Filter:** a model-call middleware (`wrap_model_call`, or `pre_model_hook` returning `llm_input_messages` in `langgraph-prebuilt`). It rewrites only the messages sent to the model, so the graph state keeps the full history. That is exactly the "store plus view" design.
- **`recall(id)`:** an ordinary tool that looks the unit up in the graph state.
- **Scorers:** each scorer is one class behind a shared `RelevanceScorer` interface. Switching arms is a config flag.
- **Tracing:** LangSmith or OpenTelemetry tracing records per-step tokens, cache reads and scorer latency.

*(LangGraph's hook and middleware names have changed across releases. Pin a version and confirm the hook before building.)*

### Tasks

The tasks need long, tool-heavy trajectories where old output really matters later. Candidates:

1. **Long-horizon search** on a fixed corpus, such as BrowseComp-Plus or multi-hop QA over a local search tool. It's reproducible and is the setting where the 2026 context rot paper found agents giving up.
2. **Coding:** a SWE-bench Verified subset. Most comparable to the masking literature, but the heaviest to run.
3. **A synthetic "needle in old output" suite:** facts planted in an early tool result that a later step needs. A cheap, direct test of reversibility and of scorer recall.

### Metrics

| Group | Metric |
|---|---|
| Outcome | Task success rate, with paired comparison per task (McNemar) and a 95% CI |
| Cost | Total and peak input tokens, $ per task (agent and scorer together), cache hit rate |
| Speed | Wall-clock time per task, scorer latency per re-filter |
| Selection quality | Recall and precision of kept units against an oracle: units the full-context run actually used later, labelled by citations of their file names and IDs plus an LLM judge on a sample |
| Filter behaviour | `recall()` calls per task (too many means the filter is too aggressive), share of units in each form |

The **selection-quality** metric is the cleanest head-to-head between Jev and embeddings. It scores both on the same saved trajectories offline, without agent noise, so it can run before any full agent runs.

### Protocol

1. Record trajectories with arm A (no filter) and label the oracle units.
2. Offline: score those trajectories with C and D at the same budgets (for example 25%, 50% and 75% of raw tokens). Plot selection recall against budget. This step is cheap and fast.
3. Online: run all arms on the task set, 3 seeds each, at a fixed budget chosen from step 2.
4. Ablations on the best arm: drop `recall`, drop the recency and importance terms (relevance only), change K, and turn off the cache-aware schedule.

### Hypotheses

- **H1:** B, C and D all cut tokens by 40% or more against A without losing success. The literature suggests filtering helps quality on long tasks.
- **H2:** D beats C on selection recall at the same budget, because it judges need, not topical similarity. A failure log about an unrelated module can still be about the same topic.
- **H3:** D's extra cost and latency per step stay small next to the agent model's tokens it saves.
- **H4:** C may not beat B. If so, that's a finding worth reporting: similarity alone isn't enough.

### Threats to validity

- **Agent variance:** handled with multiple seeds and a paired analysis.
- **Oracle labels** lean on the no-filter run's own choices, so they're checked with a judge on a sample.
- **Jev is early access:** versions change, so pin `jev-1.13` (or the current version) and record it.
- **Data exposure:** sending agent history to a third-party API is an issue for real workloads. Note it in the post.
- **Open reproduction:** a frozen-LLM System 1 arm (the log-probability method from the Hitchhiker's Guide) could be added for readers without a TypeSafe key.

## Decided so far

- **Target framework:** LangGraph.
- **Study:** System 1 (Jev) against embeddings, both benchmarked against no filter, with observation masking as a reference baseline.
- **Arms:** five. A (no filter), B (masking), C (embeddings), D (Jev) and E (hybrid).
- **Tasks:** all three. Long-horizon search, the synthetic needle suite and a small SWE-bench Verified subset.
- **Embeddings:** a hosted model (for example OpenAI `text-embedding-3-small`).
- **Format:** a two-part series.

## Open questions

1. **Agent model:** which LLM runs the agent? This affects the cost and caching numbers.
2. **Run budget:** how many tasks per suite? This sets API spend across 5 arms × 3 seeds.

## Blog plan: two parts

**Part 1: Choosing what an agent remembers** (design, publishable before any runs)

1. The problem: a ReAct loop re-reads its whole history on every step (with a token-growth chart).
2. Why more context hurts: Lost in the Middle, distraction, context rot.
3. The baseline to beat: observation masking.
4. A prompt filter: units, tiers, placeholders and `recall`, and don't break the cache.
5. Two ways to judge relevance: embedding similarity vs a System 1 decision model.
6. The study plan: setup in LangGraph, the five arms, tasks and metrics.

**Part 2: System 1 vs embeddings, measured** (after the runs)

1. Recap of the setup.
2. Offline: selection recall against budget, Jev vs embeddings.
3. Online: success, tokens, cost and latency for all five arms across the three task suites.
4. Where each scorer failed (worked examples).
5. Ablations: `recall`, the recency and importance terms, K, cache schedule.
6. What I'd use in production, and what to try next.
