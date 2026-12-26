---
title: "Fixed Price AI Build Contract: Which Risk Lands on You?"
description: "A fixed price AI build contract transfers risk, it doesn't remove it. Here's how to decide between fixed price, T&M, and a hybrid structure."
published: "2026-12-26"
tags: ["AI development contracts", "fixed price", "time and materials", "software procurement", "AI build scope"]
ogImage: "/images/blog/fixed-price-vs-time-materials-ai-build/cover.jpg"
primaryService: "ai-features"
---
Two proposals for the same AI feature land in the same week. Vendor A quotes a single fixed number for ten weeks, with the scope described in four paragraphs. Vendor B quotes a day rate against an estimated 45 to 60 engineering days, plus a weekly burn report. The fixed quote sits roughly in the middle of Vendor B's range. These are hypothetical figures, but that shape is real and it is the shape of the decision: one column looks like certainty, the other looks like exposure, so most buyers lean toward the fixed price AI build contract on reflex.

That reflex reads the wrong column. Neither model makes a build cheaper, faster, or better. Each one transfers a specific risk to a specific party, and the only question worth twenty minutes of your time is which of those risks you can absorb if it lands. I have priced and run six-to-twelve-week builds both ways, and the pattern is consistent: the contract model matters far less than how well the scope was defined before either number was written down.

So here is the same build, quoted both ways, with what each model actually protects and where it quietly fails you.

## Two quotes, two numbers, same ten-week scope

Take a support assistant for a B2B SaaS company. The scope on both proposals reads something like: retrieval over roughly 40,000 historical tickets and a product documentation site, an answer surface in the existing agent console, escalation to a human when confidence is low, Dutch and English, deployed to the client's own cloud account.

Four paragraphs. Both vendors read the same four paragraphs. Now count what those paragraphs do not say.

- What "correct answer" means, and who scores it
- Whether the ticket export is clean, deduplicated, and legally usable as training or retrieval data
- Whether the agent console has a documented extension API or whether someone reverse-engineers a React bundle
- What the escalation threshold is, and who tunes it after launch
- Whether Dutch answers must match English quality or merely be acceptable

Every one of those is worth days. Several are worth weeks. Vendor A has to price all of them blind and still name one number. Vendor B does not have to price them at all, which is both the honest answer and the convenient one.

## What a fixed price AI build contract actually fixes

A fixed price fixes exactly one thing: the amount you pay for the scope as written, if the scope as written turns out to be what gets built. That is a genuinely valuable guarantee and I am not going to pretend otherwise. If you have a board commitment, a hard budget line, or a launch tied to a trade show, a number you can defend internally is worth paying for.

![Fixed Price AI Build Contract: Which Risk Lands on You?](/images/blog/fixed-price-vs-time-materials-ai-build/1.jpg)

What it does not fix is everything downstream of the ambiguity. Three things happen to a fixed price when the scope is soft.

First, the unknowns get priced as a premium. A vendor who cannot see your data, your legacy API, or your quality bar adds contingency. In my experience that is somewhere in the 20 to 30 percent range on an AI build, and you pay it whether or not the risk materialises. If the ticket export turns out to be clean, the vendor keeps the margin. That is not dishonest, it is the correct response to being asked to absorb variance.

Second, ambiguity starts resolving in the vendor's favour, because it has to. Under a fixed price, every hour spent on something not clearly in the four paragraphs comes out of margin. So "escalation when confidence is low" becomes a hardcoded threshold rather than a tuned one, and you end up in a change-order conversation about something you assumed was included. This is the mechanism behind most [AI build scope creep](/en/blog/ai-feature-build-scope-creep) fights, and it is structural rather than a sign of a bad vendor.

Third, schedule pressure lands on the invisible work. When week eight arrives and retrieval quality is not where it needs to be, the things that get cut are the eval suite, the monitoring, the prompt versioning, and the handover documentation, because none of those are what the demo shows. You will not notice for a quarter. Then you will notice all at once.

## What time and materials protects, and how it gets abused

A time and materials contract removes the contingency premium and removes the vendor's incentive to interpret your scope narrowly. On a build where the first three weeks genuinely change what the right architecture is, that alignment is worth real money. It also gives you something a fixed price cannot: the option to change your mind in week five without triggering a renegotiation, which on AI work happens more often than anyone plans for.

The abuse patterns are well known and all of them are preventable in the SOW.

- **The estimate that is not an estimate.** "45 to 60 days" with no obligation to flag when day 50 approaches. Require a written variance notice at 75 percent of the estimate, before the overrun, not with the invoice.
- **Staffing substitution.** You met a senior engineer in the sales call and get two mid-level engineers learning your domain on your budget. Name the individuals and require written consent for substitution.
- **Open-ended discovery.** Three weeks of "alignment workshops" that produce a document you could have written. Cap discovery as its own phase with a deliverable attached.
- **No burn visibility.** You find out about the overrun in month two. Weekly hours by person, against the estimate, as a contract obligation.
- **No end condition.** This is the real one. Time and materials with no acceptance criteria does not terminate, it just gets defunded. Measurable [acceptance criteria for an AI feature](/en/blog/ai-feature-acceptance-criteria-contract) matter more under T&M than under fixed price, not less.

## The hybrid structure most well-run full builds actually use

Almost every well-run full build I have been part of lands somewhere in the middle, and not as a compromise. It is a better description of reality, because the two halves of an AI build carry genuinely different amounts of uncertainty.

Fix the parts that are knowable:

- Week one data readiness and environment setup
- Integration plumbing against a documented, stable API
- Infrastructure, deployment, CI, secrets handling
- The handover package: repository, eval suite, runbook, documentation

Run time and materials, or a capped allowance, on the parts that are not:

- Retrieval quality tuning until the eval threshold is met
- Integration against undocumented or legacy systems
- The post-pilot feedback tail, where real users reveal the gap between your eval set and reality

The cleanest version of this is phase-gated. Phase one is fixed and short, typically the data readiness and architecture week. At the gate, the vendor prices phase two fixed, because by then the unknowns that made the first number a guess have been removed. You get a firm number on the expensive part, and the vendor is pricing something they have actually looked at. Tie each phase to [milestone-based rather than calendar-based payments](/en/blog/ai-feature-build-milestones-payment) and you also get a clean exit at every gate.

## Three scope questions that decide which model protects you

Before you compare the numbers, answer these. They will usually settle it.

**1. Can you write the acceptance test today?** Not the feature description. The pass condition: this eval set, this threshold, measured this way. If you can, a fixed price is an honest instrument and you should take it. If you cannot, any fixed price you receive is a guess with a premium attached, and you are paying for the vendor's uncertainty about your own data.

**2. Who owns the dependencies the schedule runs through?** If the vendor is waiting on your data team, your security review, or the one person who understands the legacy ERP, a fixed price makes them price your internal delays. They will, and they should. Under T&M you pay for your own delays directly, which is uncomfortable but at least accurate.

**3. Can you absorb a 30 percent overrun, in cash and in calendar?** If the answer is no on either axis, buy certainty on the critical path and accept the premium. If you have flexibility on both, T&M with a not-to-exceed and weekly burn reporting will usually cost you less and give you a better product, because nobody is defending margin against your change requests.

## What belongs in the SOW whichever model you sign

The contract model is the second decision. These clauses do more for you than either model does, and they are identical in both:

- Acceptance criteria stated as measurable thresholds on a named dataset you hold
- Milestone payments tied to accepted deliverables, not elapsed weeks
- A change-order mechanism with a stated rate and a response time, so changes are priced in days rather than negotiated in weeks
- Named engineers, with a substitution clause
- Weekly artefacts: burn against estimate, eval pass rate, open risks
- Termination for convenience at any phase boundary, with the work in progress handed over
- IP and repository transfer on payment, with full git history

A vendor who will commit to all seven is usually safe under either pricing model. A vendor who will commit to none is not made safe by a fixed number on page one. If you are still working out which layers of the build the quotes even cover, start with [what a full build actually contains](/en/blog/full-ai-feature-build-scope-cost) before you compare prices.

A Full Build with me runs six to twelve weeks, usually phase-gated for exactly the reason above: the first phase removes the unknowns, and the rest gets priced against something real instead of four paragraphs. The [services page](/en/services) sets out what that covers, and if you have two proposals in front of you right now, send them over via [contact](/en/contact) and I will tell you which risks each one is actually moving onto you.
