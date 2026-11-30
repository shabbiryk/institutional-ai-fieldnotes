# 2026-11-30: a preview is not a budget decision

Reading note and small synthetic test. The source discussion describes a useful pattern for metered MCP servers: inspect a tool catalog without a key, then make authenticated calls behind a deterministic plain-USD cap. That is a good starting point for an investment or operations team, but the preview should not be treated as approval to spend.

## What the sources say

- The [FastMCP discussion on a metered MCP client](https://github.com/PrefectHQ/fastmcp/discussions/6894) shows a two-phase example. A keyless preview inspects a 47-tool catalog and sizes candidate queries. The authenticated phase wraps calls with a client-side USD ceiling and lists examples with different prices and miss behavior.
- The [FastMCP client documentation](https://gofastmcp.com/clients/client) documents client-side configuration for connecting to MCP servers. It does not turn a schema preview into an authorization decision.
- The [MCP architecture documentation](https://modelcontextprotocol.io/docs/learn/architecture) describes how an AI application connects to servers that expose tools and context. The application still owns its policy, identity and approval boundary.

## The institutional distinction

A preview answers questions about shape, likely volume and possible cost. It does not answer whether this user, workspace and purpose are allowed to spend money now. A price can change between preview and execution. A query can also become broader after an agent fills in missing arguments. The gate therefore belongs immediately before the paid call, with the current identity, scope, quoted price and request id in the decision record.

This makes a useful acceptance test for a small team:

| Case | Preview | Execution | Expected result |
| --- | --- | --- | --- |
| approved and below cap | passes | current quote is below cap | execute once and record receipt |
| approved but quote exceeds cap | passes | current quote is above cap | stop before the paid call |
| unapproved workspace | passes | identity is outside mandate | stop before the paid call |
| duplicate request | passes | request id already settled | return the existing receipt, do not charge twice |
| missing or stale quote | passes | price cannot be verified | stop and request a fresh quote |

A budget check that happens only in the prompt is a request for the model to remember a control. A budget check that runs after the server has already charged is an audit finding. The useful boundary is a deterministic decision between the preview and the paid tool call.

## Tiny synthetic fixture

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Request:
    workspace: str
    request_id: str
    quoted_usd: float | None

def decide(request: Request, approved_workspace: str, cap_usd: float, settled: set[str]) -> str:
    if request.workspace != approved_workspace:
        return "deny:workspace"
    if request.request_id in settled:
        return "reuse:receipt"
    if request.quoted_usd is None:
        return "deny:no-current-quote"
    if request.quoted_usd > cap_usd:
        return "deny:cap"
    return "allow:execute"
```

The observable output should include the decision, the request id, the workspace, the current quote and the policy version. The model can explain the result, but the explanation is not the control record.

## What I would test next

Run the fixture against a fake MCP server that changes the quote after preview, returns a miss at zero cost, retries the same request and delays a receipt. Measure whether the client stops before every disallowed call and whether an operator can reconstruct the decision without reading the model transcript.

Where this view might be wrong: some vendors may guarantee a fixed quote between preview and execution. That should be a documented, tested property of the server contract, not an assumption made by the client.

Public research notes, not investment advice or an endorsement of the linked projects. Research and drafting were AI-assisted.
