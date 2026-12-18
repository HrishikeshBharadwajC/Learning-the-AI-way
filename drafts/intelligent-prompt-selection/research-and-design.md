# Intelligent prompt selection in a ReAct loop

Research notes and an initial design. Draft for the blog post. Not published on the site.

## Reframe (18 Dec 2026)

The filter's main job is selecting which parts of a **large system prompt** (rules, policies, procedures, examples, reference material) go into each model call of a ReAct loop. Trimming tool output is out of scope. Sections 1–6 below are kept as related work. The research that drives the current design is in section 0, and the current design and study plan are in the Part 1 draft: `posts/prompt-filter-for-large-system-prompts.md`.

### 0. Large system prompts: research that drives the design

- **IFScale** (Jaroslawicz et al., 2025). 20 models, up to 500 simultaneous instructions. The best model reaches only about 68% accuracy at 500, with a bias toward earlier instructions. [arXiv:2507.11538](https://arxiv.org/abs/2507.11538)
- **ManyIFEval** (Harada et al., Findings of EMNLP 2025). The chance of satisfying all instructions falls quickly as their number grows (the "curse of instructions"). [arXiv:2509.21051](https://arxiv.org/abs/2509.21051)
- **Prompt Design at Scale** (2026). Rule count from 10 to 160. Perfect-response rate is zero by 80 rules for every model, format and placement, and placement effects are model-specific. [arXiv:2607.19257](https://arxiv.org/abs/2607.19257)
- **ITR: Dynamic System Instructions and Tool Exposure** (2026). Retrieves system-prompt fragments and tools per step, with always-on safety overlays and confidence-gated fallbacks. Reports a 95% drop in per-step tokens and 70% lower episode cost on its own benchmark. The closest prior work. [arXiv:2602.17046](https://arxiv.org/abs/2602.17046), [code](https://github.com/uriafranko/ITR)
- **Signals and Queries** (2026). Selects which policies go in the prompt each turn, using a small per-policy classifier trained on LLM-generated signals and anti-signals. Compared against an LLM-judge ranker that needs about 36 calls per turn on a 36-policy benchmark. [arXiv:2610.29326](https://arxiv.org/abs/2610.29326)
- **What Makes Good In-Context Examples for GPT-3?** (Liu et al., 2021). Select few-shot examples by similarity to the input. [arXiv:2101.06804](https://arxiv.org/abs/2101.06804)
- **Skills evidence:** catalogue costs about 50–100 tokens per skill ([agentskills.io](https://agentskills.io/)). Triggering varies by model: 40 of 40 audits versus 0 of 40 with the same skills ([arXiv:2609.29454](https://arxiv.org/abs/2609.29454)). Similar descriptions trigger interchangeably ([O'Reilly](https://www.oreilly.com/radar/agent-skills-work-but-the-research-shows-most-teams-are-building-them-wrong/)). "Skill description osmosis", with regressions offsetting 59% of gains ([arXiv:2607.22520](https://arxiv.org/abs/2607.22520)). 43 of 46 context-overhead failures come from skill bodies ([arXiv:2608.11888](https://arxiv.org/abs/2608.11888)). Tool selection degrades past 30–50 tools ([Anthropic tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)).
- **τ-bench / τ²-bench.** Tool-using agents bound by long natural-language policy documents. In the original, violating a policy scores zero. [arXiv:2406.12045](https://arxiv.org/abs/2406.12045)

*Source caveat:* the 2026 papers were checked against search results only, because arxiv.org is blocked from this environment.

## The original problem statement (tool output, now related work)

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

## Current design (summary)

The full write-up is in the Part 1 draft. In short:

- **Sections:** the system prompt is authored as sections with metadata (`kind`, `tools`, `requires`, `pinned`).
- **Query:** the current situation: latest user message, latest thought, last action and an excerpt of its result, and an optional `focus`.
- **Score:** relevance (pluggable: embeddings or Jev Noul per section) + prior by kind + tool link + stickiness.
- **Thresholds by kind:** low for policies and rules (recall first), top 1–2 for examples, budget-filled for reference material.
- **Dependencies:** each selected section pulls in what it `requires`.
- **Action guard:** after the model proposes an action, any sections linked to that tool that weren't shown trigger one re-run with them added.
- **Layout:** stable pinned core at the top (cached), then the append-only history (cached), then a small per-step guidance block that is never saved to history.
- **Fallback:** a section-title index plus a `read_guidance(id)` tool.
- **Audit:** every step logs which sections were selected, their scores and why.

## Study (current)

- **Arms:** A full prompt (no filter), B skills (each section as a skill), C filter + embeddings, D filter + Jev, E hybrid.
  - The masking arm was dropped, since tool output is now out of scope.
  - The skills arm replaces it as the alternative the post argues against.
- **Tasks:** τ²-bench, a synthetic rule-scaling suite (20 → 500 conditional rules with known triggers), and a coding suite under a large conventions guide.
- **Metrics:** success, policy violations, pass^k, triggered-rule compliance, false application, selection recall and precision, run-to-run consistency of what's selected or loaded, system-prompt tokens per step, cost including the scorer, cache hit rate, latency, action-guard and `read_guidance` rates.
- **Jev limits:** 64 questions and about 120K characters per call. Pin the version. Data exposure caveat.

## Decided so far

- **Target framework:** LangGraph.
- **Scorers:** System 1 (Jev) and hosted embeddings, against no filter.
- **Arms:** five.
- **Format:** a two-part series.

## Open questions

1. **Agent model:** which LLM runs the agent?
2. **Run budget:** how many tasks per suite?
3. **Coding suite:** keep it, or replace it with a second policy-heavy suite?
