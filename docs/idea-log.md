# 💡 Idea Log — AgentMind

**Date:** 2026-05-11  
**Author:** CanMin Xu ([KuaaMU](https://github.com/KuaaMU))  
**Origin:** Extended brainstorm + real-world practice validation

---

## Evolution of the Idea

### Stage 1: AgentNomad (Self-Migrating Agents)
Initial idea about agents moving between machines. Concluded: essentially "SSH + state serialization" — not a strong differentiator.

### Stage 2: Agent Consciousness Framework
Expanded to "always-on consciousness." After research, found EvoAgentX (⭐2.9k), Promptbreeder, TextGrad — crowded space with no technical moat.

### Stage 3: Multi-Core Independent Evaluation (Current)
The breakthrough insight: **context isolation as a mechanism for genuine independent evaluation.**

---

## The Core Insight: Context Contamination

**Why single-agent reflection fails:**
1. The agent's reasoning chain creates commitment to a path
2. Full context pollutes the reflection with the same biases
3. The same model + same context = same blind spots

**Origin of the insight — real practice:**
> "When I'm making decisions or reviewing proposals, I like to have multiple models review each other's solutions until all parties agree. But doing this manually is tedious. I thought of a 'round table' concept. However, from an LLM agent's perspective, the round table can't have everyone sharing the same information — that leads to mutual contamination and homogenization. So I needed beneficial mechanisms, which led to the 'core' concept."

This is validated by real usage: manually running multi-model consensus already works in practice. The question is how to automate it while preserving context independence.

---

## The Round Table Problem

### What works in practice (manual):
1. Send task to Model A → get Solution A
2. Send Solution A to Model B → get Critique B
3. Send Critique B back to Model A → get Revised Solution A
4. Repeat until consensus

### Why this doesn't scale:
- Manual process is tedious
- Models share context → homogenization over rounds
- No architectural guarantee of independence

### AgentMind's solution:
- Architecturally enforced context isolation
- Each core sees only what it needs
- Automated round table with independence guarantees

---

## Key Technical Challenges Identified

### 1. Context Routing (The Hard Problem)
- How much context does each core need?
- Too little → meaningless evaluation
- Too much → context contamination
- This is a tunable hyperparameter requiring experimentation

### 2. Token Cost (3-4x overhead)
- Each core needs a separate LLM call
- Solution: Provider-level caching + shared prefix optimization
- Target: 70-90% cache hit rate → effective cost 1.3-1.8x

### 3. Cache Hit Rate Optimization
- Structure prompts with shared prefix first
- Use Anthropic/Gemini/OpenAI prompt caching
- Use agentcache-style fork patterns
- Monitor with cache-break detection

### 4. Knowledge Freshness
- LLMs have stale knowledge
- Need search/retrieval integration
- Problem: current search quality is inconsistent
- Solution: Dedicated Retrieval Core with quality filtering

### 5. Multi-Model Diversity
- Different models = genuinely different perspectives
- Can use free web models for Critic/Explorer cores
- Reduces cost while increasing perspective diversity
- Future: reverse-proxy web interfaces for free cores

---

## What Makes This Different from Existing Work

| Existing Work | What They Do | What's Missing |
|--------------|-------------|----------------|
| Multi-Agent Debate | Multiple agents debate | Shared context → homogenization |
| Mixture of Agents | Multiple LLMs collaborate | No context isolation |
| EvoAgentX | Self-evolving workflow | Single-context evaluation |
| Reflexion | Self-reflection | Same context → confirmation bias |
| agentcache | Cache-aware forking | No multi-perspective evaluation |

**AgentMind's unique position: Context-isolated multi-core evaluation with cache optimization.**

---

## Open Questions

1. Is "isolated context Critic" actually better than "full context self-reflection"? (Needs experiment)
2. How to determine the optimal context slice for each core?
3. Is 3-4x LLM cost justified by quality improvement?
4. Can cache optimization reduce effective cost to < 2x?
5. Does model diversity (different LLMs for different cores) help or hurt?
6. How to implement consensus mechanism across cores?
