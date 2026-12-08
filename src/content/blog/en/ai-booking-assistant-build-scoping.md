---
title: "Scope an AI Booking Pilot Before You Write a Prompt"
description: "Learn how to scope an AI booking pilot by fixing data ownership, timezones, and state machines in writing before any code is built."
published: "2026-12-08"
tags: ["AI booking pilot", "scheduling systeem", "databasearchitectuur", "AI agent scoping"]
ogImage: "/images/blog/ai-booking-assistant-build-scoping/cover.jpg"
primaryService: "ai-features"
---
The usual explanation for a booking agent that double-books a slot is that language models are unpredictable. In scheduling, that explanation is almost always wrong, and believing it is expensive: it sends the team into prompt engineering when the defect lives in the data model. Almost every failure I find in a booking pilot was decidable on paper, months before anyone wrote a tool call. If you are about to sign a contract to build one, the cheapest hour of the project is the one where you scope an AI booking pilot as a set of ownership and state decisions instead of a conversational feature.

I catalogued the four race conditions a working booking demo hides in [the audit version of this post](/en/blog/ai-booking-pilot-poc-audit). What struck me afterwards is that none of them needed code to find. Each one maps cleanly to a question a scope document failed to answer, and each answer is a paragraph long.

So this is the pre-build list: the decisions I want fixed in writing before week one of a full build, because moving them in week five means rewriting the write path and re-testing everything that touches it.

## Those race conditions are scoping gaps wearing an AI costume

Double booking is not emergent behaviour. It happens because two code paths were allowed to create a calendar event without a shared lock, and nobody wrote down which one was authoritative. Duplicate bookings from a retried tool call happen because the write was not idempotent, and idempotency is a design property, not something a model can be instructed into. A cancellation that races a confirmation happens because the booking had no explicit states, so "cancelled" and "being confirmed" were not mutually exclusive in any enforceable sense.

Notice that none of those sentences mention the model. The agent is a very good natural language front end to a reservation system. If the reservation system underneath is a calendar API plus optimism, the agent will expose that faithfully and at speed, with far more concurrency than a receptionist ever produced.

That reframing matters commercially too. Booking AI race conditions discovered after launch get fixed under incident pressure, usually with a mutex bolted onto one code path while the other three writers keep going. Decided during scoping, they cost a page of the spec.

## Decide who owns the calendar write before anyone opens an IDE

The first line of a scheduling spec should name the system of record, and it should not be Google Calendar or Microsoft 365. Calendar APIs are good at display, invitations and free/busy reads. They are not reservation systems, they offer no range-exclusion guarantee, and they will happily accept four overlapping events for the same practitioner.

![Scope an AI Booking Pilot Before You Write a Prompt](/images/blog/ai-booking-assistant-build-scoping/1.jpg)

So the calendar integration architecture has one shape I will argue for in almost every build: your own database holds bookings, the external calendar is a projection of that database, and sync runs in one declared direction with a reconciliation job for drift. In Postgres the constraint that actually prevents the incident is a few lines:

sql
ALTER TABLE bookings ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (
    resource_id WITH =,
    tstzrange(starts_at, ends_at) WITH &&
  ) WHERE (state IN ('held', 'confirmed'));

With that in place, the second concurrent request fails at the database instead of succeeding in the calendar. The agent's job becomes handling a rejection gracefully, which is a prompt problem, and a tractable one.

The scope document needs three answers here. Which store is authoritative. What the other writers are, by name: reception in Outlook, the practitioner's phone, the legacy widget still live on the site, any two-way sync. And what happens to a booking created outside the agent, because if reception books directly into Outlook and your database never learns about it, your constraint protects a view of the world that is already wrong. That last question is where I usually find a hidden two weeks of work, which is also why it belongs in scoping rather than in a change request.

## Timezones are a storage decision you make once

Teams tend to file timezones under testing. Someone adds "verify DST handling" to a QA checklist and considers it covered. DST bugs are not test failures, they are storage failures, and a test can only tell you which wrong decision you already shipped.

Three things go in the data model, and they are not interchangeable:

- **Point-in-time events** get stored as UTC instants (`timestamptz`), always.
- **The resource's zone** gets stored as an IANA name, `Europe/Amsterdam`, not an offset. An offset like `+02:00` is a fact about one moment, and it silently rots when the clocks change.
- **Recurring rules and business hours** get stored as local wall time plus the zone, never flattened to UTC. "Every Tuesday at 09:00 in Amsterdam" is a different series than "every Tuesday at 08:00 UTC", and the two diverge twice a year.

Add the customer's zone separately, because a confirmation message that says 14:00 to someone in London when the appointment is 14:00 in Utrecht is a no-show you paid for. And decide in scoping whether the agent is allowed to infer a zone from conversation or must ask. Inference is pleasant and it is wrong often enough that for paid appointments I prefer an explicit confirmation of the zone in the message the customer receives.

## The state machine comes before the prompt

I want the booking lifecycle drawn before anyone writes a system prompt, because the prompt is downstream of it. A workable minimum:

`requested → held (TTL) → confirmed → completed`, with `cancelled` reachable from `held` and `confirmed`, and `no_show` only from `confirmed`.

The hold with an expiry is the piece most pilots skip, and skipping it is what produces phantom availability. A hold takes the slot out of circulation while the customer answers "yes, Tuesday at 14:00 works", and releases it after a defined window, which I usually set between five and fifteen minutes depending on how contended the resource is. Write the number into the spec. It drives both the user experience and the load on your reconciliation job.

Then specify which transitions are legal, who may trigger each one, and what is idempotent. Reschedule deserves its own line: it is either an atomic move within one transaction or a cancel plus a create, and those two choices produce different audit trails, different refund behaviour and different webhook payloads downstream. Picking one later means touching every integration. This is the same category of decision I describe in [the four architecture decisions to make first](/en/blog/ai-feature-architecture-decisions), applied to a domain where concurrency is the whole difficulty.

## Where the model's authority stops, in writing

The model gets read access to a lot and write access to very little. In a booking build I want the tool surface to look roughly like this: `search_availability`, `place_hold`, `confirm_booking`, `cancel_booking`, `escalate_to_human`. Payment capture, fee waivers, cancellation policy exceptions and overbooking do not appear on that list.

Policy stays deterministic. If a customer cancels 18 hours before a slot and the policy charges 50% inside 24 hours, a policy function computes that, and the model's job is to explain it in plain language. The moment an LLM can decide whether to waive a fee, you have handed a probabilistic system authority over money, and you will discover the cost of that in a support thread rather than a dashboard.

Payments get the same treatment in reverse order of intuition: authorise the card, create the booking, capture only after the booking write succeeds. If the write fails, void the authorisation. That ordering is one sentence in a spec and the difference between a refund process and a clean failure.

## What the SOW locks down in week one, and what it leaves open

An AI feature SOW scope that is useful here is specific about the invariants and deliberately loose about the surface. Fix these in week one:

- the system of record and the overlap constraint
- the full list of calendar writers and the sync direction
- the timezone storage model
- the state machine, including hold TTL and reschedule semantics
- the tool list with write authority, and what is explicitly out of the model's reach
- failure semantics for every partial write (hold succeeded, calendar failed; payment captured, booking failed)
- acceptance tests that include concurrent requests for the same slot, not just load across different slots

Leave open: model choice, prompt wording, which channels carry confirmations, how the FAQ content gets retrieved, and most of the conversational design. Those change weekly without touching the write path, so freezing them early buys nothing and costs flexibility. If you are collecting quotes from several builders, [a spec that states the invariants](/en/blog/ai-feature-spec-template-vendor-quotes) is also the fastest way to see which vendors have shipped a scheduling system before. The ones who have will push back on your hold TTL. The ones who haven't will quote the conversation layer and price the rest as integration, which is exactly the gap [most AI feature quotes leave unpriced](/en/blog/full-ai-feature-build-scope-cost).

## Scope an AI booking pilot so the audit has nothing left to find

A booking assistant built this way is not harder to build than one built on hope. It is roughly the same amount of code, arranged so concurrency is handled by a database constraint and a state machine instead of by luck and later patches. The difference shows up in month three, when reception starts booking in Outlook again and nothing breaks.

A Full Build runs six to twelve weeks and covers exactly this: the scoping decisions above, then the calendar write path, the timezone model, the confirmation state machine and the agent on top of them, owned end to end by one senior engineer. If you are holding an unsigned scope document for an AI scheduling assistant build, that is the right week to go through it. The [services page](/en/services) has the shape of the engagement, and you can send me the draft scope through [contact](/en/contact) if you want the decisions above checked against it before you sign.
