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

Start with fixed weights. Learning them is a later step (see open questions).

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

### How we'd test it

- **Baselines:** raw history; observation masking with last K=3 kept; LLM summary at threshold.
- **Variants:** relevance only; plus recency and importance; plus pruning; plus `recall`.
- **Tasks:** a SWE-bench Verified subset, or a smaller set of our own multi-step tasks.
- **Metrics:** task success, total and peak tokens, cost including cache effects, cache hit rate, number of `recall` calls (high means the filter is too aggressive), and latency added by scoring.

## Open questions for you

1. **Which agent setup should the design target?** A framework (LangGraph, OpenHands, smolagents, Claude Agent SDK) or a plain hand-written loop.
2. **How should relevance be scored?** Embeddings (cheap, weaker), a cross-encoder reranker such as Provence (better, about 400M parameters), or the agent model's own signals (best, but needs model internals).
3. **Is training in scope?** Fixed weights only, or should the post also cover learning the weights or the compressor (ACON-style guideline tuning, LLMLingua-2-style distillation)?
4. **Should the post include runnable code and benchmark numbers,** or stay a design and explainer piece?

## Proposed blog outline

1. The problem: a ReAct loop re-reads its whole history on every step (with a token-growth chart).
2. Why more context hurts: Lost in the Middle, distraction, context rot.
3. The baseline to beat: observation masking.
4. Scoring what matters: relevance to the current goal, recency, importance, redundancy.
5. Keep it reversible: placeholders and `recall`.
6. Don't break the cache.
7. The design end to end, with code.
8. How to evaluate it, and what to try next.
