# Three Core Components of Every Agent

## 1. LLM — Agent's Brain

**What LLM Does**:

- Understands user intent from natural language
- Plans multi-step sequences to achieve goal
- Decides which tool to call and with what arguments
- Interprets tool results and determines next action
- Generates final response to user

**Capabilities & Tradeoffs**:

- Must reliably follow structured instructions
- Large context window preferred
- Strong reasoning improves complex tasks
- Each loop iteration = 1+ LLM API call
- Two-tier pattern: cheap routing model + capable reasoning model
- Newer models have chain-of-thought training for better reasoning

**Key Insight**: LLM is the reasoning core — selecting right model is more nuanced than picking highest benchmark score

---

## 2. Tools — Agent's Hands

**Tool Execution Flow**:

1. Agent Defines Tools (JSON schemas)
2. Agent Sends Tools to LLM (with user query)
3. LLM Decides (text or tool call)
4. Agent Executes Tool (your code runs it)
5. Agent Returns Results to LLM (back to loop)

**Tool Types**: API calls, database queries, code execution, file operations

**Critical Security Boundary**:

- LLM NEVER executes tools directly
- Agent emits structured request, app validates & executes
- MCP provides standardized way to connect LLMs with tools

**Key Insight**: Tools transform language model from text generator into actor — capable of reading & executing actions

---

## 3. Loop (Orchestration) — Agent's Nervous System

**Loop Management**: Runs Think-Act-Observe cycle. Knows when to continue, pause, or stop.

**Reasoning Strategy**: Applies Chain-of-Thought, ReAct, or other prompting frameworks to break goals into steps

**Memory Management**: Short-term scratchpad for current session + long-term for context/KBs

**Tool Routing**: Selects which tool to call, formats it, handles errors, feeds results back

**State Machine**: Tracks where agent is in plan. Detects completion, loops, failures.

**Safety & Guardrails**: Hard-coded policy rules that override reasoning when needed

**Key Insight**: Orchestration layer is the conductor — decides when to reason, which tool to call, and how results inform next step

---
