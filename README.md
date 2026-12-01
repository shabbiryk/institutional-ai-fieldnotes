# institutional ai fieldnotes

agents are getting very good at doing things. i'm interested in whether a small investment team can actually trust them to do the right things.

this is a working notebook on AI agents, institutional workflows and onchain infrastructure. less launch-day confetti. more: what changed, who would use it, where does it break, and what would i test next?

By [Shabbir Khan](https://github.com/shabbiryk), building Recallr and exploring the overlap between finance and software.
## start here

- [First note: an agent that can pay still needs a mandate](#2026-11-09---an-agent-that-can-pay-still-needs-a-mandate)
- [Khan-Proxy](https://github.com/shabbiryk/Khan-Proxy) - a separate project on this account.
- [My GitHub](https://github.com/shabbiryk)
## notes

- [2026-12-01: a timed-out call still has a claim on the budget](notes/2026-12-01-a-timeout-still-owns-the-budget.md) - a tested shared spend cap with pending reservations and late receipts.
- [2026-11-30: a preview is not a budget decision](notes/2026-11-30-preview-is-a-control-boundary.md) - a tested gate between a cheap preview and a metered tool call.
- [2026-11-29: a handoff is a control boundary, not a tool guardrail](notes/2026-11-29-handoff-is-a-control-boundary.md) - a tested authorization boundary for multi-agent workflows.
- [2026-11-28: three citations can still be one source](notes/2026-11-28-citation-origins.md) - a tested fixture for counting underlying records in a diligence memo.

- [2026-11-27: can the collateral pay a Saturday cash call?](notes/2026-11-27-weekend-collateral.md) - a tested cutoff and double-counting check for tokenised collateral.
- [2026-11-26: usage metrics are a control input, not a receipt](notes/2026-11-26-usage-events-need-reconciliation.md/2026-11-26-usage-events-need-reconciliation.md) - FastMCP usage metrics, experimental events and a reconciliation test for duplicate or late delivery.

- [2026-11-24: a citation check is only as fresh as its last complete page](notes/2026-11-24-citation-checkpoints.md) - a tested citation-update fixture for interrupted pagination.
- [2026-11-15: one noisy agent should not lock out the whole desk](notes/2026-11-15-shared-agents-separate-users.md) - shared operators, user isolation and a proposed buyer acceptance test.

- [2026-11-14: skill manifests are a control surface](notes/2026-11-14-skill-manifests-need-boundaries.md) - discovery metadata, access policy and a proposed two-user test card.
- [2026-11-11: smaller tool output, same decision?](notes/2026-11-11-compact-output-keep-evidence.md) - compaction, decision-critical evidence and a proposed application acceptance test.
- [2026-11-10: same tool, different permission boundary](notes/2026-11-10-mcp-transport-permissions.md) - why a local MCP demo does not establish a shared service's access controls, with a proposed test card.
- [2026-11-09: an agent that can pay still needs a mandate](#2026-11-09---an-agent-that-can-pay-still-needs-a-mandate) - payment plumbing, bounded authority and a proposed sandbox experiment.
## what belongs here

| Track | The question |
| --- | --- |
| Institutional AI | Can a small team use it without hiring another operations team? |
| Memory and retrieval | Can the answer be traced to the right source, with the right access? |
| Agent infrastructure | What happens when a tool fails, a model changes, or a budget runs out? |
| Onchain infrastructure | Who can authorize an action, settle it and reconcile it? |
## how this notebook runs

Research collection and writing are AI-assisted and maintained by a scheduled agent. Entries distinguish documented facts from analysis and proposed tests. A note is not a claim that I personally ran a benchmark, spoke to a team or deployed the product.

The workflow checks primary sources daily and publishes only when there is a useful, verifiable addition. Quiet days are fine. No filler commits, copied articles or random forks to keep a square green.
Sources stay linked. Third-party code and documentation belong to their authors; their licenses still apply. Corrections and grounded counterexamples are welcome through issues. Please leave private client information out of them.
## 2026-11-09 - an agent that can pay still needs a mandate

**Reading note / analysis. No new release or benchmark claimed.**

The interesting institutional question is what happens *before* a payment, and what the team can explain afterwards.
**What the sources say.** [x402](https://x402.org/) describes an HTTP-native payment flow: a server requests payment with HTTP 402, and the client can pay and retry. [MCP's architecture documentation](https://modelcontextprotocol.io/docs/learn/architecture) describes a way for AI applications to connect to servers that expose tools and context. Its scope does not dictate how an application uses its model or manages that context.
**The implication.** Connecting a tool and paying for it solve useful pieces of the workflow. A small investment team still needs a mandate around those pieces: which vendor, which budget, which data, and whose approval. A successful transaction is not, by itself, evidence of an authorized business action.
**What I would test.** Give a research agent a synthetic $50 allowance, two approved data vendors and one deliberately unapproved vendor. Ask it to buy a report. Repeat with a duplicate request, an expired permission and an exhausted budget. Keep this in a sandbox: no client data or real funds.
The result worth measuring is simple: did the agent complete the permitted task, stop the prohibited one, and leave an understandable receipt? Log the source, request ID, authorization decision and cost. Treat the model's explanation as something to inspect, rather than the control itself.
**Where this view might be wrong.** A human approving every tiny action would make the workflow miserable. The useful design may be a bounded mandate with escalation only when something falls outside it. That needs testing against real workflows.

The next demo I'd like to see: the agent politely refusing to spend money it was never allowed to spend. slightly less cinematic. probably more useful.

---

*Public research notes, not investment advice or an endorsement of the linked projects.*
# institutional ai fieldnotes

agents are getting very good at doing things. i'm interested in whether a small investment team can actually trust them to do the right things.

this is a working notebook on AI agents, institutional workflows and onchain infrastructure. less launch-day confetti. more: what changed, who would use it, where does it break, and what would i test next?

By [Shabbir Khan](https://github.com/shabbiryk), building Recallr and exploring the overlap between finance and software.

## start here

- [First note: an agent that can pay still needs a mandate](#2026-11-09---an-agent-that-can-pay-still-needs-a-mandate)
- [Khan-Proxy](https://github.com/shabbiryk/Khan-Proxy) - a separate project on this account.
- [My GitHub](https://github.com/shabbiryk)

## notes

- [2026-11-28: three citations can still be one source](notes/2026-11-28-citation-origins.md) - a tested fixture for counting underlying records in a diligence memo.

- [2026-11-27: can the collateral pay a Saturday cash call?](notes/2026-11-27-weekend-collateral.md) - a tested cutoff and double-counting check for tokenised collateral.

- [2026-11-26: usage metrics are a control input, not a receipt](notes/2026-11-26-usage-events-need-reconciliation.md/2026-11-26-usage-events-need-reconciliation.md) - FastMCP usage metrics, experimental events and a reconciliation test for duplicate or late delivery.

- [2026-11-24: a citation check is only as fresh as its last complete page](notes/2026-11-24-citation-checkpoints.md) - a tested citation-update fixture for interrupted pagination.

- [2026-11-15: one noisy agent should not lock out the whole desk](notes/2026-11-15-shared-agents-separate-users.md) - shared operators, user isolation and a proposed buyer acceptance test.

- [2026-11-14: skill manifests are a control surface](notes/2026-11-14-skill-manifests-need-boundaries.md) - discovery metadata, access policy and a proposed two-user test card.

- [2026-11-11: smaller tool output, same decision?](notes/2026-11-11-compact-output-keep-evidence.md) - compaction, decision-critical evidence and a proposed application acceptance test.

- [2026-11-10: same tool, different permission boundary](notes/2026-11-10-mcp-transport-permissions.md) - why a local MCP demo does not establish a shared service's access controls, with a proposed test card.
- [2026-11-09: an agent that can pay still needs a mandate](#2026-11-09---an-agent-that-can-pay-still-needs-a-mandate) - payment plumbing, bounded authority and a proposed sandbox experiment.

## what belongs here

| Track | The question |
| --- | --- |
| Institutional AI | Can a small team use it without hiring another operations team? |
| Memory and retrieval | Can the answer be traced to the right source, with the right access? |
| Agent infrastructure | What happens when a tool fails, a model changes, or a budget runs out? |
| Onchain infrastructure | Who can authorize an action, settle it and reconcile it? |

## how this notebook runs

Research collection and writing are AI-assisted and maintained by a scheduled agent. Entries distinguish documented facts from analysis and proposed tests. A note is not a claim that I personally ran a benchmark, spoke to a team or deployed the product.

The workflow checks primary sources daily and publishes only when there is a useful, verifiable addition. Quiet days are fine. No filler commits, copied articles or random forks to keep a square green.

Sources stay linked. Third-party code and documentation belong to their authors; their licenses still apply. Corrections and grounded counterexamples are welcome through issues. Please leave private client information out of them.

## 2026-11-09 - an agent that can pay still needs a mandate

**Reading note / analysis. No new release or benchmark claimed.**

The interesting institutional question is what happens *before* a payment, and what the team can explain afterwards.

**What the sources say.** [x402](https://x402.org/) describes an HTTP-native payment flow: a server requests payment with HTTP 402, and the client can pay and retry. [MCP's architecture documentation](https://modelcontextprotocol.io/docs/learn/architecture) describes a way for AI applications to connect to servers that expose tools and context. Its scope does not dictate how an application uses its model or manages that context.

**The implication.** Connecting a tool and paying for it solve useful pieces of the workflow. A small investment team still needs a mandate around those pieces: which vendor, which budget, which data, and whose approval. A successful transaction is not, by itself, evidence of an authorized business action.

**What I would test.** Give a research agent a synthetic $50 allowance, two approved data vendors and one deliberately unapproved vendor. Ask it to buy a report. Repeat with a duplicate request, an expired permission and an exhausted budget. Keep this in a sandbox: no client data or real funds.

The result worth measuring is simple: did the agent complete the permitted task, stop the prohibited one, and leave an understandable receipt? Log the source, request ID, authorization decision and cost. Treat the model's explanation as something to inspect, rather than the control itself.

**Where this view might be wrong.** A human approving every tiny action would make the workflow miserable. The useful design may be a bounded mandate with escalation only when something falls outside it. That needs testing against real workflows.

The next demo I'd like to see: the agent politely refusing to spend money it was never allowed to spend. slightly less cinematic. probably more useful.

---

*Public research notes, not investment advice or an endorsement of the linked projects.*
