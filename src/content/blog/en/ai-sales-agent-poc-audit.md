---
title: "AI Sales Agent Audit: Why Write Paths Break Pilots"
description: "An AI sales agent audit checks effects, not transcripts: silent write failures, CRM race conditions, retry storms and missing approval gates."
published: "2026-12-08"
tags: ["AI sales agent audit", "AI agents", "CRM automation", "AI pilot", "productie-betrouwbaarheid"]
ogImage: "/images/blog/ai-sales-agent-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
What does a technical audit actually look for in an agent that writes to your CRM, as opposed to one that answers questions about your docs? Almost none of the checks carry over. A Q&A assistant is graded on what it says. An AI sales agent is graded on what it did, and the artefacts of what it did live in Salesforce, in a mailbox, in a calendar and in a prospect's inbox, where nobody can take them back.

That difference is why an **AI sales agent audit** spends most of its week on effects rather than transcripts. The transcript is the easiest thing to read and the least informative, because a well-behaved conversation sits on top of a write path that may have silently done nothing, done it twice, or done it to the wrong record.

What follows is a composite pilot. It is hypothetical, assembled from the shapes of action-taking agents I keep seeing at the point where a founder wants to go from a handful of warm leads to the whole inbound queue. Every failure described is one I have found in real systems, but the company and the numbers here are invented to make the write path easy to follow.

## The pilot that qualified ten leads a day, until two replied in the same minute

Suppose a 30-person B2B SaaS company builds an agent that handles inbound. A form fill lands, the agent enriches the lead, asks three qualification questions by email, and if the answers clear a bar it books a 30-minute call on an AE's calendar and writes the qualification summary into HubSpot. Six weeks of pilot, roughly ten leads a day, routed through one AE who reviewed everything out of curiosity rather than policy. It worked. The founder's message, paraphrased, was that they were about to point it at all inbound and wanted a second pair of eyes first.

Ten leads a day at one AE is not a load test. It is a sequential workload with a human co-pilot attached. The moment inbound goes through unfiltered, three things change at once: concurrency, variance in lead quality, and the absence of the AE who was quietly catching things. The first real break in this kind of pilot is usually not a hallucination. It is two prospects replying to their qualification email inside the same minute, which the pilot had never seen happen.

Here is what the audit found, in the order the findings mattered.

## What an AI sales agent audit tests: effects, not answers

The core method is to stop reading the conversation and start reading the side effects. For every tool the agent can call, I want to know four things: whether the call actually changed state, whether calling it twice changes state twice, whether the change can be undone, and who is allowed to authorise it. That grid, applied to six or seven tools, produces more actionable findings in a day than a week of prompt review.

![AI Sales Agent Audit: Why Write Paths Break Pilots](/images/blog/ai-sales-agent-poc-audit/1.jpg)

For this pilot the tool surface was `enrich_company`, `search_contacts`, `create_contact`, `update_deal_stage`, `send_email`, `create_calendar_event` and `log_activity`. Three of those are reads and are mostly boring. Four are irreversible from the prospect's point of view, and two had no idempotency story at all. That split is the finding. Everything else in the report is detail hanging off it.

The second method difference is replay. A Q&A audit can be evaluated with a golden set of questions. An action audit needs the tool layer pointed at a sandbox tenant so the same lead can be pushed through the agent ten times concurrently without anyone's real pipeline absorbing the damage. If a pilot has no sandbox CRM, building one is often the first half-day of the week, and it is worth it. You cannot test an agent's write path on production records and call it a test.

## The tool call that reported success and the record that never existed

The first finding was the one the team found hardest to believe. In roughly one call in forty, `create_contact` returned a 200 with a body the agent read as success, while the record never appeared. The cause was mundane: HubSpot rejected the payload on a required custom property, the integration layer caught the error, logged it at debug level, and returned a generic ok-true object to the model because the original author wanted the agent to keep the conversation moving rather than apologise to the prospect.

So the agent carried on. It wrote a qualification summary against a contact ID that did not resolve, booked the meeting, and told the prospect they were all set. The AE got a calendar invite with no CRM context behind it and assumed someone had forgotten to sync. Over six weeks that happened four or five times and was filed as a HubSpot quirk.

This class of defect is why I treat tool calling failures as an architectural question rather than a prompt question. I have written about [the three tool calling failures nobody dashboards](/en/blog/llm-tool-calling-failures-production), and the silent-success one is the most expensive because it is invisible by construction. The fix is not clever: every write tool returns the created or modified resource identifier, the wrapper re-reads it, and a mismatch raises to the agent as a hard failure the agent is not allowed to narrate past.

## One lead, two sessions, two calendar invites, one prospect who noticed

The concurrency finding was the CRM write race condition. The agent kept conversational state keyed on thread ID. A prospect who replied from their phone and then forwarded the thread to a colleague generated two threads about one company, and the system happily ran two sessions. Both qualified. Both wrote a deal. Both booked a slot. The prospect received two invites eleven seconds apart and asked, reasonably, whether anyone was home.

Under the AE's supervision this never surfaced, because at ten leads a day no two sessions overlapped. Replay it with twelve concurrent sessions against four seeded leads and it reproduces on the first run. The structural problem is that the lead, not the thread, is the entity that needs a lock, and nothing in the system had ever claimed ownership of a lead. The same lesson shows up in calendar-writing pilots, where I catalogued [the race conditions a working booking demo hides](/en/blog/ai-booking-pilot-poc-audit). The pattern is identical even though the business object differs.

A workable shape is to make the lead the unit of exclusion and give every externally visible action a deterministic key:

python
with advisory_lock(f"lead:{lead_id}"):
    if active_session_exists(lead_id):
        return defer(reason="lead already in conversation")
    send_email(to=lead.email,
               idempotency_key=f"{lead_id}:qualify:v3")

Deterministic keys are what let retries be safe. Without them, "retry on failure" and "do not spam the prospect" are in direct conflict and the retry wins.

## Where approval has to sit, and where it quietly didn't

The team believed they had a human in the loop. What they had was an AE who read things. There was no gate in the code, no queue, no state where an action waits. Once inbound opened up, that AE would stop reading, and the belief would persist for weeks after the behaviour it described had gone away.

My rule is that an action needs an approval gate when it is externally visible and not cheaply reversible. Sending an email to a named prospect qualifies. Moving a deal stage does not, because it is an internal field with an audit log and a one-click revert. Booking into an AE's calendar sits in between, and for this pilot I would gate it behind that AE's own confirmation rather than a generic reviewer, since they are the person whose time is being spent.

The practical version is a pending-actions table with a short expiry and a visible queue, not a prompt instruction telling the model to ask first. Models comply with that instruction most of the time, and most of the time is not an approval control. The same reasoning applies to the loop limits I describe in [the guardrails piece on runaway agents](/en/blog/ai-agent-loop-guardrails-production), where enforcement has to live outside the model to mean anything.

## Retry logic that turns one bad action into three billable ones

The last finding was a two-layer retry. The HTTP client retried idempotently on 5xx, which is fine. Above it, the agent framework retried the whole step when a tool raised, which meant a timeout on `send_email` after the provider had already accepted the message produced a second and sometimes a third send. Three near-identical emails to the same prospect, minutes apart, each one billed and each one visible.

Nested retries are easy to miss in review because each layer is individually defensible. They show up immediately under fault injection: fail the tool boundary with a timeout after the downstream call succeeds, then count the effects. In this pilot one injected timeout produced three sends. That is the number that gets a fix prioritised, and it is the sort of thing AI agent production readiness work has to measure rather than reason about.

## What week one looks like when the agent has already touched real leads

When a pilot has taken real actions, the first job is forensic rather than architectural. I reconcile what the agent believes it did against what the systems show, because that gap tells you how much of the pipeline data is trustworthy and whether any prospect received something nobody intended. For this composite that meant pulling every session, every tool call and every CRM object created in the pilot window and diffing them. Then the write path gets the four-question grid, then concurrency and fault injection, then the punchlist is ordered by whether a failure is reversible, not by how hard it is to fix. [The general shape of the week](/en/blog/what-is-a-poc-audit) is the same for any pilot. The action-taking variant just spends more of it in the sandbox tenant.

If you have an agent that writes to a CRM, sends on your domain or books on someone's calendar, a one-week POC Audit replays its real tool calls under concurrency and retry faults and hands back a 90-day plan naming which action needs a gate before the next lead reaches it. The [services page](/en/services) sets out what the week covers, and you can bring me the pilot through the [contact page](/en/contact).
