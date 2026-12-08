---
title: "The Three LLM Tool Calling Failures Nobody Dashboards"
description: "Most LLM tool calling failures look like success in the trace. Here's how to split the three bugs and the one guardrail that catches all of them."
published: "2026-12-08"
tags: ["LLM tool calling", "AI agents", "production reliability", "tool use", "LLM observability"]
ogImage: "/images/blog/llm-tool-calling-failures-production/cover.jpg"
primaryService: "hardening"
---
How many tool calls does your agent make in a normal session, and what percentage of them actually changed something in a downstream system? If you cannot answer the second half from a dashboard, you have no visibility into the most common class of LLM tool calling failures: the call that returned 200, logged cleanly, and did nothing at all.

I keep getting pulled into agent features that are already live. The team has done the hard part. Tool schemas are defined, the loop terminates, the JSON parses. And yet support tickets keep arriving where the agent confidently told a user "I've updated your subscription to annual billing" and billing shows no change. Nobody can reproduce it, because the trace looks fine. The model asked for a tool, the tool was called, the tool replied, the model summarised the reply. Every link in the chain reports success.

What follows is the pattern I now assume is present until I have proved otherwise, split into the three distinct bugs teams tend to merge into one ticket, plus the single guardrail that catches all three. I have written before about [stopping an agent from looping forever](/en/blog/ai-agent-loop-guardrails-production) and about [malformed structured output](/en/blog/llm-structured-output-failures-production). This is the layer between them: the call itself was well-formed and the loop behaved, and the action was still wrong.

## The tool call that reports success and did nothing

Start here because it is the one teams find last. An agent calls `update_user_preferences(user_id="u_8841", timezone="Europe/Amsterdam")`. Your handler validates the payload, runs the update, gets zero rows affected because `u_8841` was soft-deleted last quarter, and returns `{"status": "ok"}` because that is what the ORM's update call returns when it does not throw. The model reads "ok" and tells the user it is done.

I find this most often in handlers written as thin wrappers around an internal HTTP API, where the wrapper checks `response.status_code < 400` and nothing else. A PATCH against a non-existent-but-valid-looking ID often returns 204. A queue publish returns 202 whether or not any consumer exists. A Salesforce or HubSpot update with an unknown field name will frequently accept the request and silently drop the field. None of those are model failures. They are API contract failures that only become visible once something non-deterministic is choosing the arguments.

The fix is not in the prompt. A tool handler should return the resulting state, not a status word. Make `update_user_preferences` return the preferences object it just wrote, read back from the source of truth. If the read-back does not match what was requested, return an error to the model rather than a success. That one change converts a silent no-op into a loud failure the agent can react to, and it gives you something to assert on in a test.

## Wrong tool and wrong arguments are different bugs

Teams file both as "the agent made a mistake" and then try to fix both with prompt edits. They have different causes and different fixes, and conflating them is why the prompt keeps growing without the error rate moving.

![The Three LLM Tool Calling Failures Nobody Dashboards](/images/blog/llm-tool-calling-failures-production/1.jpg)

Wrong-tool selection is a schema design problem. It happens when two tools overlap in what their description implies. `search_orders` and `get_order_history` will get mixed up roughly forever, because nothing in those names tells the model which one accepts a date range. Same for `send_email` versus `notify_customer`, or `cancel_subscription` versus `update_subscription(status="cancelled")`. If a competent new engineer would need to read the implementation to pick correctly, the model has no chance. The fix is to merge the overlapping tools, or make the descriptions mutually exclusive in a sentence each ("Use for exact lookups by order ID. For anything involving a date range or status filter, use search_orders"). I have seen selection errors drop sharply from deleting a tool rather than describing it better.

The second thing worth measuring is tool count. The more tools in context, the worse selection gets, and the degradation is not gradual in my experience. Somewhere past roughly fifteen or twenty tools, especially with overlapping domains, selection accuracy falls off a cliff. If your agent has forty tools, the answer is usually a router that exposes a handful of tools per task type, not a longer system prompt.

Wrong arguments with the right tool is a validation problem, and it is the one that actually writes bad data.

## The parameter your API will quietly accept

The model picks `cancel_subscription` correctly. It then needs a `subscription_id`, and it has not been given one in the conversation. So it produces something shaped like a subscription ID: `sub_` plus twelve plausible characters. Models are extremely good at generating things that match a format they have inferred from your schema example.

Two things then happen depending on your stack. Either the ID does not exist and you get a 404, which is annoying but visible. Or it does exist and belongs to a different tenant, which is a [data isolation incident](/en/blog/multi-tenant-ai-feature-data-leaks) rather than a function calling error. The second case is rare but not theoretical: short ID spaces, sequential integers, and test fixtures sharing a namespace with production all make collisions reachable.

The more frequent version is subtler. Date arguments are the worst offenders. Ask an agent to "refund the order from last Tuesday" and it will compute a date. Whether it computed the right one depends on whether it knows today's date, which timezone the business runs in, and whether "last Tuesday" means six days ago or thirteen. I now treat every relative-time argument as a bug until the handler resolves it against a server-side clock and echoes back the absolute timestamp it used. Same for currency amounts, where a model will convert `€45` to `4500` or `45.00` based on nothing in particular unless your schema is explicit about minor units.

Enum arguments look safe and are not. If `status` accepts `active|paused|cancelled` and the model sends `canceled`, a strict validator rejects it and the agent can retry. A permissive handler that lowercases and does a fuzzy match will accept it, which is fine, until the day it fuzzy-matches `cancelled` onto `cancel_pending`. Be strict at the boundary and let the retry handle the spelling.

## Retries turn one bad call into five billable ones

Here is where the cost shows up. An argument-hallucination failure is a perfect retry candidate, because the agent gets a sensible error back, reasons about it, and tries again with a different plausible argument. Each attempt looks locally reasonable in the trace. Nothing in the loop knows that attempt four is the same mistake as attempt one with different random characters.

Three failure modes compound here. The obvious one is cost, and it is worse than it looks because the failed tool result stays in context for every subsequent turn, so each retry is more expensive than the last. The second is latency: five sequential tool calls at 400ms each plus five model turns will stretch a two-second interaction past fifteen. The third is the one that causes incidents, which is a non-idempotent tool being retried after a timeout. The first call succeeded slowly, the client gave up, the agent retried, and now there are two refunds.

Caps that actually help, in the order I add them:

- A hard limit on total tool calls per user turn, not per session. Six is generous for most agents.
- A per-tool retry limit of two for anything that writes. The third attempt does not succeed; it just costs money.
- Repeated-call detection: if the same tool is called twice with arguments that differ only in an ID-shaped field, stop and ask the user. That one check catches ID hallucination cleanly.
- Idempotency keys on every write tool, generated by your code from the user turn, never by the model. A model-generated idempotency key is not an idempotency key.

## Validate before execute: one guardrail for all three LLM tool calling failures

The step that collapses these three failure classes into one visible event sits between the model's proposed call and the actual execution. Not schema validation, which you already have. Validation against real state.

Concretely, before any write tool runs:

python
def execute_tool_call(call, session):
    spec = TOOLS[call.name]

    # 1. Every entity ID must have entered the conversation
    #    through a prior read, not been produced by the model.
    for field in spec.entity_id_fields:
        value = call.args.get(field)
        if value and value not in session.observed_ids:
            raise ToolCallRejected(
                f"{field}={value} was never returned by a read tool. "
                f"Call the relevant search tool first."
            )

    # 2. Resolve the entity and check it is in scope.
    entity = spec.load(call.args, tenant=session.tenant_id)
    if entity is None:
        raise ToolCallRejected(f"No {spec.entity} matches those arguments.")

    # 3. Check the transition is legal for the current state.
    spec.assert_transition_allowed(entity, call.args)

    result = spec.run(call.args, entity)

    # 4. Read back and compare. No status words.
    return spec.read_back(entity.id)

The first check does most of the work. Track every ID your read tools return during the session, and reject any write argument containing an ID the model did not see. That single rule eliminates argument hallucination for identifiers, which is the highest-damage version of the bug. The third check catches both wrong-tool selection and illegal arguments at once: if the agent calls `cancel_subscription` on something already cancelled, or `apply_refund` on an unpaid invoice, state tells you before the write does.

This is the same instinct as treating model output as untrusted input in the [prompt injection](/en/blog/prompt-injection-production-guardrails) case. A tool call is a request from an untrusted client that happens to be very good at writing convincing requests.

## What to dashboard once the guardrail exists

The validation layer is also your instrumentation, which is the part teams undersell. Every rejection is now a labelled event with a reason code, and that gives you panels that were impossible before:

- Tool calls per user turn, p50 and p95. The p95 is where your retry storms live.
- Rejection rate by reason: unknown ID, out-of-scope entity, illegal transition, failed read-back. The mix tells you whether to fix schemas or fix handlers.
- Write-tool success rate measured by read-back match, not by HTTP status.
- Selection confusion pairs: which tool was called immediately before a rejection, and which tool fixed it. Two tools showing up repeatedly in that pattern should be merged.
- Cost per completed task versus cost per abandoned task. Abandoned tasks are usually where the money goes, and they are invisible in average-cost reporting, as I covered in [cost attribution](/en/blog/llm-cost-attribution-per-customer).

If you are not sure where to start, instrument first. A week of honest [production monitoring](/en/blog/llm-observability-production-monitoring) on tool calls will tell you which of the three failure classes you actually have, and it is rarely the one the team assumed.

Getting a live agent from "mostly works" to "trustworthy enough that support stops checking its claims manually" is a three to six week [Production Hardening](/en/services) engagement: validation layers on every write tool, retry caps, evals that assert on resulting state rather than model text, and the dashboard that makes the next regression obvious within an hour instead of a sprint. If you have an agent in production and cannot currently tell me what fraction of its tool calls changed anything, that is the conversation to [start](/en/contact).
