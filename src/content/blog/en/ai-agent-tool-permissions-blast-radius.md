---
title: "AI Agent Permissions: Build the Gate Before It Ships"
description: "AI agent permissions belong in code, not prompts. A practical gate system—auto-run, dry-run, human-approve—for tools with real write access."
published: "2026-12-12"
tags: ["AI agent permissions", "agentic AI", "tool authorization", "AI security", "production hardening"]
ogImage: "/images/blog/ai-agent-tool-permissions-blast-radius/cover.jpg"
primaryService: "hardening"
---
The answer is a table you write before the agent ever runs. One row per tool the agent can call, with what it touches, whether the effect can be undone, and which of three gates it passes through: run automatically, run as a dry run, or stop and wait for a person. AI agent permissions are a deploy-time artifact owned by your code, not something the model negotiates at inference.

That sounds obvious until you look at how agents with real write access actually ship. The limits live in the system prompt ("never issue a refund above €50 without checking first"), the tool is wired to an API key with the same scope the whole backend uses, and the confirmation step is a sentence the model writes about what it is about to do before it does it. Three soft layers stacked on one hard capability.

What follows is the workflow I run when a team tells me their agent can already send email, issue refunds, or write to a production table. It takes a few days, not a quarter, and it is almost always the first thing I do in a hardening engagement on an agentic system.

## AI agent permissions are a boundary in code, not an instruction in text

A prompt is a request. The model can comply with it 998 times out of 1,000 and the two remaining cases still happen in front of a customer. Worse, the prompt is reachable by anything in the context window, which includes retrieved documents, ticket bodies, and the output of the agent's own previous tool call. If a limit only exists as text sitting next to untrusted text, it is not a limit. I have written separately about why [system prompts cannot stop prompt injection](/en/blog/prompt-injection-production-guardrails), and tool authorization is where that argument gets expensive.

It helps to be precise about which failure mode you are actually fixing, because these get conflated in postmortems:

- **Prompt injection** is input manipulation. Somebody else's text changes what the agent decides to do.
- **Tool calling failures** are execution bugs: wrong schema, wrong argument, hallucinated tool name, silent retry. I covered those in [the three tool calling failures nobody dashboards](/en/blog/llm-tool-calling-failures-production).
- **Agent loops** are runaway iteration, the [340-call ticket](/en/blog/ai-agent-loop-guardrails-production) that costs €40 and touches the same record eleven times.
- **Authorization** is none of those. It is the question of what the agent is permitted to do when it is behaving perfectly and calling the right tool with the right arguments for the wrong reason.

You can fix all three of the first ones and still have an agent that is one confidently correct tool call away from emailing 400 customers. That is the gap worth closing before launch.

## Inventory what the agent can do, not what the demo exercised

Start in the code, not in the architecture diagram. Open the tool registry and count the entries. Then open every MCP server the agent connects to and count the tools each one exposes, because the agent sees all of them whether or not your demo path ever touched them. The gap is usually wide: a pilot that exercises six tools against a registry of twenty-three is normal.

![AI Agent Permissions: Build the Gate Before It Ships](/images/blog/ai-agent-tool-permissions-blast-radius/1.jpg)

Three things routinely get missed in that count.

**The credential's scope, not the function's.** Your `update_crm_contact` tool takes a contact ID and three fields. Fine. The token it authenticates with can also delete pipelines and export the full contact database, because it was provisioned from the same service account the nightly sync uses. The function signature is not the boundary; the token is. Write down what the key can do, then narrow it. A scoped key per tool is tedious to set up and it ends more incidents than any prompt change.

**Generic tools.** One `execute_sql`, `http_request`, or `run_shell` entry collapses your whole inventory into a single row that reads "anything". If the agent has a general SQL tool against a read-write connection, the honest answer in the reversibility column is "no". Either replace it with named, parameterised operations, or route it through a read-only replica and accept that the write path has to be explicit.

**Indirect actions.** A tool that only writes a row to `outbound_messages` looks harmless until you notice a worker drains that table every 60 seconds into SendGrid. The agent's real capability is "send email", one hop removed. Trace each write to whatever consumes it. This is agent tool scoping in the literal sense: the scope is the effect, not the call.

## Sort by reversibility and cost, not by how dangerous it feels

Intuition ranks tools badly. `delete_draft` sounds alarming and is trivially recoverable from a soft-delete column. `send_email` sounds routine and is permanently irreversible the moment it reaches a human inbox. Rank on two axes you can actually evaluate.

Reversibility has three honest levels:

1. **Undoable by code.** Soft deletes, versioned records, a status field you can flip back, anything sitting in a queue you control with a delay window.
2. **Undoable by a person with effort.** A refund you can re-charge, a calendar invite you can cancel, a Slack message you can edit within a few minutes. Recoverable, but someone pays in time and credibility.
3. **Not undoable.** Email and SMS delivered. Payments captured and settled. Webhooks consumed by a third party. Anything that has already been read by a customer. Anything that triggered a downstream system you do not own.

Cost needs two numbers, not one. First, the worst single call: the largest refund the tool can issue, the biggest recipient list the email tool accepts. Second, and this is the one teams skip, the worst ten minutes. If the tool can be called twice per second and nothing stops it, the blast radius is roughly 1,200 actions, not one. Those two numbers are the entire business case for the gates, and they are the numbers I put in front of a CTO because they survive translation out of engineering.

A useful forcing question for each row: if this fires wrongly 50 times at 03:00 on a Sunday, who notices, how long does it take, and what does the cleanup look like on Monday?

## Three gates, and what earns promotion between them

Every row lands in exactly one of three gates. The gate is evaluated by your code at the call site, before the tool executes, with no model involvement.

**Auto-run.** Reversible, idempotent, bounded in cost, and covered by evals. Reads, searches, draft creation, status lookups. Most of the registry should end up here, otherwise the agent is a very slow form.

**Dry-run.** The tool builds its exact payload, validates it against schema and policy, and returns the payload plus a predicted effect instead of executing. Dry-run agent actions are the gate I see implemented least and miss most, because they let you watch an agent's intended writes against production traffic for two weeks before you let a single one land. A detail that matters: return the dry-run result to the model as an honest, labelled simulation. If you hand it a fake success, it will report completed work to the user and your transcript becomes fiction.

**Human-approve.** Irreversible, or above a threshold on the cost axis, or touching a named-account segment where one bad action is a commercial problem rather than a support ticket.

python
TOOLS = {
  "search_orders":   Tool(gate=AUTO,    reversible=True),
  "draft_reply":     Tool(gate=AUTO,    reversible=True),
  "update_crm":      Tool(gate=DRY_RUN, reversible="code"),
  "issue_refund":    Tool(gate=APPROVE, reversible="human",
                          auto_below=Money("25.00")),
  "send_email":      Tool(gate=APPROVE, reversible=False,
                          max_recipients=1),
}

Promotion is earned, not argued. An action moves from approve to dry-run, or dry-run to auto, when two things are true: you have a few hundred logged decisions where the human approver agreed with the agent's proposed payload, and you have added a technical reversal path (a delay window, a soft delete, a draft state) so the worst case became cleanup rather than damage. Engineering reversibility into a tool is often cheaper than building the judgment to decide correctly, and it is the move I push for first.

## Do not ask the model to approve the model

The pattern I keep deleting: the agent generates a sentence describing what it is about to do, the user says yes, and the agent then calls the tool. Two things are broken there. The description is generated text that is not bound to the arguments, so it can drift (approved: "refund €25 to order 8812"; executed: `amount=250`, because the serialisation step and the prose step are separate generations). And anything that can inject into the context can produce the confirmation, because the confirmation is just more tokens.

LLM action authorization has to happen outside the model, on the serialised payload:

- Your code intercepts the tool call and renders the approval UI from the **actual arguments**, not from a model summary.
- Approval issues a single-use token bound to a hash of that exact payload, with a short expiry.
- The tool refuses to execute without a matching token. A re-generated call with one changed field fails closed.

This also fixes the quieter failure where a user approves step four of a plan and the agent treats that as consent for steps five through nine.

## Log the attempt, not just the answer

Most agent logging captures the conversation: prompts, completions, maybe token counts. That tells you what the agent said. After an incident you need to prove what it did, and to whom, within minutes.

Log one record per tool call attempt, independent of the trace: tool name, redacted arguments, the gate it hit and why, the approver identity if any, the decision, the downstream system's returned ID, and latency. The returned ID is the part people forget, and it is what lets you hand finance a list of 37 refund IDs instead of a promise that it was "probably only a few". Being able to answer "which sessions issued a refund between 14:10 and 14:50, and which of those landed" in one query is the difference between a contained incident and a week of archaeology. The same requirement shows up in security reviews, which is why I treat it as part of [the audit trail work](/en/blog/ai-audit-trail-production-logging) rather than as an observability nice-to-have.

## The kill switch has to work mid-conversation

"We can redeploy with the tool removed" is not a kill switch. Rollouts take minutes you will not have, and in-flight sessions keep their old registry.

Evaluate tool availability per call against a flag store, not once at session boot. Then revoking `issue_refund` takes effect on the next call across every live session. When a revoked tool is called, return a structured tool error that says unavailable, do not retry, tell the user. Return nothing useful and the agent will retry until it hits your loop cap, which converts a clean revocation into a different incident.

Two things make an AI agent kill switch real. A delay window on irreversible actions (sixty seconds in an outbox for email, longer for anything batched) means revocation can also recall what has not left yet. And credential revocation as the second layer, because a flag that depends on your own service being healthy is not much good when your own service is the problem. Test both on a schedule, with the drill written into [the incident runbook](/en/blog/ai-incident-response-runbook), or you will discover on the day that the flag was cached for fifteen minutes.

## Where this fits in a hardening sprint

Permission tiers, dry-run modes, payload-bound approvals, action-level logging, and a kill switch you have actually pulled in anger are the core of a Production Hardening engagement: three to six weeks on an agent that already works in dev, ending with guardrails and a hardened deploy instead of a near-miss story. If your agent has write access today and the inventory step above takes more than an hour because nobody is sure what it can reach, that is the signal. The scope sits on the [services page](/en/services), and you can describe your setup via [contact](/en/contact) if you want a view on which gate each of your tools belongs in.
