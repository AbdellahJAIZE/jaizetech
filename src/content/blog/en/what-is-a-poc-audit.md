---
title: "What Is a POC Audit? A One-Week Technical Reality Check"
description: "What is a POC audit? A paid one-week engagement that stress-tests your AI prototype and delivers a ranked report plus a 90-day fix plan."
published: "2026-12-08"
tags: ["POC audit", "AI prototype", "AI readiness", "technical due diligence", "production AI"]
ogImage: "/images/blog/what-is-a-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
A POC audit is a one-week paid engagement in which a senior engineer runs your working AI prototype under conditions it has never seen, measures what happens, and hands back a ranked written list of what will break in production plus a 90-day plan to fix it. That is the whole definition. If you are searching for what is a POC audit because a vendor said the phrase at you or a colleague suggested booking one, you now have the answer.

The term is not standardised, which is why the search exists at all. Some agencies use "POC audit" to mean a sales call with a slide deck at the end. Some use it to mean a code review. Some use it as a label for an AI readiness audit, which in most marketing copy means a strategy workshop about use cases rather than anything technical. So the useful version of this question is not "what does the phrase mean" but "what will the person actually do for a week, and what will I hold in my hand at the end". Below is what I do, stated plainly enough that you can use it as a checklist against anyone else's proposal.

## What is a POC audit looking at, and what does it refuse to touch

The subject of the audit is a prototype that already works. Someone on your team built a RAG assistant, a document extraction pipeline, an agent that calls three internal APIs, or a vision model on a test rig, and it demos well. The question on the table is not "is this a good idea" but "what happens to this when real users, real data volumes and real money arrive".

So the audit starts from the behaviour, not the repository. I read code, but reading code is maybe a fifth of the week. The rest is running the thing on inputs it was never shown: the 400-page scanned PDF, the customer record with two tenants' data adjacent in the index, the same request fired twenty times concurrently, the question whose answer is not in the corpus at all. Prototypes are built against a happy path that the builder also chose. That is not a criticism of the builder. It is just what a prototype is.

## POC audit vs pen test, code review, and the free vendor assessment

These four get confused constantly, and the distinction matters because you can buy the wrong one and think you are covered.

![What Is a POC Audit? A One-Week Technical Reality Check](/images/blog/what-is-a-poc-audit/1.jpg)

A penetration test asks whether an attacker can get in or get data out. It is adversarial, scoped to security, and usually run by specialists with a very different toolkit. A POC audit will catch prompt injection paths and tenant isolation bugs because those show up as behaviour, but it is not a pen test and should never be sold as one. If you have a regulatory requirement for a pen test, a POC audit does not satisfy it.

A code review asks whether the code is well written. Useful, and a thing I do as part of the week, but a clean codebase and a production-ready AI feature are not the same object. I have seen tidy, well-tested prototypes that would have fallen over in week one because nobody had looked at retrieval quality on the real corpus. I have also seen ugly code that was two weeks from shippable.

A free vendor assessment is a sales mechanism. That is not a slur, it is the honest description: the output is scoped to whatever the vendor sells. I wrote about [why free and paid reviews produce different findings](/en/blog/poc-audit-vs-free-vendor-review) because the gap is structural rather than a question of anyone's integrity. A paid audit can conclude "do nothing yet" or "your current stack is fine, the problem is your data". A free one rarely does.

## What gets measured during the week

The measurements vary with the stack, but the categories repeat. Retrieval quality against real queries, not curated ones. Latency at the percentile that matters, which is p95 and p99, not the average your demo showed. Cost per request traced to a real unit of business value, because [average cost per request hides the customers who are expensive](/en/blog/llm-cost-attribution-per-customer). Failure behaviour: what the feature does when the provider 429s you, when the model returns malformed JSON, when the context window overflows silently. Data isolation in multi-tenant setups. Non-determinism, and whether your team has any way to detect a regression after a prompt change.

The pattern is that most of these are measurable in a day or two each, and almost none of them are measurable by reading code. That is the argument for doing this as a measured week rather than an opinion. I have written up [the day-by-day shape of the week](/en/blog/poc-audit-week-day-by-day) separately if you want the schedule.

## The POC audit deliverable

Three things, and you should expect all three from anyone selling this.

- **A written report.** Findings, each with how it was reproduced, what it costs you if unfixed, and what fixing it involves. Ranked, because an unranked list of thirty issues is not a plan. [What a real report contains](/en/blog/ai-poc-audit-report-checklist) goes into the structure in detail.
- **A 90-day plan.** Sequenced work with the dependencies named, so your engineering lead can slot it into sprints or hand it to a vendor for quoting.
- **A readout call.** An hour with whoever has to make the decision, where they can push back on the rankings. The pushback usually improves them.

If the proposal in front of you does not name a written artefact you keep, it is a consultation, not an audit.

## Cost is mostly your team's time, not the invoice

The POC audit cost question has two halves, and people only ask about one. The invoice is a fixed one-week engagement, and I quote it per project rather than publishing a rate, because access complexity varies more than the work does.

The half nobody budgets for is your side: a few hours from whoever built the prototype, read access to the repo and the data, credentials for a non-production environment, and someone available to answer "why is it built this way" without a three-day delay. Call it five to eight hours of your engineer's week. If you cannot free that up, the audit will be weaker and you should wait until you can.

## Where it stops

A POC audit will not tell you whether your AI feature is a good business idea. It takes the use case as given. It will not produce working code, it will not fix anything, and it will not give you a fixed-price quote for the full build, because the whole point is that the scope is unknown until the measurements come back. I have written out [the boundaries of the scope](/en/blog/poc-audit-scope-limits) because misaligned expectations here are the main source of disappointment.

It also will not help you if there is nothing running yet. No prototype, no audit.

## You might need something smaller first

Two cases where I would tell you not to book this. First, if you have not yet tried the obvious things yourself. Fifteen checks you can run in an afternoon are listed in [the self-audit checklist](/en/blog/ai-poc-self-audit-checklist), and if three of them blow up, you know enough to act without paying anyone. Second, if the decision the audit would inform is more than a quarter away. Findings go stale as the prototype changes, so [the week before you commit budget](/en/blog/poc-audit-timing-before-you-commit) is the right slot.

The good moment is narrow: something works, someone is about to commit real money or a launch date to it, and nobody can say with evidence what happens at scale.

## Common questions

**Is "AI readiness audit" another name for this?**
Usually not. That phrase most often means an organisational assessment: data maturity, governance, use case selection, sometimes an EU AI Act gap analysis. A POC audit is narrower and technical, aimed at one artefact that already runs.

**How long does it take, start to finish?**
One week of work, plus a few days of access setup before and the readout call after. From signature to report in hand, plan on two weeks.

**Do you need production data?**
Production-representative data, yes. Actual production credentials, no. A snapshot or a pseudonymised extract in a non-production environment is enough, and it is what I ask for by default.

**What if the finding is that we should rebuild?**
Then that is the finding, and it is cheaper to hear in week one than in month five. [Audit, harden, or rebuild](/en/blog/ai-demo-diagnostic-audit-harden-rebuild) covers how that call gets made.

**Can our own senior engineer do this instead?**
Often, if they have shipped AI to production before and you can give them a clear week away from feature work. Both conditions tend to fail at once, which is most of why this engagement exists.

If that description matches where you are standing, the POC Audit is the one-week sprint built for it: measurement, a ranked findings report, and a 90-day plan to ship. The scope of all three engagements is on the [services page](/en/services), and if you want to check whether your prototype is at the right stage for it, tell me what you have built on the [contact page](/en/contact) and I will say so honestly.
