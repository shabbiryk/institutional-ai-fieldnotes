# Authorized tool catalogs need cache keys

Intended reader: a small investment, operations or research team that lets an agent discover and call tools.

The expensive part of a tool call is not always the call. It can be the catalogue that the model sees before it decides what to do. A proxy such as mcp-slim can reduce that catalogue by flattening schemas or discovering tools on demand. That is useful, but it adds a second control surface: the proxy now has to know which catalogue is valid for the current authorization state.

## What the sources say

The [MCP tools specification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx) says that the result of tools/list may vary with the authorization presented on the request. The [MCP authorization specification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/index.mdx) describes per-operation scope challenges and tells clients to retry with the new scopes while preserving the previous scope set.

FastMCP's [v4.2.6 release](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.6) separates events into a package and adds client-side CodeMode. The [mcp-slim discussion](https://github.com/PrefectHQ/fastmcp/discussions/6459) reports a v0.7.0 fix that preserves root-union contracts and validates calls before forwarding them. Those changes reduce two different failure modes: a provider may reject a large or awkward schema, while a flattened schema can lose the branch contract that makes an argument valid.

## The implication

A slimmed tool catalogue should be treated as a cache entry, not as a permanent description of the server. At minimum, its key should include the server identity, tool name, authorization scope set and a hash of the source schema. A scope upgrade or schema change should invalidate the entry. Applying a contract generated under one scope to a later call can create both false denials and false permissions.

This is a control problem that is easy to miss because the model may still produce a plausible tool call. The error appears as a missing tool, a stale branch hint or a local rejection that the user cannot explain. A smaller prompt can therefore make the workflow cheaper while making stale state harder to see.

## A small fixture I would run

Use one tool with a root union and two authorization states.

- Branch A requires 'id' and 'org'.
- Branch B requires 'slug' and 'org'.
- Scope 1 exposes the tool.
- Scope 2 exposes the tool with a narrower argument permission.

Run the four argument cases from the v0.7.0 discussion under both scope states: 'org' only, 'id + org', 'slug + org', and 'id + slug + org'. Add a scope upgrade between tools/list and tools/call, then repeat after changing the source schema without restarting the proxy.

The expected result is more specific than “the call succeeds.” The proxy should expose the catalogue allowed by the current scope, reject the under-specified and mutually exclusive cases locally, forward the valid branch, and rebuild its contract after the scope or schema hash changes.

## What to record

Record the server identity, tool name, scope set, schema hash, selected branch, arguments, local decision, forwarded request and final response. Keep the raw schema and the slimmed schema together for the fixture. A reviewable receipt should explain why a tool was visible and why a particular call was accepted or rejected.

## Where this view may be wrong

A cache may already be invalidated by a higher layer that is not visible in the proxy. The fixture also says nothing about the model's ability to choose the right branch. The useful next step is to test the boundary in the actual host and report the cases that differ from the source validator.

Public research note. This is a proposed fixture and design analysis, not an executed benchmark or a claim about a production deployment.

Sources: [MCP tools](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx), [MCP authorization](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/index.mdx), [FastMCP v4.2.6](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.6), [mcp-slim discussion #6459](https://github.com/PrefectHQ/fastmcp/discussions/6459).

Research collection and writing were AI-assisted. No private data or external credentials were used.
