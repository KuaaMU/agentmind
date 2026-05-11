# 🧠 AgentMind

**Multi-core independent evaluation with context isolation for AI agents**

> *"A single agent reviewing its own work is like a student grading their own exam. What if there were independent eyes — each seeing only what they need to see?"*

---

## 💡 The Problem

**Single-agent self-reflection is fundamentally flawed.**

When an agent completes a task and then reflects on its own work, it suffers from:
- **Confirmation bias** — the agent's reasoning chain has already "committed" to a path
- **Context contamination** — the full execution context pollutes the reflection
- **Blind spots** — the same model with the same context will miss the same errors

Current approaches (Reflexion, Self-Refine, self-reflection loops) all share this flaw: **the reviewer is the same entity as the actor, with the same context.**

This is like asking someone to proofread their own essay immediately after writing it — they'll miss the same mistakes they made while writing.

## 🎯 The Insight

**Context isolation enables genuine independent evaluation.**

What if the reviewer sees the *result* but not the *reasoning process*? What if there's an explorer that sees only the *task* but not the *existing solution*? What if each "thinking core" operates with a deliberately limited, curated context?

This isn't just "multiple agents" (CrewAI, AutoGen all do that). It's **architecturally enforced context isolation** — each core sees a different slice of reality, preventing cross-contamination of reasoning.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│              Task Router                     │
│   (curates context for each core)            │
└────────┬────────────┬────────────┬───────────┘
         │            │            │
    ┌────▼────┐  ┌────▼────┐  ┌────▼────┐
    │ Actor   │  │Critic   │  │Explorer │
    │ Core    │  │Core     │  │Core     │
    │         │  │         │  │         │
    │ Executes│  │Reviews  │  │Explores │
    │ the task│  │the result│ │alternatives│
    │         │  │         │  │         │
    │ FULL    │  │ RESULT  │  │ TASK    │
    │ context │  │ + task  │  │ ONLY    │
    │         │  │ (no     │  │ (no     │
    │         │  │ reasoning│ │ actor   │
    │         │  │ chain)  │  │ output) │
    └────┬────┘  └────┬────┘  └────┬────┘
         │            │            │
    ┌────▼────────────▼────────────▼────┐
    │          Meta-Synthesizer          │
    │   (integrates all perspectives)    │
    │   Sees: everything                 │
    └───────────────────────────────────┘
```

### The Four Cores

#### 🎬 Actor Core
- **Context**: Full (task + history + tools + environment)
- **Role**: Execute the task
- **Output**: Result + execution log

#### 🔍 Critic Core
- **Context**: Task description + Actor's result + constraints
- **Context ISOLATED from**: Actor's reasoning chain, intermediate steps, tool calls
- **Role**: Find errors, blind spots, quality issues
- **Output**: Issues found + improvement suggestions
- **Why it works**: Without seeing *how* the Actor thinks, the Critic evaluates *what* was produced — like a code reviewer seeing only the diff, not the author's thought process

#### 🧭 Explorer Core
- **Context**: Task description + constraints only
- **Context ISOLATED from**: Actor's result, Actor's approach, any existing solution
- **Role**: Find completely different approaches
- **Output**: Alternative solutions + identified blind spots
- **Why it works**: Forced to think from scratch, it finds solutions the Actor's context contaminated reasoning missed

#### 🧩 Meta-Synthesizer
- **Context**: Everything (all cores' outputs)
- **Role**: Integrate perspectives, resolve conflicts, make final decision
- **Output**: Final synthesized result

### Context Router (The Core Innovation)

```python
class ContextRouter:
    """
    The key technical challenge: deciding what each core sees.
    
    Design principles:
    - Critic sees WHAT was done, not HOW it was thought through
    - Explorer sees WHAT needs to be done, not WHAT others did
    - Synthesizer sees EVERYTHING
    - Each core gets enough context to be useful, not enough to be contaminated
    """
    
    def route(self, task, actor_output=None, explorer_output=None):
        actor_ctx = {
            "task": task.full_description,
            "history": task.conversation_history,
            "tools": task.available_tools,
            "environment": task.environment_state,
        }
        
        critic_ctx = {
            "task": task.description,
            "result": actor_output.result if actor_output else None,
            "constraints": task.constraints,
            "quality_criteria": task.quality_criteria,
            # INTENTIONALLY EXCLUDED:
            # - actor_output.reasoning_chain
            # - actor_output.tool_calls
            # - actor_output.intermediate_states
        }
        
        explorer_ctx = {
            "task": task.description,
            "constraints": task.constraints,
            # INTENTIONALLY EXCLUDED:
            # - actor_output (any)
            # - critic_output (any)
        }
        
        synthesizer_ctx = {
            "task": task.full_description,
            "actor": actor_output,
            "critic": critic_output,
            "explorer": explorer_output,
        }
```

## 🔬 Key Hypothesis

> **"A Critic with isolated context (result-only) catches more real errors than a self-reflecting agent with full context."**

This is testable. If validated, the entire framework has a foundation.

## 📊 How This Differs from Existing Work

| Approach | Context Isolation | Multiple Perspectives | Focus |
|----------|------------------|----------------------|-------|
| Self-Reflection (Reflexion) | ❌ Same context | ❌ Same model | Execution |
| Multi-Agent Debate | ❌ Shared context | ✅ Multiple agents | Debate/consensus |
| Self-Consistency | ❌ Same prompt | ✅ Multiple samples | Consensus |
| CrewAI / AutoGen | ❌ Shared context | ✅ Multiple agents | Task decomposition |
| **AgentMind** | **✅ Deliberate isolation** | **✅ Independent cores** | **Quality assurance** |

## 🔧 Technical Challenges

### 1. Context Routing Balance
- Too little context for Critic → meaningless criticism
- Too much context for Critic → context contamination
- This is a tunable hyperparameter that needs experimentation

### 2. Cost Management
- 3-4 LLM calls per task (Actor + Critic + Explorer + Synthesizer)
- Mitigation: Use smaller/cheaper models for Critic and Explorer
- The Synthesizer needs the strongest model

### 3. Critic Quality
- A Critic without enough context may produce noise
- Need to design the right "context slice" for effective criticism
- May need domain-specific context templates

### 4. Validation
- Must prove this is better than single-agent + multiple sampling
- Need benchmarks comparing: single-agent, multi-agent (shared context), AgentMind (isolated context)

## 📌 Use Cases

| Scenario | Why Multi-Core Helps |
|----------|---------------------|
| **Code review** | Actor writes code, Critic reviews with fresh eyes, Explorer suggests alternative approaches |
| **Research synthesis** | Actor summarizes findings, Critic checks for gaps, Explorer finds overlooked sources |
| **Decision making** | Actor proposes decision, Critic identifies risks, Explorer proposes alternatives |
| **Writing** | Actor drafts, Critic checks logic/facts, Explorer suggests different angles |
| **Debugging** | Actor fixes bug, Critic verifies fix doesn't break other things, Explorer suggests root causes |

## 🧪 MVP Experiment Plan

### Phase 1: Validate the Hypothesis
1. Take 50 coding tasks (from HumanEval, MBPP, or real GitHub issues)
2. Run 3 conditions:
   - **A**: Single agent, full context, self-reflection
   - **B**: Multi-agent debate (shared context)
   - **C**: AgentMind (isolated context Critic)
3. Measure: error detection rate, false positive rate, solution quality
4. **If C > A and C > B, proceed. If not, pivot.**

### Phase 2: Build the Framework
1. Context Router implementation
2. Core abstractions (Actor, Critic, Explorer, Synthesizer)
3. Integration with existing LLM providers
4. Benchmark suite

### Phase 3: Productize
1. `pip install agentmind`
2. Drop-in replacement for single-agent reflection
3. Configurable core count and context policies

## 📚 Related Work

### Academic Papers
- **Multi-Agent Debate** (Du et al., 2023) — Multiple agents debate, but share context
- **Self-Consistency** (Wang et al., 2023) — Multiple samples, same prompt
- **Reflexion** (Shinn et al., 2023) — Self-reflection, same context
- **Self-Refine** (Madaan et al., 2023) — Iterative self-improvement
- **Constitutional AI** (Bai et al., 2022) — Independent evaluator for alignment

### Open Source
- **EvoAgentX** (⭐2.9k) — Self-evolving agent framework
- **CrewAI** — Multi-agent orchestration (shared context)
- **AutoGen** — Multi-agent conversation (shared context)

### The Gap
No existing work focuses specifically on **context isolation as a mechanism for improving evaluation quality**. Multi-agent systems all share context. Self-reflection uses the same context. The "isolated critic" pattern is underexplored.

## 🤝 Contributing

This is an early-stage research idea. Contributions welcome:
- **Researchers**: Help validate the hypothesis with experiments
- **Engineers**: Help build the framework
- **Thinkers**: Challenge the assumptions, find flaws

## 📄 License

MIT

---

*Created by [CanMin Xu (KuaaMU)](https://github.com/KuaaMU) — 2026-05-11*

*Inspired by the observation that "a single agent reviewing itself is like a student grading their own exam."*
