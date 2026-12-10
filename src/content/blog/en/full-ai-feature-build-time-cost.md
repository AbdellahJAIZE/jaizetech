---
title: "A Full AI Feature Build Prices My Hours, Not Yours"
description: "A full AI feature build quote covers the vendor's hours. Here's what internal hours it still demands from your team, week by week."
published: "2026-12-10"
tags: ["AI feature build", "project scoping", "AI implementatie", "stakeholder management", "software development"]
ogImage: "/images/blog/full-ai-feature-build-time-cost/cover.jpg"
primaryService: "ai-features"
---
The first thing a full AI feature build needs from you is not a kickoff meeting. It is a service account on the CRM, a read-only replica of the production database, a sandbox tenant from the payments provider, SSO access to the ticketing system, and forty minutes with whoever knows why the status field has seven allowed values when only four are ever used. On day one, almost none of that work sits in my queue.

Every quote you compare prices the engineer's hours. The three proposals on your desk probably differ by a few thousand euros and a couple of weeks. None of them states the second number you are about to spend: the hours your own team puts in over six to twelve weeks on access, context, review, eval and sign-off. That number is smaller than people fear and far less flexible than they hope. It is also why builds slip for calendar reasons more often than engineering ones.

So here is the build, phase by phase, from the client side of the table.

## A full AI feature build quote prices my hours, not yours

A fixed-scope build transfers execution risk to the vendor. It does not transfer your organisation's response time. If I need a decision on whether the assistant may write to the CRM or only propose a draft, and that decision needs your head of sales plus someone from legal, the build does not pause politely in the background. It either waits, or I build both paths and you pay for the one you throw away.

This is why I raise client time during scoping, before the statement of work is signed, in the same conversation as the [seven layers a full build actually contains](/en/blog/full-ai-feature-build-scope-cost). Not as a disclaimer. As a planning input, the same way I would ask about peak traffic. If your team cannot free up two to three hours a week in weeks two through four, the twelve-week timeline is the honest one and the eight-week version is a fiction you are both agreeing to.

The mental model I use: I own the work, you own the unblocking.

## Week one: access, and the decisions nobody delegated

Week one is the heaviest week for your team and the lightest for mine, and that asymmetry catches buyers off guard. I am reading code, mapping data, writing throwaway probes. You are filing tickets with your own IT department.

![A Full AI Feature Build Prices My Hours, Not Yours](/images/blog/full-ai-feature-build-time-cost/1.jpg)

Concretely, in week one someone on your side usually has to create accounts and API credentials across three to six systems, produce a non-production data set that resembles production closely enough to be meaningful, pull one or two people out of delivery work for a context session each, and answer the questions that turn out not to be delegable. Access provisioning looks trivial and routinely takes five working days, because the person who can approve a database replica is on holiday and the backup approver wants a change request first.

The decisions are the other half. Every build surfaces four or five of them in the first week, and they are rarely technical: which data sources the feature may touch, whether a human approves outputs before they take effect, what happens when the model has no good answer, who the feature is actually for in version one. I can recommend. I cannot decide. A build where a founder sits in the room closes these in two hours. A build where the answer needs a steering committee adds a week, and no engineering decision of mine will claw it back.

My rough estimate for week one, spread across two to four people: eight to fourteen hours in total. If you want to compress it, do the access work the week before the build starts. It is the highest-leverage move available to a buyer and it costs nothing. The [data readiness checks](/en/blog/ai-feature-data-readiness-checklist) apply the same logic to the data side.

## Weeks two to four: a review cadence, not full-time attention

This is where buyers over-budget. They picture daily standups, a Slack channel that needs watching, and a project manager assigned for the duration. In practice the middle weeks need an AI feature build review cadence and very little else.

What works: one scheduled 45-minute session a week where I show working software rather than slides, and you tell me where it is wrong. Plus asynchronous answers to questions inside a working day. Call it two to three hours a week from one named person, and that person has to be someone who can say "no, that is not how our renewals work" with authority behind it.

What does not work is a weekly meeting with six attendees where four are being informed. Those meetings cost your organisation more than they cost the build, and they tend to replace sharp feedback with polite agreement. One reviewer with real domain authority beats a committee, for roughly the same reason [one senior engineer beats four juniors](/en/blog/ai-feature-build-team-size) on the delivery side.

A note on what to review. In the middle weeks you are not reviewing architecture, you are reviewing behaviour: does the extraction catch the clause your contracts actually contain, does the assistant refuse what it should refuse, does the output land in a format your team can use without re-typing it. If the weekly session turns into a status update, something has already gone wrong, and there is a separate set of signals for [telling whether a build is on track](/en/blog/ai-feature-build-progress-check).

## Eval and UAT weeks need your domain experts, not your project manager

Somewhere around week four or five, depending on scope, the build reaches the part that cannot be done without your people. Not your managers. The person who has reviewed eight hundred of those invoices, or handled the escalations, or knows that the Belgian entity files differently.

Building an eval set means sitting with that person and labelling real examples. Thirty to a hundred cases, depending on the feature, including the ugly ones they still remember from last year. I can draft the harness, write the graders and run the pipeline. I cannot decide that output B is acceptable while output C is a compliance problem. That judgement lives in their head, and extracting it is slow, interactive work that does not compress well.

Budget four to six hours per week for two weeks from one or two domain experts, plus a block of their time for user acceptance testing near the end. The failure mode here is predictable: the expert is your best person, they are fully booked, and their manager offers you someone junior instead. Accept that substitution and you get an eval suite that passes while the feature quietly fails on the cases that matter. [Evals that survive production](/en/blog/llm-evaluation-production-continuous-eval) are built on someone's hard-won judgement, and there is no route around booking their calendar.

## Handover week: the walkthrough someone has to actually attend

The final week of a full build is documentation, runbooks, deployment and a handover session. The AI feature build handover only works if the people who will own the thing are in the room, awake, with their laptops open.

That means two to four hours from whoever will be on call, whoever owns the deploy pipeline, and whoever will field the first user complaint. They should run the deploy themselves while I watch rather than the reverse. They should trigger a failure and follow the runbook. They should know where prompt versions live and how to roll one back.

Skipping this is the most expensive hour your team can save. A handover that happens by email turns the first incident into my phone call three months later, at a day rate, for a system you were supposed to own. What "owned" means in practice deserves agreeing up front, which is what a real [definition of done](/en/blog/ai-feature-definition-of-done) covers.

## What shrinks the internal hours, and what never does

Some of this load is genuinely reducible. Pre-provisioning access before day one takes the week-one spike out entirely. Naming a single decision owner with real authority, instead of routing through a committee, turns week-long waits into afternoon answers. And if an earlier pilot left you with labelled data or an existing eval set, the eval weeks can roughly halve.

Other parts do not move, regardless of how senior the vendor is. Someone has to make the product decisions. Someone with domain knowledge has to define what correct output looks like. Someone has to accept operational ownership at the end. A vendor who tells you those can be handled without your people is quoting a demo, not a production feature.

## A rough internal-hours budget across a six to twelve week build

Numbers to sanity-check a full build timeline against internal resources and your own calendar. These are my estimates from builds of this shape, not an industry benchmark, and they scale with integration count more than with feature complexity.

- **Access and setup (week one):** 8 to 14 hours, spread across IT, data and one product owner
- **Decisions in the first two weeks:** 3 to 6 hours of real decision-making time from someone with authority
- **Weekly review (weeks two through five):** 2 to 3 hours per week from one named reviewer
- **Eval set and labelling:** 8 to 12 hours total from one or two domain experts
- **UAT:** 6 to 10 hours across two or three end users
- **Handover:** 2 to 4 hours from the people who will own it, plus a few hours reading the documentation

That lands somewhere between 45 and 75 hours of internal time for an eight-week build, concentrated at the start and the end, spread across four to six people. For a twelve-week build with more integrations, assume the top of each range and a slightly longer middle. It is not a second full-time hire. It is also not zero, and a quote that implies zero is either omitting work or planning to make assumptions on your behalf. The [four realistic timelines I keep seeing](/en/blog/how-long-to-build-an-ai-feature) all assume this participation; the ones that slip are usually the ones where it never got scheduled.

A Full Build with me runs six to twelve weeks end to end, one senior engineer owning the feature and the product around it through to a clean handover. If you want to put the internal-hours side next to your team's actual availability before signing anything, that is part of [how I scope the work](/en/services), and you can start it from the [contact page](/en/contact).
