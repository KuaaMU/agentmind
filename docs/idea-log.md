# 💡 Idea Log — AgentMind

**Date:** 2026-05-11  
**Author:** CanMin Xu ([KuaaMU](https://github.com/KuaaMU))  
**Origin:** Extended brainstorm following AgentNomad concept

---

## Evolution of the Idea

### Stage 1: AgentNomad (Self-Migrating Agents)
Initial idea was about agents that can move between machines. After analysis, concluded this is essentially "SSH + state serialization" — not a strong enough differentiator.

### Stage 2: Agent Consciousness Framework
Expanded to "always-on consciousness" — agents that think when idle, have persistent memory, evolve over time. After research, found EvoAgentX (⭐2.9k), Promptbreeder, TextGrad, and dozens of papers proving this is a crowded space with no technical moat.

### Stage 3: Multi-Core Independent Evaluation (Current)
The breakthrough insight came from recognizing a fundamental flaw in single-agent self-reflection:

> "An agent reviewing its own work uses context that's already contaminated by its own reasoning. It's like a student grading their own exam."

The solution: **architecturally enforced context isolation** — multiple thinking cores, each with a deliberately curated context window, preventing cross-contamination of reasoning.

---

## The Core Insight

**Why single-agent reflection fails:**
1. The agent's reasoning chain creates commitment to a path
2. Full context pollutes the reflection with the same biases
3. The same model + same context = same blind spots

**Why multi-core with context isolation works:**
1. Critic sees only the result, not the reasoning → fresh eyes
2. Explorer sees only the task, not the existing solution → genuine alternatives
3. Each core's context is deliberately limited to prevent contamination

---

## Key Technical Decisions

1. **Not multi-agent debate** (shared context) — context isolation is the differentiator
2. **Not sub-agents** (inherit parent context) — each core has independent context
3. **The router is the innovation** — deciding what each core sees is the hard problem
4. **Cost management via model tiering** — strong model for Actor, cheaper models for Critic/Explorer

---

## Open Questions

1. Is "isolated context Critic" actually better than "full context self-reflection"? (Needs experiment)
2. How to determine the optimal context slice for each core?
3. Is 3-4x LLM cost justified by quality improvement?
4. How does this compare to Self-Consistency (same prompt, multiple samples)?

---

## Next Steps

1. Design minimal experiment to validate core hypothesis
2. Implement Context Router prototype
3. Run A/B comparison on coding tasks
