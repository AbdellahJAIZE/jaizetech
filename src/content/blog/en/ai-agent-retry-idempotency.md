---
title: "AI Agent Idempotency: Why Your Agent Double-Charges Users"
description: "AI agent idempotency stops duplicate payments and bookings. Five checks to make every agent write safe to retry, before you give it access to money."
published: "2026-12-19"
tags: ["AI agent idempotency", "AI agents", "production reliability", "retry logic", "AI safety"]
ogImage: "/images/blog/ai-agent-retry-idempotency/cover.jpg"
primaryService: "hardening"
---
A payment that fires twice is almost never a model mistake. The agent picked the right tool, filled in the right arguments, and the call succeeded. Then something upstream decided it had failed, and sent it again. AI agent idempotency is the property that makes that second send harmless, and most agent stacks I look at do not have it anywhere except where a vendor API happened to provide it for free.

This is a different failure from the two that get most of the attention. It is not the agent calling the wrong tool or inventing an argument, which I wrote about in [the three LLM tool calling failures nobody dashboards](/en/blog/llm-tool-calling-failures-production). It is not the agent spinning in a loop and burning 340 calls on one ticket, which needs [loop guardrails](/en/blog/ai-agent-loop-guardrails-production). It is one correct decision, executed more than once, because the layer between the decision and the side effect could not tell "this timed out" apart from "this never happened".

What follows is the checklist I run when a team is about to give an agent write access to something that costs money or reputation. Five checks, plus the questions I ask before signing off.

## Where AI agent idempotency actually breaks: the retry, not the model

Trace a single tool call end to end and count the places a retry can originate. The HTTP client has a retry policy. The vendor SDK has its own, usually on connection errors and 429s. The agent framework wraps the tool in a try block and feeds the error back to the model, which cheerfully tries again. The whole run sits on a queue with at-least-once delivery, so if the worker dies the message comes back. In a stack like that, four independent layers each think they own retries, and none of them know whether the write landed.

The ambiguous case is the one that matters. A 400 is safe: nothing happened. A 429 is usually safe: the provider rejected before processing. A read timeout, a connection reset, a pod eviction mid-request, a 502 from a proxy sitting in front of the real API: those tell you nothing at all. The request may have been processed completely, with the response lost on the way back. Every duplicate charge I have traced started in that category, and every stack that produced one treated the ambiguous case as a failure by default.

The model is not the variable here. Swapping to a better model changes nothing about duplicate tool call execution, because the model already got it right the first time. Which is also why "add to the system prompt that it must not book twice" is not a fix. The second attempt usually does not even come from the model.

## 1. Mint the key yourself, before the call, from the intent

The key has to exist before the first attempt and survive every subsequent one. The bug I find most often is a UUID generated inside the tool function, which means attempt two gets a fresh key and the provider treats it as a brand new request. Technically there is an idempotency key. Functionally there is none.

![AI Agent Idempotency: Why Your Agent Double-Charges Users](/images/blog/ai-agent-retry-idempotency/1.jpg)

Generate the key when the agent decides on the action, store it with that step of the run, and pass the same value to every attempt including the ones that happen after a process restart. Do not derive it by hashing the model's arguments. Agent output varies between attempts in ways that look cosmetic and change a hash: a trailing period in a note field, "19 Dec" instead of "2026-12-19", a re-planned step that means the same thing. Use a stable identifier you control, something like `{run_id}:{step_index}:{tool_name}`.

Then check what each downstream system actually does with it:

- **Payments.** Stripe accepts an `Idempotency-Key` header and replays the original response for 24 hours. That window matters: a retry from a stuck queue message the next morning is a fresh charge. Check whether your PSP has one at all before assuming it does.
- **Calendars.** Google Calendar's `events.insert` lets you supply the event ID yourself. Do that, and a second insert returns a conflict instead of a second meeting. Teams almost always let the API generate the ID, which is exactly what makes double bookings possible. The [race conditions a booking pilot hides](/en/blog/ai-booking-pilot-poc-audit) start right here.
- **Email and messaging.** Most transactional providers have nothing. You enforce uniqueness on your side, before the send, in your own store.
- **CRM and internal APIs.** Usually an `external_id` or equivalent, with a unique constraint if you remembered to add one. Often you did not, and the second write lands as a second record.

Where the provider offers nothing, the key still has value: it becomes the handle you use to answer the next question.

## 2. "Did it work" has to be answerable after your process dies

A timeout at least gives your code a chance to react. A crash does not. If the worker is killed after the API returned 200 but before you recorded the result, your database says nothing happened and the outside world says it did.

So the verification step cannot read your own local record. It has to query the system that owns the side effect, using something you chose before the call. With a client-set calendar event ID you fetch the event. With a payment you look it up by your key or by a reference you stamped into metadata. With a CRM you search by `external_id`. If you cannot look the write up by an identifier you minted, you cannot verify it, and you should not retry it.

That is the practical test I apply to every write-side tool: before calling it, can I describe exactly how I would find out, from a cold start, whether this already happened? If the answer involves fuzzy matching on a recipient and a timestamp, the tool is not ready for an autonomous retry.

## 3. Give retries a deadline and a budget, not a while loop

Bound three things explicitly. Attempts per step (three is plenty for most tool calls). A wall-clock deadline for the whole step, which is what actually protects the user waiting on the other end. And backoff with jitter, because synchronised retries from a dozen concurrent agent runs are how you turn a provider blip into a rate limit wall.

Then do the boring audit nobody enjoys: find every retry layer in the path and turn off all but one. Multiplication is what gets people. Three SDK retries inside three framework retries inside a queue that redelivers twice is eighteen attempts at a side effect, and nobody wrote that number down anywhere.

Treat the ambiguous class differently from the rest. On a 429 or a clear 503, retry. On a timeout or a reset against a write endpoint, verify first, then decide. If verification is not possible, do not retry, and go to check five. For long multi-step runs where this bookkeeping gets heavy, a durable execution engine like Temporal is a reasonable answer, because it gives you deterministic replay and a real activity history instead of hand-rolled state. It is a serious architectural commitment though, and plenty of agents need nothing more than a bounded retry policy and the ledger below.

## 4. Record the attempt before it happens, not the outcome after

Logging agentic side effects after the fact is useless for this problem, because the failure mode is specifically that you never got to write the log line. You need a write-ahead record.

One table, written before the call, updated after:
agent_writes
  key            text primary key   -- run_id:step:tool
  tool           text
  args_digest    text
  state          text   -- intended | in_flight | confirmed | failed | unknown
  provider_ref   text   -- charge id, event id, message id
  attempts       int
  first_seen_at  timestamptz
  settled_at     timestamptz

The state that earns its keep is `unknown`. Most teams model success and failure and quietly file ambiguity under failure, which is the assumption that produces the duplicate. An `unknown` row is a claim that something may exist in a third-party system that you have not confirmed, and it should be picked up by a reconciler that runs on a schedule, looks the write up by `provider_ref` or key, and settles it.

The same table answers the question you will get the morning after an incident: what did the agent actually do between 02:10 and 02:40. If you are building this anyway, build it so it satisfies [the audit trail requirements](/en/blog/ai-audit-trail-production-logging) at the same time, rather than twice.

## 5. Stop retrying and ask a human

Some attempts should end in a queue instead of another request. My default rules: two ambiguous outcomes on the same key, stop. Any write above a monetary threshold the business sets, stop after the first ambiguous outcome. Verification endpoint itself unavailable, stop. An irreversible or externally visible effect (money moving, a customer-facing email, a legal notice), bias hard toward stopping.

Escalation needs to be a real path, not a Slack message into a channel nobody owns. It needs the key, the intent in plain language, what was attempted, what verification returned, and a one-click way to confirm or cancel. The agent does not get to decide whether to escalate, and the decision does not belong in the prompt; the execution layer enforces it, for the same reason [chatbot handoffs](/en/blog/ai-chatbot-escalation-human-handoff) fail when the model is left to judge its own competence.

It also helps to add a blunt business-level duplicate check alongside the technical one. Same customer, same amount, same payment method, inside ten minutes: hold it and ask, even if every key checked out. Keys protect against retries of one logical action. They do nothing about an agent that genuinely decided twice.

## The questions I ask before an agent touches billing, calendars, or a CRM

- Which tools in this agent's toolset cause an irreversible external effect? List them by name. If the list is "I'd have to check", that is the first finding.
- For each one: is there an idempotency key, who generates it, and does it survive a process restart?
- How do we find out from a cold start whether a given write landed?
- How many layers in the path will retry, and what is the worst-case total?
- What is the monetary and reputational cost of the worst duplicate this agent can produce today?
- Who gets paged, and what do they see?

Most teams can answer the first two in an afternoon. The gap usually appears on the third, and that is where the work sits: the verification path, the ledger, the retry classification, the escalation queue. None of it is exotic, and none of it happens by upgrading the model. It is the same category of work as hardening the write paths in [an AI sales agent](/en/blog/ai-sales-agent-poc-audit), where "it works in the demo" and "it is safe to retry" turn out to be very different claims.

If your agent already works and the honest answer to "is every write safe to run twice" is no, that is a Production Hardening engagement: three to six weeks to put idempotency keys, a write ledger, retry budgets and an escalation path around the tools that touch money or customers, with evals and monitoring to keep them there. You can see how we scope that on the [services page](/en/services), or describe your current setup via [contact](/en/contact) and I will tell you which of the five checks above you are missing.
