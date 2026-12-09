---
title: "AI Project Engineer Hire: Secondment, Gig or Fixed Scope?"
description: "An AI project engineer hire can mean three different contracts. Learn to read the acceptance clause so you know what you actually bought."
published: "2026-12-09"
tags: ["AI project engineer hire", "detachering", "freelance opdracht", "fixed-scope project", "schijnzelfstandigheid"]
ogImage: "/images/blog/ai-project-engineer-engagement-shapes/cover.jpg"
primaryService: "ai-features"
---
The request usually goes out three ways at once. Someone writes two paragraphs describing the AI feature, forwards it to the staffing agency they already have a framework contract with, posts a shortened version on a freelance marketplace, and emails two or three independent engineers whose sites look like they have shipped something real. Within a week the replies land. The agency sends a CV and an hourly rate. The marketplace fills with proposals quoting a fixed number of hours. The independent engineer sends back questions, then a scope document with dates in it.

All three are answering the same words. An AI project engineer hire reads, from the outside, like one thing you can compare on rate. It is three different contracts, and what each one obligates the supplier to deliver is not even in the same category. One commits a person's calendar, one commits a task output, one commits a working feature. The quote that looks cheapest per day is frequently the one that commits least.

I have been on the supplier side of all three shapes in the Netherlands, and the confusion is predictable enough to be worth mapping before you compare numbers.

## The opdracht you described is not the opdracht that gets booked

Watch what happens to your two-paragraph spec inside each supplier. The staffing agency's recruiter does not scope it. They convert it into a role profile: seniority, stack keywords, start date, duration in months, hours per week. By the time it reaches a candidate, "build a RAG assistant over our contract archive" has become "senior Python/LLM engineer, 32 hours, 6 months, start January". Scope is gone, because scope is not what the agency sells.

The marketplace does something different and equally lossy. Your spec becomes a listing, and proposals come back priced against whatever each freelancer assumed you meant. Nobody asks whether the contract archive is 400 PDFs or 40,000, whether half of them are scans, or who owns the Azure tenant. The spread between the cheapest and most expensive proposal is usually not a quality signal. It is a measure of how differently people guessed.

The independent project engineer has to scope it, because the quote is a commitment. That is why the reply is slow and full of questions about data, access, existing code and who signs off. The friction is the product. If nobody is asking you uncomfortable questions in week zero, nobody has taken on the risk of being wrong.

## What an AI project engineer hire actually commits to, in three shapes

Strip off the sales language and each shape commits to exactly one thing.

![AI Project Engineer Hire: Secondment, Gig or Fixed Scope?](/images/blog/ai-project-engineer-engagement-shapes/1.jpg)

- **Detachering / secondment.** The commitment is availability. An engineer is present for an agreed number of hours per week, works under your direction, and your team decides what they do each sprint. The supplier's obligation ends at supplying a qualified person. If the feature does not ship, the invoices were still correct.
- **Marketplace gig.** The commitment is a described output. A prompt pipeline, a fine-tuned classifier, an API endpoint, delivered "as described" and judged against the listing text. Escrow and dispute resolution exist, and both are built to answer "was the described thing delivered", not "does it hold up in production with real users".
- **Fixed-scope project engagement.** The commitment is a defined feature running in your environment, against acceptance criteria written before work starts, with handover. The engineer carries the risk of having estimated badly.

None of these is dishonest. They are tools for different problems. The failure mode is buying one while believing you bought another, which happens constantly because all three are sold with the word "opdracht" and all three quote a rate.

## Fixed scope, written in weeks and deliverables

A real project engagement looks boring on paper. Six to twelve weeks for a full AI feature build, broken into milestones that each produce something you can inspect. Week one or two is data and access reality: can the engineer actually reach the source systems, what state is the data in, what does the current baseline look like. Then a thin end-to-end path, then the evaluation harness, then the production surfaces nobody prices (auth, rate limits, logging, cost attribution, failure handling, the admin view someone will need by month two).

The useful detail is that deliverables are named per milestone and payment follows them, not the calendar. I have written about why [milestone-based payment beats calendar-based SOWs](/en/blog/ai-feature-build-milestones-payment) and what happens to a build when the two drift apart. The other half of that is the acceptance definition: a number on a frozen eval set, a p95 latency target, a cost-per-request ceiling, a documented handover. Without those, "fixed scope" is a slogan.

This shape also prices the layers that quotes usually skip. When I compare proposals for the same feature, the cheap ones are almost always pricing three of the [seven layers a full AI feature build actually contains](/en/blog/full-ai-feature-build-scope-cost): the model call, the prompt, and a UI. The missing four are where the weeks go.

## What a day-rate secondment gets right, and what it never will

Secondment is the correct answer more often than vendors like me admit. If you already have two or three engineers who know your stack and you need a fourth pair of hands with LLM experience, buying hours is clean, flexible and fast to start. It is also the right shape when the work is genuinely exploratory: a month of spiking retrieval strategies against messy data, where fixing scope in advance would mean fixing the wrong scope.

What it will never do is own an outcome. There is nobody on the other side of the table who has agreed that the feature works. Direction is yours, so the sequencing mistakes are yours, and in practice the sequencing mistakes are what kill AI builds. The seconded engineer builds what the backlog says. If the backlog says "improve the prompt" for six weeks while the real problem is that chunking destroyed the document structure, the invoices keep arriving and the feature keeps not working.

There is a Dutch wrinkle worth naming. Since enforcement on schijnzelfstandigheid resumed at the start of 2025, the practical difference between an opdracht and disguised employment has consequences for the client, not just the contractor. A long-running day-rate arrangement where your lead decides the work, embedded in your team, on your tooling, under your direction, looks structurally like employment. A fixed-scope engagement with its own deliverables, its own method and its own risk does not. If you are hiring for a defined project anyway, the cleaner contract shape is also the cleaner tax position.

## The marketplace freelancer, and where the ceiling sits

For bounded, verifiable tasks, marketplaces work well. An OCR pipeline for a known document type, a scraper, an evaluation dataset built by hand, a Streamlit prototype to show an investor. The output is inspectable in an afternoon and nobody needs to understand your architecture.

The ceiling appears the moment the work touches your production surface. Three things are structurally missing. There is no obligation to hand over anything beyond the artifact, so you get code without the reasoning, no runbook and no eval set. There is no continuity commitment, so the person who built the retrieval layer is unreachable in month three when a model update changes its behaviour. And the dispute mechanism rewards literal delivery, which quietly pushes a freelance AI project engineer toward building what the listing said instead of flagging that the listing was wrong.

I have taken over enough of these to recognise the handwriting. The work is often not bad. It is unowned, which is a different problem, and [taking over a stalled build reprices from zero rather than from half](/en/blog/ai-feature-build-takeover-stalled-project) precisely because unowned code has no verified behaviour to build on.

## The same opdracht priced three ways

Take one concrete deliverable: an internal assistant over roughly 8,000 contracts, with citations, access control per team, an eval set, cost tracking and a deploy in your own Azure tenant. Call it a twelve-week scope for one senior engineer. The ranges below are what I see quoted in the Dutch market at the end of 2026, excluding VAT. Treat them as orientation, not a price list.

**Secondment.** Senior AI engineers come through agencies at roughly €110 to €150 per hour to the client, margin included. At 40 hours a week for twelve weeks that is somewhere around €53,000 to €72,000. You have bought 480 hours of availability. Whether the assistant is live at the end depends on your sequencing, your product decisions and how much of your own engineering time went into directing the work. Budget that time, because it is typically a day a week of someone senior.

**Marketplace.** Proposals for "RAG assistant over contracts" land anywhere from €4,000 to €35,000, and the spread tells you the scope was interpreted differently every time. The low end is a prototype against a sample of documents. The high end is usually a small studio quoting something closer to a real build. What almost none of them price is access control per team, the eval harness, or what happens when the first 500 real queries arrive.

**Fixed-scope build.** Priced against the twelve-week scope and the milestones in it, which lands in a similar band to the secondment number, sometimes above it. The difference is not the total. It is that the estimate is the supplier's risk, acceptance criteria are written before the first commit, and the week spent discovering that 2,000 of the contracts are scanned faxes is not billed to you as a surprise.

Comparing day rate vs fixed scope AI build on rate alone is the mistake. Compare what each number obligates.

## The clause that tells you which one you actually signed

Skip to the end of the contract and find the acceptance mechanism. It settles the question in about ninety seconds.

If payment is triggered by approved timesheets, you bought hours. The word "project" in the title changes nothing. If payment is triggered by "delivery of the agreed work as described in Annex A" and Annex A contains no measurable criteria, you bought a marketplace gig with better letterhead. If payment is triggered by milestones whose acceptance is defined by numbers you can reproduce, with a rework obligation when they are not met, you bought a project engagement.

Three supporting clauses confirm the reading. Who pays for rework when a milestone fails acceptance. Whether handover artifacts (eval set, runbook, architecture notes, deploy pipeline) are named deliverables or goodwill. And what the notice period looks like: a two-week notice on a "project" is a staffing arrangement with a different label. Writing criteria that survive this test is its own skill, and [acceptance criteria that hold up in a milestone fight](/en/blog/ai-feature-acceptance-criteria-contract) are specific, measured on a frozen dataset, and agreed before anyone writes a prompt.

## Which shape fits a defined AI feature

If the scope is genuinely undefined, buy hours and keep the commitment short. If the task is small and verifiable, the marketplace is fine. If you have an existing team that needs capacity rather than ownership, secondment is honest and efficient. The broader trade-off between agencies, freelancers and a single owner is laid out in [agency vs freelancer vs full build for a Dutch AI MVP](/en/blog/ai-feature-mvp-netherlands-build-options) and in [how to hire an AI engineer in the Netherlands](/en/blog/hire-ai-engineer-netherlands).

For a defined AI feature that has to work with real users, a fixed-scope engagement is the only shape where someone other than you is accountable for it working. That is what a Full Build is: six to twelve weeks, one senior engineer owning the feature and the product around it end to end, milestones with acceptance criteria, handover included. The [services page](/en/services) has the scope in detail, and if you have a spec and two quotes you cannot compare, send them over via [contact](/en/contact) and I will tell you which shape each one actually is.
