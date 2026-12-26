---
title: "The AI Build Staffing Clause Most SOWs Quietly Skip"
description: "An AI build staffing clause names who codes your build, their seniority and hours, and what happens if they're swapped mid-project."
published: "2026-12-26"
tags: ["AI build staffing clause", "SOW", "vendor management", "AI engineering", "contract negotiation"]
ogImage: "/images/blog/ai-build-named-engineer-clause/cover.jpg"
primaryService: "ai-features"
---
The signature page of a six-to-twelve-week AI build SOW names a company, a scope, a price and a date. It almost never names a person. Buyers treat that as a formality: the senior engineer who spent two calls picking apart their retrieval pipeline and asking uncomfortable questions about their Postgres schema is obviously the one who will write the code. An **AI build staffing clause** is the only mechanism that turns "obviously" into something you can hold anyone to, and most SOWs I get asked to review do not have one.

What they have instead is a sentence like "Supplier shall assign suitably qualified personnel." Read that for what it does: it reserves the vendor's right to staff your build with whoever is free on the Monday the project starts, with "suitably qualified" graded by the party doing the assigning. I have watched that one sentence decide the outcome of builds that were scoped competently and delivered badly. It stays invisible until roughly week three, when the architecture decisions you discussed during the sales process quietly get re-made by someone who was not in that room.

Most contract reviews skip this, because asking feels like distrust rather than diligence. It sits in the same category as who owns the cloud account or what "handover" legally means, and it deserves the same hour of work.

## The sales call and the build weeks are two different staffing decisions

Agencies are not lying when they put a strong engineer on a pitch. They are allocating their scarcest asset where it converts. A senior engineer who can read your codebase live, name the three things that will break your RAG at 200 concurrent users, and sketch an eval harness on a call is worth more in a sales conversation than in a sprint, and every agency with more than four engineers knows this. The person is real, the expertise is real, and the quote they produced is probably good. None of that tells you how many hours of their week the project gets after signature.

The usual shape is a technical lead with a percentage allocation (often 10 to 20 percent, sometimes described as "oversight" or "architecture support") and one or two implementation engineers doing the actual commits. That can work. I have seen it work. It stops working when the implementation engineer has never shipped an LLM feature to production, because the failure modes in this domain are not the ones a competent generalist backend engineer has internalised. Retry semantics that double-charge a user, streaming responses that fail in ways the happy path never shows, prompt changes shipped with no versioning, cost that scales with a customer you did not model: these are learned, not reasoned from first principles. A good generalist will learn them. On your budget, during your build, and you will pay for the learning twice because the first version ships and then gets rewritten.

Worth settling before you negotiate: a vendor who staffs this way may be running a perfectly normal services business rather than a **bait and switch agency build**. You do not need to decide which one you are dealing with. You need the staffing written down in enough detail to price it.

## What an AI build staffing clause actually has to name

A usable clause specifies four things, and each one maps to a question that otherwise gets answered after you have paid the first invoice: who, at what seniority, for how much of their time, and what happens when that changes.

![The AI Build Staffing Clause Most SOWs Quietly Skip](/images/blog/ai-build-named-engineer-clause/1.jpg)

Naming the individual is the strongest version and the one vendors push back on hardest. A workable middle ground names the individual as Key Personnel, states a minimum time allocation as a percentage or a day count, and defines the seniority bar that any replacement must clear in terms you can verify rather than adjectives the vendor grades themselves. Something close to this:
Key Personnel: [Name], Senior AI Engineer, minimum 24 hours per
week on Client work for the duration of the Build Phase.

Replacement of Key Personnel requires: (a) 10 business days'
written notice except in cases of illness, resignation or
termination of employment; (b) a proposed replacement with
demonstrable production experience on at least two LLM or
computer-vision features operating under live user load,
evidenced by a technical reference or a code walkthrough; and
(c) Client's right to a 60-minute technical interview with the
proposed replacement before their first chargeable day.

Client may reject a proposed replacement once per engagement
without cause.

The phrase doing the work there is "production experience under live user load". Years on a CV track that badly. Plenty of engineers with eight years of backend work have never watched an LLM feature behave badly with real users on it, and plenty with two years have, because they shipped one in 2024 and then spent six months fixing it. Write the bar as something the person has already done.

The time allocation matters more than buyers expect. A named engineer at 10 percent is an advisor with a title, and the clause buys you a comfortable feeling with no delivery consequence attached to it. If the SOW says the named person owns the build, their hours should look like someone who owns the build.

## Which vendor resistance is honest, and which is a tell

Push on this clause and you will get objections. Some of them are correct.

Start with the legitimate one: an agency genuinely cannot guarantee a specific human for twelve weeks, because people get ill, resign, or get pulled into an incident on another account that is contractually more urgent than yours. A vendor who signs an absolute guarantee with no substitution path is either not reading the clause or planning to breach it. When someone says "I will name them and commit to a replacement process, but I will not promise that no human event occurs", they are being straight with you. Take that deal.

The second honest objection is that your clause, written too tightly, blocks them from adding help. If the named engineer wants a second pair of hands for the frontend work in weeks seven and eight, a clause that forbids anyone else from touching the repo works against your own delivery date. Scope the clause to the AI engineering work rather than to every commit.

The tell has a different texture. It sounds like "we work as a team, so we don't assign individuals", or "our process is what delivers quality, not any one person", or an offer to name a role instead of a human. Those answers are reasonable in a large systems integration. On a six-to-twelve-week AI build they usually mean the senior engineer you spoke to carries four accounts and your sprints are going to whoever is on the bench. The quickest way to confirm it: ask who the named person is, then ask what else they are assigned to during your build weeks. A vendor who staffs honestly answers that in one sentence. A vendor who does not will reframe the question.

## Ramp-up costs weeks even when the replacement is excellent

Assume the swap is legitimate and the replacement is genuinely strong. You still lose time, and the SOW almost never says who pays for it.

An engineer joining an in-flight AI build in week five inherits a prompt structure with undocumented reasoning behind it, an eval set whose edge cases encode decisions made in a conversation they were not part of, an architecture choice that looks wrong without the constraint that produced it, and a retrieval configuration tuned against a corpus they have not read. In my experience the honest ramp cost on a build of this size is one to two weeks before the new person commits at the previous velocity, and some of those days get spent re-litigating decisions that were already settled.

Under fixed price, that cost lands on the vendor, which is one of the better arguments for [fixed price over time and materials on a build like this](/en/blog/fixed-price-vs-time-materials-ai-build). Under T&M it lands on you, invisibly, as hours that look like progress on a burn-down. If you are signing T&M, add one line: replacement ramp-up time is non-chargeable up to a stated cap. Watch how fast that line gets negotiated, because the reaction tells you how often they expect to use the substitution path.

## Where the clause stops mattering

This problem has a structural version and a structural answer. The risk exists because the vendor has a bench. **AI build team continuity** only becomes a question you have to ask once there is more than one person who could plausibly do the work.

Hire a solo senior engineer for a full build and there is nobody to swap to. The person who scoped it writes it, the architecture decisions and the implementation live in one head, and the ramp-up cost falls away because no handoff happens inside the build. The trade is real and worth stating plainly: you carry concentration risk (illness, a bus, a competing offer) and you cannot parallelise the way a four-person team can. I have argued before that [one senior engineer usually out-delivers four on a feature of this size](/en/blog/ai-feature-build-team-size), and staffing continuity is part of why. Nobody can be switched out of a team structure that was never there.

If you are comparing both shapes, run the staffing question inside your [vendor selection process](/en/blog/ai-build-vendor-selection-process) rather than at signature, and treat it the way you treat the [handover clause](/en/blog/ai-build-handover-clause-sow): a term that costs nothing to negotiate in week zero and becomes unrecoverable afterwards. The same logic applies to a **staff aug AI feature build**, where the individual is nominally the whole product you are buying and the SOW still somehow describes a resource category.

## Three questions before you sign

Ask these on a call, not by email, and listen to the shape of the answer more than its content.

**"Who writes the first commit, and what is their name?"** A dodge sounds like a role title or a team description. There is no good reason to withhold a name in week zero of a build starting in two weeks.

**"What else is that person assigned to during our build?"** The useful answer is a number. If you get an adjective instead, ask again.

**"If they leave in week four, what happens, contractually?"** Listen for whether a process already exists. A vendor who has been held to **substitution clause SOW** language before will describe notice periods and qualification bars without being prompted. A vendor improvising the answer has never been held to anything.

No lawyer required for any of it. One paragraph in the SOW, and a willingness to sound slightly difficult for ten minutes before you commit three months of budget.

A Full Build with me runs six to twelve weeks with one senior engineer owning the whole scope end to end, which removes this failure mode by construction: the person who scopes it is the person who ships it. The [services page](/en/services) has the shape of the engagement, and if you are sitting on someone else's SOW and want a second read on the staffing language, [get in touch](/en/contact).
