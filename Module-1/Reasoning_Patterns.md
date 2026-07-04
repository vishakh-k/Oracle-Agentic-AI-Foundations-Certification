# Major Reasoning Frameworks

## CoT — Chain-of-Thought

Breaks problems into sequential chain of intermediate reasoning steps before arriving at conclusion.

**Best for**: Math, logic, step-by-step analysis

---

## ReAct — Reasoning + Acting

Interleaves reasoning (Thought) with actions (Action) and observations. Agent uses intermediate reasoning to decide when and how to act.

**Best for**: Tool selection, multi-step tasks, external API calls

**Example Trace**:

```
User: Who directed Inception and what year?

Reason: I need to search for the director of Inception.
Action: search("Inception film director and year")
Observation: Christopher Nolan directed Inception (2010).
Reason (Again): I now have both pieces of information.
Final Answer: Inception was directed by Christopher Nolan, released in 2010.
```

**Why ReAct Works**:

- Makes agent logic transparent and debuggable
- External tool use grounds reasoning in real data, reducing hallucinations
- Interleaved format prevents model from making up answers
- Outperforms both CoT-only and action-only approaches on QA and decision-making

---

## ToT — Tree-of-Thoughts

Explores multiple reasoning branches simultaneously, like a search tree. Each 'thought' is evaluated before agent decides which branch to pursue.

**Best for**: Creative tasks, strategic planning, exploration
