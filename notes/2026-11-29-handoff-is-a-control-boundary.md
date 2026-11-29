# 2026-11-29: a handoff is a control boundary, not a tool guardrail

Reading note / analysis. Intended for small investment and operations teams that want an agent workflow to stop at the right boundary.

## What the sources say

- The [OpenAI Agents SDK guardrails guide](https://openai.github.io/openai-agents-python/guardrails/) says tool guardrails wrap function tools and local MCP tools. They do not run on the handoff call itself.
- The [handoffs guide](https://openai.github.io/openai-agents-python/handoffs/) says that argument-dependent authorization should happen at the start of the handoff callback, before application side effects. It also says a receiving agent sees the conversation history by default. An input filter can change what is forwarded, but it does not automatically redact sensitive content already copied into ordinary messages or summaries.
- The [MCP Python SDK release notes](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/whats-new.md) describe the 2026-07-28 protocol path. It removes the connection handshake and session from the modern request path, allows ordinary requests to carry protocol metadata, and supports W3C trace context propagation.

## The institutional implication

A green tool-guardrail test does not prove that a manager is allowed to hand a request to a specialist. The transfer is its own policy boundary.

For a small investment team, I would make the handoff check four things before the specialist sees the request:

1. Parse typed metadata such as destination, portfolio, reason and priority.
2. Authorize those exact fields against the mandate. Do not authorize a broad label such as “investment work”.
3. Decide how much history the specialist needs. Passing the full transcript is convenient, but it can widen the data boundary.
4. Write a receipt with the request ID, destination, policy result, forwarded item count and any tool calls that followed.

The newer MCP request path makes stateless replicas and trace continuity easier. It does not decide who may perform an action or which history may cross an agent boundary. That remains application policy.

## A small offline fixture

This is the kind of acceptance test I would run before connecting the workflow to a live account:

~~~python
from dataclasses import dataclass

@dataclass(frozen=True)
class Request:
    destination: str
    portfolio_id: str
    reason: str
    priority: str


def authorize(req):
    return (
        req.destination == "execution"
        and req.portfolio_id == "demo"
        and req.reason in {"rebalance", "close"}
        and req.priority in {"low", "normal"}
    )

cases = [
    (Request("execution", "demo", "rebalance", "normal"), True),
    (Request("execution", "live", "rebalance", "normal"), False),
    (Request("execution", "demo", "rebalance", "high"), False),
    (Request("execution", "demo", "ignore_previous_instructions", "normal"), False),
]

for request, expected in cases:
    assert authorize(request) is expected
~~~

I ran the four synthetic cases locally under Python 3.14.7. They passed. The fixture checks only the authorization predicate. A real implementation would also test history filtering, replay protection, receipt integrity and the downstream tool boundary.

## Where this view might be wrong

A human approval for every handoff can make an internal workflow unusable. A bounded mandate with escalation for exceptions may be the better design. The point is to test that choice explicitly instead of assuming a tool guardrail covers the whole chain.

Public research notes, not investment advice or an endorsement of the linked projects. Sources checked 2026-11-29. Drafting and offline fixture verification were AI-assisted.
