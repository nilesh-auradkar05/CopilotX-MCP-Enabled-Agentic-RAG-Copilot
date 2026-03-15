# Tool-Calling Agents

Tool-calling agents are LLM-powered systems that can interact with external tools and APIs to accomplish tasks. Unlike simple chatbots that only generate text, agents can take actions — querying databases, calling APIs, executing code, and reasoning about the results.

## ReAct Pattern

The ReAct (Reasoning + Acting) pattern is the most widely used approach for tool-calling agents. In each step, the agent:

1. Thinks: Reasons about what to do next based on the current state
2. Acts: Selects and calls a tool with specific arguments
3. Observes: Processes the tool's response
4. Repeats: Continues until the task is complete or a maximum step count is reached

This think-act-observe loop allows agents to decompose complex tasks into manageable steps and adapt their strategy based on intermediate results.

## Structured Tool Definitions

Modern LLMs like Claude and GPT-4 support structured tool definitions using JSON Schema. Each tool is defined with a name, description, and parameter schema. The LLM outputs structured tool calls that can be parsed deterministically — no regex needed.

Example tool definition:
```json
{
    "name": "search_database",
    "description": "Search the product database by keyword",
    "parameters": {
        "type": "object",
        "properties": {
            "query": {"type": "string"},
            "limit": {"type": "integer", "default": 5}
        },
        "required": ["query"]
    }
}
```

## Safety Bounds

Production agents need safety mechanisms:
- Maximum step limits to prevent infinite loops
- Token budgets to control costs
- Sandboxed execution for code tools
- Human-in-the-loop for high-stakes actions
- Input validation on tool arguments

## Evaluation

Agent evaluation requires metrics beyond simple accuracy:
- Tool selection accuracy: Does the agent pick the right tool?
- Argument correctness: Are the tool arguments valid?
- Task completion rate: Does the agent achieve the goal?
- Efficiency: How many steps does it take?
- Cost: What is the total token usage?

These metrics should be tracked in CI/CD pipelines with minimum threshold gates.
