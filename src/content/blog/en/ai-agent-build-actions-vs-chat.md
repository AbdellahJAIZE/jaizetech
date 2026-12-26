---
title: "AI Agent Build Scope: Why Write Access Adds Six Weeks"
description: "An honest ai agent build scope separates read from write tools, because writes triple testing, approvals, and audit work, adding real weeks to delivery."
published: "2026-12-26"
tags: ["ai agent build scope", "AI agent development", "softwareprojecten", "SOW scoping", "AI implementatie"]
ogImage: "/images/blog/ai-agent-build-actions-vs-chat/cover.jpg"
primaryService: "ai-features"
---
Six weeks. That is the gap between two statements of work I have put side by side here, both describing "an AI agent" for the same hypothetical mid-size Dutch booking platform, both scoped by the same engineer, both using the same stack, the same auth layer, roughly the same number of screens. One of them answers questions about bookings. The other one changes bookings. That single verb is the whole delta.

If your **ai agent build scope** treats "answers" and "acts" as one category, you will sign the ten-week quote and discover somewhere around week eleven that you bought the sixteen-week project. The overrun will get blamed on the model, or on integration surprises, or on requirements that moved. In my experience it is almost never any of those. It is the write path, and it was visible on the day the scope was written.

What follows is the comparison I wish more buyers ran before signature: where the weeks actually go when an agent is allowed to change state in a system of record, and how to tell from the SOW itself which of the two builds a vendor has priced.

## Two SOWs, same team, and a number that should have matched

Call them SOW A and SOW B. Both are for a booking platform with about 40,000 active customers, a Postgres database, a payment provider, and a support inbox.

**SOW A, the assistant.** Natural-language answers over the booking knowledge base and a customer's own booking history. "When is my appointment?" "What is your cancellation policy for groups?" "Did my payment go through?" Read-only database access through a view, retrieval over policy documents, a chat widget, escalation to a human when confidence drops.

**SOW B, the agent.** Everything in A, plus: reschedule a booking, cancel it, apply a partial refund, update the customer record in the CRM. Same widget, same retrieval, same escalation.

A buyer reading those two lists sees four extra bullet points and prices them as four extra tool integrations. Maybe a fortnight. The actual difference is that SOW A can be wrong and the worst outcome is a confused customer who asks again. SOW B can be wrong and the worst outcome is a cancelled booking on a Saturday that nobody can reconstruct, a refund issued twice, and a CRM record that no longer matches the ledger. Those two failure classes do not cost the same to engineer against, and the engineering against them is most of the extra six weeks.

## What an AI agent build scope has to count: weeks, not features

The useful unit for this conversation is not "number of tools the agent can call". It is "number of state transitions the agent can cause, times the number of ways each one can go wrong". A feature list hides that multiplication. An honest **ai agent build timeline** exposes it.

![AI Agent Build Scope: Why Write Access Adds Six Weeks](/images/blog/ai-agent-build-actions-vs-chat/1.jpg)

Take rescheduling. As a feature it is one function: `reschedule_booking(booking_id, new_slot)`. As a build it is a slot-availability read that can go stale between the read and the write, a calendar sync that is eventually consistent, a confirmation email that must not fire twice, a payment adjustment when the new slot has different pricing, a cancellation-window rule that depends on the original booking time, and a customer who changes their mind mid-conversation. Each of those is a test case the answer-only build simply does not have, because an assistant that describes the cancellation policy never has to evaluate it against a specific booking at a specific hour.

That is the shape of the whole problem. Read features scale linearly with the number of questions you support. Write features scale with the number of ways the world can change between the model's decision and the database commit.

## The write path triples your test surface

Here is what a single write path drags into scope, every time, and what each item costs in the plan.

**Idempotency.** Agents retry. The LLM call times out, the orchestration layer retries the step, and the refund goes out twice. Getting this right means idempotency keys on every mutating tool, a dedupe store with a sensible TTL, and tests that deliberately replay the same tool call. I have written about why [agent retries double-charge users](/en/blog/ai-agent-retry-idempotency) in detail; for scoping purposes, budget it as real engineering on every write tool, not as a flag you set once.

**Rollback.** When step three of a four-step sequence fails, something has to undo steps one and two, or the system has to be designed so that partial completion is safe. Most booking and CRM APIs do not give you transactions across services. That means compensating actions, written by hand, per tool, and tested by injecting failures at each step.

**Audit trail.** For a read-only assistant, logging the conversation is enough. For an agent that moves money, you need the decision record: which tool was called, with which arguments, on whose behalf, under which prompt version, with which model, and what the system returned. Somebody will ask for that record, either a customer disputing a refund or an auditor asking how the decision was made. Retrofitting it after launch is painful because the context you need is no longer in scope at the point where you want to log it.

**Write-path testing.** This is the line item most quotes skip. Testing an answer means scoring text. Testing a write means standing up a fixture environment where the agent can actually mutate records, running the sequence, asserting the end state, and resetting. Building that harness is a week of work on its own, and it is the single highest-leverage week in the build.

## Permission gates are scope you price, not a security add-on at the end

The common pattern is to build the agent with broad service-account credentials, get the demo working, and plan to "lock down permissions before launch". That plan does not survive contact with week eight, because by then the agent's behaviour depends on access it should never have had, and narrowing the scope changes what the agent can do.

Permission design belongs in the SOW as a named deliverable: which tools exist, which roles can invoke them, what the per-call limits are, and what the agent can never do regardless of what the conversation asks for. A refund tool capped at a fixed amount per call and per hour is a different build from a refund tool with the payment provider's full API key behind it, and the difference is a week of design and plumbing. The [blast radius of agent tool permissions](/en/blog/ai-agent-tool-permissions-blast-radius) is the thing to scope, not the thing to review.

## Human approval is a build deliverable, not a launch-week policy

Almost every action-taking agent ships with at least one checkpoint where a person confirms before the write commits. Refunds above a threshold. Cancellations inside the penalty window. Anything touching a flagged account.

A checkpoint is not a confirmation dialog. It is a queue, a notification path to whoever owns the decision, a hold on the pending action with a timeout, a resume path that re-validates the world state (because the slot may be gone by the time the manager clicks approve), and a UI for the approver that shows enough context to decide in ten seconds. Teams that treat this as a policy decision for after launch end up building it in a hurry, with the agent blocked from going live until it exists. Put it in the plan with the two weeks it needs.

The related judgement call, which actions need a human at all, is worth making early, because it changes the build. Internal-only agents can often skip several of these gates, and that is one reason [internal tools and customer-facing features price differently](/en/blog/internal-ai-tool-vs-customer-feature-build) even when the model work is identical.

## The worked estimate: ten weeks to answer, sixteen to reschedule

Rough shape of the two plans for the booking platform above. These are illustrative, not a price list.

SOW A, around ten weeks: two weeks on data and retrieval over the policy corpus, two on the read tools and the conversation layer, two on evals and the escalation path, two on the widget and its states, two on hardening, monitoring and launch.

SOW B, around sixteen weeks: the same ten, plus roughly one week for the write-path test harness and fixture environment, one for idempotency and dedupe across four mutating tools, one and a half for compensating actions and failure injection, one for permission design and per-call limits, one and a half for the approval queue and approver UI, and most of another week spread across the audit trail and the extra observability that write paths need. Nothing exotic. No research. Just the cost of being allowed to change things.

The ongoing **ai agent production cost** also diverges, mostly because action agents run more tool-calling turns per conversation and need more validation around each one, but the build delta is where buyers get hurt first.

## Three questions that tell you which build a vendor is quoting

Ask these before signature, in writing.

1. **"List every tool in this agent and mark each one read or write."** If the answer is a paragraph rather than a list, the write paths have not been enumerated, which means they have not been estimated. This list is the spine of the whole **ai agent SOW**.
2. **"How do you test that a write actually happened correctly, and where does that run?"** You are looking for a fixture environment and end-state assertions. "We test the prompts" means the write path is untested.
3. **"Which actions require human approval, and is the approval queue in this scope?"** If approval exists in the design but not in the deliverables, you are paying for it later at a worse moment.

A vendor who answers all three concretely is quoting the build you think you are buying. A vendor who answers the first one only is quoting an assistant and calling it an agent. If the quote itself looks thin, the [seven layers a full AI feature build actually contains](/en/blog/full-ai-feature-build-scope-cost) is a reasonable checklist to hold it against.

When I take on a **Full Build**, six to twelve weeks end to end, the write paths, permission gates and approval checkpoints go into the scope document before week one, because they are the weeks that decide whether the agent ships. You can read how I scope and run those builds on the [services page](/en/services). If you are about to sign an SOW for an agent that will take real actions, send it over through [contact](/en/contact) and I will tell you which of the two builds it has priced.
