# 📚 Technical References & Optimization Strategies

## Part 1: Context Caching & Token Optimization

The multi-core architecture costs 3-4x more LLM calls. The key to making it viable is **maximizing cache hit rates** so that shared context is only paid for once.

### Provider-Level Caching

| Provider | Feature | Discount | Docs |
|----------|---------|----------|------|
| **Anthropic** | Prompt Caching | 90% off cached input tokens | [docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) |
| **Google Gemini** | Context Caching | ~75% off cached tokens | [docs](https://ai.google.dev/gemini-api/docs/caching) |
| **OpenAI** | Automatic Prefix Caching | 50% off cached input tokens | [docs](https://platform.openai.com/docs/guides/prompt-caching) |

**Key insight for AgentMind:** All cores share a common prefix (task description, system instructions, constraints). By structuring prompts so that shared content comes first, the provider's KV cache kicks in automatically. The per-core differentiation (what each core sees) goes at the end.

```
[SHARED PREFIX - cached]          [PER-CORE - unique]
System instructions                Critic's specific instructions
Task description                   "Review this result only: ..."
Constraints                        "Do not see the reasoning chain..."
Quality criteria
```

### Open Source Cache-Aware Orchestration

| Project | Stars | Key Feature | Relevance |
|---------|-------|-------------|-----------|
| [agentcache](https://github.com/masteragentcoder/agentcache) | 5 | Fork subagents sharing cached prefixes. 80-99% cache rates. Cache-break detection. | ⭐⭐⭐ Directly applicable |
| [Marconi](https://github.com/ruipeterpan/marconi) | 57 | Prefix caching for hybrid LLMs. MLSys '25 Outstanding Paper. | ⭐⭐⭐ Proven approach |
| [mini-infer](https://github.com/psmarter/mini-infer) | 213 | Paged KV cache, continuous batching, prefix caching. | ⭐⭐ Reference implementation |
| [n8loom](https://github.com/N8python/n8loom) | 78 | Tree-based prefix cache for branching LLM generations. | ⭐⭐ Tree structure for multi-core |
| [PATCH](https://github.com/newsbruno/patch) | 1 | Latent context patching — compresses prompts into reusable semantic prefixes. | ⭐ Novel approach |
| [token-lens](https://github.com/stephenlthorn/token-lens) | 3 | Finds token waste, repeated context, and prompt compression opportunities. | ⭐ Debugging tool |

### AgentMind Caching Strategy

```
Step 1: Structure prompts with shared prefix first
Step 2: Use provider prompt caching (Anthropic/Gemini/OpenAI)
Step 3: Use agentcache-style fork patterns for sub-cores
Step 4: Microcompaction — trim stale context between rounds
Step 5: Cache-break detection — monitor and fix cache misses
```

**Target: 70-90% cache hit rate across cores.**

This means the effective cost multiplier is not 3-4x, but closer to **1.3-1.8x** — a manageable overhead for significantly better evaluation quality.

---

## Part 2: Multi-Model Debate & Round Table

### Academic Foundation

| Paper | Venue | Key Finding |
|-------|-------|-------------|
| **Mixture of Agents** (Wang et al., 2024) | ArXiv | Multiple LLMs collaborating outperform any single model. Proposes layered architecture with proposer + aggregator roles. |
| **Multi-Agent Debate** (Du et al., 2023) | ArXiv | Multiple LLMs debating improves factuality and reasoning. But uses shared context. |
| **Improving Factuality via Multi-Agent Debate** (Liang et al., 2023) | ArXiv | Debate reduces hallucination in long-form generation. |
| **LLM-Blender** (Jiang et al., 2023) | ACL'23 | Ensemble of LLMs with pairwise comparison + ranking. |
| **Self-Consistency** (Wang et al., 2023) | ICLR'23 | Multiple samples from same model improve reasoning. |
| **Collaborative Agent Reasoning** | Various | Multiple agents with different roles (planner, executor, verifier). |

### Open Source Implementations

| Project | Stars | What It Does |
|---------|-------|-------------|
| [moa-groq](https://github.com/raymondbernard/moa-groq) | 9 | Mixture of Agents implementation on Groq |
| [llmonpy](https://github.com/llmonpy/llmonpy) | 8 | Python library for mixture-of-agents response generators |
| [MoA-local](https://github.com/Maryam-Nasseri/MoA-local) | 6 | Simplified MoA workflow for local LLMs |
| [Model-Council](https://github.com/naylinnaungHoodedu/Model-Council) | 1 | Multi-model AI orchestration for ensemble reasoning |

### AgentMind's "Round Table" — What's Different

**Existing MoA/Debate:** All models share the same context → homogenization, groupthink.

**AgentMind Round Table:** Each core has an **isolated context slice** → genuine diversity of perspective.

```
Traditional MoA:
  Model A (full context) → Opinion A
  Model B (full context) → Opinion B  ← Same context = similar opinions
  Model C (full context) → Opinion C
  
AgentMind Round Table:
  Actor (full context) → Result
  Critic (result-only, no reasoning) → Independent critique  ← Different context = different perspective
  Explorer (task-only, no result) → Fresh approach            ← Truly independent
  Synthesizer (all perspectives) → Final decision
```

---

## Part 3: Knowledge Freshness (RAG & Search)

### The Problem
LLMs have stale knowledge. Current RAG/search solutions have quality issues:
- Search results are often shallow or irrelevant
- Coverage is incomplete
- Quality varies wildly

### Potential Optimizations

| Approach | Description | Reference |
|----------|-------------|-----------|
| **Multi-source retrieval** | Query multiple search engines/databases, merge results | Standard RAG practice |
| **Agentic RAG** | Agent decides when/how to search, evaluates result quality before using | DSPy RAG patterns |
| **Query decomposition** | Break complex questions into multiple focused searches | Chain-of-Thought + RAG |
| **Result verification** | Cross-check search results against multiple sources | Fact-checking pipelines |
| **Temporal filtering** | Prioritize recent results for time-sensitive queries | Custom retriever logic |
| **Domain-specific databases** | Use specialized APIs (arxiv, GitHub, PubMed) instead of generic search | Tool-specific retrieval |

### AgentMind's Approach: "Search Core"

Add a dedicated **Retrieval Core** that:
1. Receives only the task description (not other cores' outputs)
2. Decomposes the search into multiple sub-queries
3. Searches across multiple sources (web, arxiv, GitHub, domain DBs)
4. Evaluates and filters results for quality and relevance
5. Provides curated, verified context to other cores

This is essentially a **search-specialist core** with the same context isolation principle.

---

## Part 4: Cost-Effective Multi-Core via Reverse Proxy

### The Idea
Use free/cheap web-based models (via reverse proxy or official web interfaces) for less critical cores:
- **Actor Core**: Use strongest API model (Claude/GPT-4) — needs full capability
- **Critic Core**: Use free web model (Gemini web, Claude web) — needs fresh eyes, not maximum intelligence
- **Explorer Core**: Use free web model — needs different perspective, not maximum intelligence
- **Synthesizer**: Use strongest API model — needs integration capability

### Cost Structure
```
Current (all API):  4 calls × $0.01-0.05 = $0.04-0.20 per task
Optimized:          2 API calls × $0.01-0.05 + 2 free calls = $0.02-0.10 per task
With caching:       1.3-1.8x × optimized cost = $0.03-0.18 per task
```

### Benefits of Web Model Reverse Proxy
1. **Cost**: Free or near-free for Critic/Explorer cores
2. **Diversity**: Different models provide genuinely different perspectives
3. **Freshness**: Web models may have more recent training data
4. **Built-in tools**: Web interfaces often include search, code execution, etc.

### Risks
1. **Rate limits**: Web interfaces have usage caps
2. **Reliability**: Web proxies can break
3. **Quality**: Free models may not be good enough for meaningful critique
4. **Ethics**: Using web interfaces via reverse proxy may violate ToS

---

## Part 5: Implementation Priorities

### Phase 1: Validate Core Hypothesis
- Test: "Isolated-context Critic finds more errors than full-context self-reflection?"
- Use: 50 coding tasks, 3 conditions (self-reflection, shared-context debate, isolated-context critique)
- Models: Use API models for fair comparison
- Metric: Error detection rate, false positive rate, solution quality

### Phase 2: Optimize Caching
- Structure prompts with shared prefix
- Implement provider-level prompt caching
- Use agentcache patterns for fork management
- Target: 70-90% cache hit rate

### Phase 3: Multi-Model Round Table
- Add model diversity (different models for different cores)
- Implement consensus mechanism
- Test with web model reverse proxy for cost savings

### Phase 4: Add Search Core
- Dedicated retrieval core with context isolation
- Multi-source search with quality filtering
- Temporal awareness for time-sensitive queries

---

## References

### Academic Papers
1. Wang et al., "Mixture-of-Agents: Enhancing LLM Capabilities through Collaboration" (2024)
2. Du et al., "Improving Factuality and Reasoning via Multi-Agent Debate" (2023)
3. Liang et al., "Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate" (2023)
4. Jiang et al., "LLM-Blender: Ensembling Large Language Models with Pairwise Ranking and Generative Fusion" (ACL 2023)
5. Wang et al., "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (ICLR 2023)
6. Marconi: Prefix Caching for the Era of Hybrid LLMs (MLSys 2025 Outstanding Paper)

### Key Open Source
- [agentcache](https://github.com/masteragentcoder/agentcache) — Cache-aware multi-agent orchestration
- [EvoAgentX](https://github.com/EvoAgentX/EvoAgentX) — Self-evolving agent framework
- [n8loom](https://github.com/N8python/n8loom) — Tree-based prefix cache
- [moa-groq](https://github.com/raymondbernard/moa-groq) — Mixture of Agents

---

*This document is continuously updated as research progresses.*
