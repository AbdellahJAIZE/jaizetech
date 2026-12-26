---
title: "WBSO AI Feature Build: What Actually Qualifies as R&D"
description: "Most WBSO AI feature build claims fail on two wrong assumptions. Here's what RVO really tests, whose hours count, and when to apply."
published: "2026-12-26"
tags: ["WBSO", "AI feature build", "RVO", "R&D subsidie", "startup financiering"]
ogImage: "/images/blog/wbso-ai-feature-build-subsidy/cover.jpg"
primaryService: "ai-features"
---
Two assumptions sit behind most **WBSO AI feature build** budgets, and both of them are usually wrong. The first is that AI work is R&D by definition. The second, which costs more, is that WBSO can be pointed at the invoice from the engineer or agency doing the build.

Neither holds. RVO does not assess whether your project is innovative in the marketing sense, and it does not fund work you outsource. I have sat in enough scoping calls where a founder had already penciled the credit into the business case to know how late that discovery usually lands: after the SOW is signed, sometimes after the first milestone is delivered, at which point the window for a valid application has closed for those weeks permanently.

Here are the questions that actually determine what you can claim, in the order a Dutch founder tends to hit them.

## Does "it's AI" automatically make it R&D?

No. The test RVO applies is technical newness for your organisation combined with technical uncertainty you have to resolve yourself. Difficulty is not the same thing. A build can be hard, long, expensive and commercially transformative while being, in RVO's reading, the competent application of techniques that are already documented and available.

Wiring a well-documented LLM API into your product with a retrieval layer built on an off-the-shelf vector store is the clearest example. It takes real skill, it can take two months, and it is routine engineering. The method is published, the SDK is public, and the outcome is not in doubt. Nobody at RVO is impressed by token counts.

What can qualify is the part where you genuinely do not know whether your approach will work, and the uncertainty is technical rather than commercial. A retrieval architecture you have to invent because your document structure defeats standard chunking. An evaluation method for outputs that have no ground truth label. A latency budget you cannot meet with any known configuration, so you have to develop a new one. In each of those, you can write down the technical bottleneck before you start and you cannot predict the result.

## What the WBSO AI feature build test really checks: uncertainty, not difficulty

The practical way to apply this is to write the bottleneck as a sentence and see whether it survives. "We need to build a chatbot over our product documentation" is not a technical bottleneck. "Our documentation is 60% tables and diagrams whose meaning depends on neighbouring rows, and we do not know whether any chunking and retrieval scheme can preserve that relationship well enough to answer comparison questions" is one.

![WBSO AI Feature Build: What Actually Qualifies as R&D](/images/blog/wbso-ai-feature-build-subsidy/1.jpg)

Then ask what happens if the answer turns out to be no. If the honest answer is "we would pick a different library", it was not uncertainty. If it is "we would have to redesign the retrieval layer around a representation we have not built before, and we are not sure that works either", you are in the right territory. This also maps cleanly onto how a build actually gets scoped. In [the seven layers a full AI feature build contains](/en/blog/full-ai-feature-build-scope-cost), the layers that carry real uncertainty are rarely the ones that carry the most hours.

A compact version of the filter I use when a founder asks me to mark up a plan:
For each work package:
  Can you name a technical bottleneck in one sentence?      no  -> not S&O
  Is the solution already documented and publicly available? yes -> not S&O
  Could the chosen approach plausibly fail on technical
    grounds, not just take longer?                           no  -> not S&O
  Will your own employees resolve it?                        no  -> not claimable
  -> candidate S&O hours, document the bottleneck now

## Whose hours can you even claim?

This is where the budget assumption breaks. WBSO reduces your own payroll tax and national insurance contributions for S&O hours worked by your own employees. Work you outsource to a third party is not eligible, whether that third party is an agency, a freelancer or a nearshore team. My invoice is not claimable. Neither is any other vendor's.

If you are a zzp'er or a director-major shareholder doing the technical work yourself, the picture differs: self-employed people who spend at least 500 hours a year on qualifying S&O work can claim a fixed deduction instead. But for a funded startup buying a build, the relevant question is narrower: how many hours will your own engineers spend resolving technical uncertainty, as opposed to reviewing deliverables someone else produced?

That is not zero in a well-run build. On the projects where the client's team works alongside me rather than waiting for handover, their engineers are the ones doing integration experiments against the legacy system, running the eval harness against their own data, and testing the retrieval approach on corpora only they can access. Those hours can be S&O hours if the content test holds. Attendance in a sprint review is not.

## The deadline mistake that kills more claims than the content test

WBSO is granted in advance, for a period that starts in the future. You apply to RVO, you receive an S&O-verklaring for a named project and a number of hours in a defined period, and only hours worked inside that approved period count. There is a lead time before a period can start, and the application for a period beginning in January falls in December, so check RVO's current deadline the week you start budgeting rather than the week you start building.

What you cannot do, at all, is apply retroactively. If your build starts on 12 January and you submit in February, the January and early February work is gone. Not reduced, gone. I have watched teams try to repackage already-completed work as a "continuation" project, which is both transparent to RVO and a bad look if they come to check.

The practical consequence for anyone finalizing a SOW this month: the application has to be drafted from the plan, before signature, using the proposed start date. That is annoying, because the plan is exactly what you have the least confidence in before kickoff. It also means your project description has to describe uncertainty you have not yet resolved, which is the right way round but demands that someone technical writes it rather than a subsidy intermediary filling in a template.

## Which weeks of a build plausibly carry S&O hours

Take a hypothetical ten-week build of a customer-facing retrieval assistant over a mixed document estate, with two of the client's own engineers participating. This is illustrative, not a case study, and RVO decides per project.

Weeks one and two usually go to data readiness, access, and architecture decisions. Mostly not S&O. Mapping where the data lives and getting credentials is organisational work, however much of the budget it eats.

Weeks three to five, if the project has a real bottleneck, is where it sits. Building and discarding retrieval approaches, designing an evaluation method where no labelled set exists, measuring whether a representation survives the awkward 15% of documents. Client engineer hours spent here on their own experiments are the strongest candidates.

Weeks six to eight tend to be production hardening and integration: auth, rate limits, logging, deployment, the UI. Competent, necessary, and in RVO's eyes routine. Weeks nine and ten, rollout and handover, almost never qualify.

So on a ten-week build, you might be looking at a window of roughly three weeks in which qualifying hours occur at all, and only your own staff's hours inside that window. If you are modelling this against a [return calculation for the feature](/en/blog/ai-feature-roi-business-case), treat WBSO as a modest reduction in internal cost, not as a discount on the build. Anyone selling it to you as a way to fund the project is overselling it.

## What RVO wants in the hour log

An S&O-verklaring is permission to claim, not proof that you did the work. The obligation that follows is an administration: hours per person per approved project, recorded promptly rather than reconstructed at year end, with enough project records to show what the technical bottleneck was and how you attacked it. RVO's guidance expects hours registered within ten working days of the work. You also file a mededeling of realised hours after the calendar year, by 31 March.

The part teams underestimate is the project side rather than the timesheet. A control visit asks what you were uncertain about, what you tried, what failed, and why you changed approach. Architecture decision records, eval design documents and written rationale for rejected approaches answer that question directly. If your build already produces those as [milestone deliverables](/en/blog/ai-feature-build-milestones-payment), you are most of the way there. If the only artefact is working code, you will be explaining two-year-old choices from memory.

## What never qualifies, even when it felt like research

Prompt engineering against a commercial API, however many iterations it took. Benchmarking vendors and models to choose one. Market and user research. Training staff. Writing documentation. Building dashboards. Migrating from one framework to another because the first one disappointed you. Fine-tuning by following a provider's published recipe on your own data. All of it can be genuinely demanding, and none of it involves technical uncertainty you resolved by developing something new.

The cleanest way to find out where you stand is to write down the bottlenecks and show them to someone who has built the thing you are proposing, before you show them to an advisor paid on a percentage of the grant. Half the time the exercise sharpens the technical plan even when the answer on WBSO is no, because naming your uncertainty is also how you decide [how long the build actually takes](/en/blog/how-long-to-build-an-ai-feature).

A Full Build runs six to twelve weeks end to end, and during scoping I will mark which parts of the plan involve real technical uncertainty and which are routine integration, so your application describes work that will stand up and your hour log has something behind it. The scope and what you get is on the [services page](/en/services), and if you are pricing a build this quarter, the [contact page](/en/contact) is the faster route than guessing at the split yourself.
