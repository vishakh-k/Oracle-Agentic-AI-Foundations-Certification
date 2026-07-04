# Chatbot vs Workflow vs AI Agent

**Chatbot**: Answers what you ask

**Workflow**: Follows a predefined fixed sequence

**AI Agent**: Thinks and decides next steps dynamically

# --------------------------------------------------

# AI Agent

**AI Agent(LLM Based)** = LLM + Tools + Loop
 
**Goal-Directed**: Works toward objective

**Autonomous**: Decides next steps independently

**Tool-Using**: Calls APIs, databases, web search

**Iterative**: PERCEIVE → REASON → ACT → OBSERVE (loop)

**Key Point**: Wraps LLM in a reasoning-action loop, not just text generation

**Example Loop**: Query → Reason (use tool) → Act (call API) → Observe (get result) → Present answer

---

## Flight Booking Example

1. **Perceive**: "Book flight Austin to Zurich"
2. **Reason**: Use Flights tool to search
3. **Act**: search(Austin, Zurich, date)
4. **Observe**: 3 options - $620, $740, $890
5. **Reason**: Present options to user
6. **Answer**: Show flights list
