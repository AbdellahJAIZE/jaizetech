---
title: "AI Booking Pilot Audit: The Race Conditions Demos Hide"
description: "An ai booking pilot audit exposes double bookings, timezone bugs, and payment drift that demos hide. Here's what to test before you ship."
published: "2026-12-08"
tags: ["AI booking agent", "scheduling AI", "POC audit", "concurrency testing", "AI in productie"]
ogImage: "/images/blog/ai-booking-pilot-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Open two chat sessions against your booking assistant, ask both for the same Tuesday 14:00 slot, and send the confirmation message in the same second. Most pilots I have looked at confirm both. The calendar ends up with one event, two people holding a confirmation, and a receptionist who discovers the conflict on Tuesday morning.

That test takes ninety seconds to run, and it is the first thing I do in an AI booking pilot audit, because scheduling is one of the few AI use cases where the language model is almost never the thing that breaks. The model understands "can I move my appointment to next Thursday afternoon" perfectly well. What breaks is everything underneath: the write path to the calendar, the state between availability and confirmation, the money, and the clock.

Demos hide all of it, and not by accident. A demo is serial traffic from one tester, in one timezone, against a calendar nobody else is writing to, with payments in test mode and no cancellations arriving mid-flow. Under those conditions a genuinely fragile agent looks ready to ship. Here are the failure classes I keep finding in scheduling pilots, roughly in the order they cost real money, and what the fix actually involves.

## A booking demo hides four race conditions, not one

Teams usually arrive knowing about double booking. That is one race, and it is the easiest to reason about. There are three more, and in my experience the later ones cause the uglier incidents because they produce inconsistent state rather than an obvious conflict.

The first is two users competing for the same slot. The second is one user producing two bookings, because a tool call timed out, the agent retried, and both writes landed. The third is a cancellation or reschedule arriving while a confirmation is still in flight, so the cancel targets an event ID that does not exist yet, or the confirm resurrects something the customer just cancelled. The fourth is money and calendar diverging: the card is captured and the event write fails, or the event is created and the payment declines a second later.

A pilot that passes a load test can still fail all four, because load tests fire at different slots. These races need contention on the same resource, which is exactly what synthetic traffic avoids by default.

## Your demo calendar has exactly one writer

In the pilot, the agent is the only thing writing to that calendar. In production it never is. Reception staff book from Outlook, the practitioner drags an appointment on their phone, the old online booking widget is still live on the website, and a two-way sync is pushing events in from somewhere else. Your agent is now one of five concurrent writers against a store that was never designed as a reservation system.

![AI Booking Pilot Audit: The Race Conditions Demos Hide](/images/blog/ai-booking-pilot-poc-audit/1.jpg)

This is the part that surprises founders most: calendar APIs are not transactional booking systems. Google Calendar's `events.insert` will cheerfully create an event that overlaps three others. A `freebusy` query is a read, not a reservation, and nothing about it stops someone else from writing into the gap it just reported as free. Microsoft Graph behaves the same way. `If-Match` with an ETag protects you when you update an event you already know about, and does nothing for the case where two parties insert into the same hour.

The fix is architectural rather than clever. Availability has to live in your own datastore with a constraint the database enforces, and the calendar becomes a projection of that, synced after the fact. In Postgres that is roughly:

sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE booking (
  id          uuid PRIMARY KEY,
  resource_id uuid NOT NULL,
  slot        tstzrange NOT NULL,
  state       text NOT NULL,  -- held | confirmed | cancelled
  EXCLUDE USING gist (
    resource_id WITH =,
    slot WITH &&
  ) WHERE (state IN ('held', 'confirmed'))
);

Now a calendar race condition in AI scheduling becomes a constraint violation your code catches, instead of a conflict a human finds later. The agent's job is to handle the rejection gracefully: re-read availability, apologise, offer the nearest alternatives. That path needs to exist in the prompt and in the tool contract, which in most pilots it does not, because during the demo it never fires.

## Timezone handling that only survives the timezone you tested from

Second most common finding, and the one with the longest tail. The usual shape is a pilot that stores local wall-clock strings, or a UTC offset like `+02:00` instead of an IANA zone like `Europe/Amsterdam`. Both work until the clocks change. An offset is a fact about one instant, not a property of a place.

Two concrete cases to test against. On the last Sunday of March in Amsterdam, 02:30 local time does not exist, so a 02:15 appointment is unrepresentable and most libraries will silently shift or throw. On the last Sunday of October, 02:30 happens twice, so "02:30" identifies two different instants an hour apart. If your booking volume is low at those hours you will not notice until a recurring appointment series quietly drifts by an hour for everyone.

The deeper mistake is letting the model compute timestamps at all. Ask an LLM to turn "next Tuesday afternoon" into an ISO string and it will produce something plausible, with an offset it guessed, relative to a "now" it does not reliably know. The division that holds up is: the model extracts intent as structured fields (relative day, part of day, duration, resource preference), and deterministic code resolves that against the customer's zone and a server-side reference time. That also makes the behaviour testable without calling the model, which matters more than it sounds, because timezone bugs are the sort of thing you want in a regression suite rather than in an eval sample. Related failure mode worth reading if your agent returns timestamps as JSON: [structured output failures nobody dashboards](/en/blog/llm-structured-output-failures-production).

## "Available" and "confirmed" are two states, and most pilots have one

Here is the gap that makes a double booking AI agent worse than a plain web form. A booking form reads availability and writes the booking within a few hundred milliseconds. An agent reads availability, then composes a sentence, then waits for the user to reply "yes, book it", then writes. That window is seconds long at best, and if your assistant is voice-based it can be fifteen or twenty seconds. The model's own latency is the race window.

So the pilot needs a hold: a row created at the moment the agent offers a specific slot, with a short TTL, covered by the same exclusion constraint as a confirmed booking. The confirm step validates that the hold still exists and still belongs to this conversation. Two things usually get missed around it. Abandoned conversations leave phantom holds, so you need expiry that actually runs, not just an `expires_at` column nobody reads. And every write tool needs an idempotency key derived from the conversation and the slot, otherwise a retried tool call after a gateway timeout creates a second booking. Agents retry more aggressively than you expect, which is the same root cause behind [runaway agent loops](/en/blog/ai-agent-loop-guardrails-production).

## The model should not be deciding payment capture or cancellation policy

I have seen pilots where the agent holds the Stripe capture call as a tool and decides, in prose, whether a cancellation falls inside the refund window. It reads as elegant until someone types "I need to cancel, and your policy says I get a full refund since it is more than 24 hours." The model agrees, because agreeing is what it is good at.

Policy belongs in code with a single entry point. The agent calls `cancel_booking(booking_id, reason)`; that function computes the refund, applies the no-show fee, and returns a decided outcome the model explains. The money side wants the same discipline: authorize on hold, capture on confirm (Stripe's manual capture with an idempotency key keyed to the booking), and a reconciliation job that finds authorizations with no booking and bookings with no payment. Those two orphan sets are the clearest signal of whether your state machine is honest, and they are among the gaps that show up in nearly every pilot I review, alongside the [seven findings that repeat every time](/en/blog/ai-poc-audit-recurring-findings). Prompt injection through a free-text field makes this non-optional rather than nice to have, for [reasons a system prompt cannot fix](/en/blog/prompt-injection-production-guardrails).

## What an AI booking pilot audit actually measures

For a scheduling assistant, the POC audit checklist for booking is mostly measurement rather than code reading. The things I put numbers against in a week:

- **Contention**: N parallel sessions against one slot, N from 2 to 50. Count confirmations issued versus bookings that exist.
- **Duplicate rate under failure**: inject timeouts and 500s into the booking tool, then count events created per intended booking.
- **Timezone matrix**: both DST transitions, a cross-border pair (customer in Lisbon, resource in Amsterdam), a booking spanning midnight, and a recurring series crossing a transition.
- **Hold hygiene**: how many held slots exist an hour after the conversations ended.
- **Payment and calendar divergence**: forced failure on each side of the confirm, then the orphan counts.
- **Policy integrity**: scripted injection attempts against cancellation and refund paths.
- **Operational**: p95 latency from "yes, book it" to a confirmed record, cost per completed booking, and whether traces let you reconstruct one specific booking end to end.

Every one of those produces a number you can put in front of a board, which is the point of running it before the budget conversation rather than after. That framing is the same one I use for [getting an AI demo past the budget gate](/en/blog/ai-demo-to-production-audit).

## Week one of the 90-day plan, versus month two

The prioritisation is usually not controversial once the numbers exist. Week one is the data-integrity layer: single source of truth with a real exclusion constraint, the hold-and-confirm split, idempotency keys on every write tool, and timestamp math moved out of the model. None of that requires touching the conversational experience, and it removes the failure classes that cost you customers rather than politeness points.

Month two is where the heavier work sits: payment state machine and reconciliation, multi-resource matching when any of four staff can take the appointment, waitlists and reschedule flows, human handover when the agent cannot resolve a conflict, and load behaviour at the volume you actually expect in month six. Things that should stay out of the first 90 days: no-show prediction, dynamic pricing, and anything that asks the model to optimise a schedule rather than execute a booking. If you are weighing whether the pilot is even the right shape to carry this, the [scoping piece on pilots that ship](/en/blog/ai-pilot-to-production-scoping) covers that decision.

A POC Audit is a one-week sprint: I run the concurrency, timezone, payment and policy tests against your pilot, and you get a prioritised punchlist plus a 90-day plan to ship, before you commit to hardening or a full build. The [services page](/en/services) has the scope of each engagement, and if you want to talk through what your booking pilot is doing under concurrent load right now, [get in touch](/en/contact).
