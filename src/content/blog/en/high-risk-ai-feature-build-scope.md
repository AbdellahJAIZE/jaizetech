---
title: "Why a High-Risk AI Feature Build Costs More Than Your Vendor Quoted"
description: "A high-risk AI feature build under the AI Act isn't a normal build plus review—see why logging, oversight UI and docs must be scoped from day one."
published: "2026-12-26"
tags: ["AI Act", "high-risk AI", "compliance", "software engineering", "AI governance"]
ogImage: "/images/blog/high-risk-ai-feature-build-scope/cover.jpg"
primaryService: "ai-features"
---
The August 2026 deadline for Annex III high-risk systems has come and gone, and most of the build quotes I see for hiring screeners, credit scoring features and biometric checks are still priced like they were written in 2024. Same seven layers, same six-to-twelve weeks, same architecture diagram. The obligations get treated as a workstream running alongside the build, usually owned by someone in legal who will "review before launch".

That sequencing is the mistake. A **high-risk AI feature build** under the AI Act is not a normal build plus a compliance review. The logging architecture, the human oversight interface and the technical documentation are load-bearing parts of the system, and none of them can be retrofitted without rewriting the data model and the UI. If they are not in the scope on day one, they arrive as a rebuild in month four.

What follows is the delta: what the obligations force into the engineering, how it maps onto a normal six-week build, and how to read a vendor quote to see whether they priced it or quietly assumed someone else would.

## The deadline passed in August. The build scope didn't catch up

Two things happened at once. The 2 August 2026 date brought the Annex III high-risk obligations into application, and the market for AI feature builds kept running on scope templates written for the pre-Act world. So you now get quotes where "EU AI Act compliance" appears as a single line item, sometimes with a week attached to it, sometimes bundled into "documentation and handover".

A week of documentation is not what Article 11 asks for. Neither is a policy PDF what Article 14 asks for. The obligations that bite hardest on an engineering team:

- **Record-keeping (Article 12):** the system must automatically log events over its lifetime, at a granularity that allows traceability of how a given output came about.
- **Human oversight (Article 14):** the system must be designed so a human can understand its output, interpret it correctly, decide not to use it, and intervene or stop it.
- **Technical documentation (Article 11, Annex IV):** a defined set of documentation about the system's design, data, performance and risk controls, which must exist before the system goes on the market.
- **Accuracy, robustness and cybersecurity (Article 15):** stated performance levels, declared and measured, not "it seemed fine in UAT".

Read those as requirements on the running software rather than deliverables for a binder, and the build changes shape. My [EU AI Act checklist for Dutch software teams](/en/blog/eu-ai-act-checklist-dutch-software-teams) covers whether you are in scope at all. This piece assumes you already know you are, and that the kickoff call is next week.

## What a high-risk AI feature build changes in the architecture, not the paperwork

Here is the concrete shift. In a normal AI feature, the output of the model is the product. In a high-risk feature, the output plus the reconstructable story of how it was produced is the product. That second half is an architectural commitment, and it touches storage, schema design, retention, access control and the interface.

![Why a High-Risk AI Feature Build Costs More Than Your Vendor Quoted](/images/blog/high-risk-ai-feature-build-scope/1.jpg)

Take a CV screening feature that scores candidates against a role. The normal build stores the score, maybe the model response, and a timestamp. The Annex III version has to be able to answer, eighteen months later, for one named candidate: which model version produced this, which prompt version, which retrieved documents or features fed it, what the scoring thresholds were that day, who saw the output, what the human decided, and whether they followed or overrode it. If any of those is not a column somewhere, you cannot produce it afterwards. Logs that were never written do not become available because a regulator asked.

The same applies to a credit decisioning feature where the scoring policy changes monthly, or to a biometric verification step where the match threshold is tuned over time. What a regulator or a complainant asks about is always the state of the system at the moment of the decision. Almost no default architecture captures that state. It captures the current state.

This is why I treat it as an [architecture decision](/en/blog/ai-feature-architecture-decisions) rather than a compliance task. Versioned configuration, immutable decision records, and a clear boundary between "the model's output" and "the organisation's decision" are design choices made in week one or paid for in week twenty.

## Logging and traceability have to be designed, not bolted on after launch

Most teams already have application logs. Those are not a record-keeping layer. Application logs are optimised for debugging: high volume, short retention, free text, rotated, and usually sitting in a system where nobody can prove they have not been edited. A record-keeping layer under Article 12 has roughly the opposite properties.

What I build for this, in practice:

- **A decision record table, append-only.** One row per inference that feeds a decision about a person. Immutable, with its own retention policy, separate from the operational database so a product migration cannot silently reshape it.
- **Version pointers, not copies.** Each row references a model version, prompt version, feature-set or retrieval-index version, policy and threshold version. The versions live in their own tables, so you can reconstruct the exact configuration without storing a megabyte per decision.
- **Input fingerprints.** Hashes of the inputs plus a reference to where the source documents lived, rather than wholesale duplication of personal data into a second store. This is where Article 12 and the AVG pull in opposite directions, and getting it wrong in either direction is expensive. I wrote about the general shape of this in [why AI audit trails fail security reviews](/en/blog/ai-audit-trail-production-logging).
- **Human action events.** Viewed, overridden, escalated, confirmed, by whom, when. Without these the oversight obligation is unevidenced even if a human really did look.

Budget for this honestly. For a system of any real complexity it is one to two weeks of engineering, plus a rewrite of every write path that touches a decision. That rewrite is the part that cannot be deferred. Adding immutable decision records to a live system after six months means backfilling data you never captured, which you cannot do, so you end up with a traceability gap that starts at launch and ends whenever someone noticed.

## Human oversight is a UI decision, not a policy footnote

The most common failure I see is a build that satisfies oversight on paper and defeats it in the interface. A recruiter sees a ranked list with a score of 82 and a green badge. There is a policy document saying a human makes the final call. Nobody overrides an 82, because the interface gives them nothing to disagree with.

A **human oversight AI feature** has to make disagreement possible and cheap. That means specific screens a normal build does not have:

- The output next to the evidence it was derived from, at field level, not as a summary paragraph. If the model says the candidate lacks the required certification, the reviewer needs to see the part of the CV it read.
- An explicit decision step, separate from the model output, where the human records their own conclusion. If the only artefact is the model's score, the human is rubber-stamping and the log will show exactly that.
- A visible confidence or abstention state, with a path that routes low-confidence cases to a different reviewer rather than to the same person processing 200 a day.
- An override that takes one click and asks for a reason, with the reason stored as structured data. Override rates per reviewer are the single most useful signal for whether oversight is real.
- A stop control. Someone, named, must be able to disable the feature for a segment or entirely, without a deploy.

That is four to six screens with their own states, validation and permissions. In quote terms it sits on top of whatever [UI scope](/en/blog/ai-feature-build-ui-scope) the vendor already priced for the happy path. It is also the part buyers most often strike out to get the number down, because it does not look like AI work. Of everything in this list it carries the most legal exposure and the least visible cost.

## The technical documentation that has to exist before you write code

Annex IV documentation is usually treated as a write-up task for the final week. Try writing it then and you discover it asks questions whose answers had to be settled in week one: the intended purpose and known limitations, the data sources and their provenance, the design choices and the reasoning behind them, the performance metrics and the declared thresholds, the risk controls and how they are tested, the human oversight measures as actually implemented.

Writing **AI Act technical documentation** at the end means either inventing a rationale for decisions that were made casually, or discovering that a decision made in week two is indefensible and has to be undone. The workable approach is to produce it incrementally, as a design document that becomes the technical file, updated at each milestone, with the performance claims generated from the eval harness rather than typed in by hand.

Which implies there is an eval harness, with declared metrics, measured on a dataset whose composition you can describe, re-run on every model and prompt change. For high-risk systems that harness is not optional tooling. It is the evidence base for your Article 15 accuracy claims, and it has to run continuously rather than once. The [continuous eval loop](/en/blog/llm-evaluation-production-continuous-eval) is where those numbers come from.

## A worked scope: what a normal six-week build becomes under Annex III

Take a hypothetical build I will keep deliberately small: a document-based eligibility screener for an insurer, one model call per application, one reviewer role, one integration. As a normal feature build, six weeks is reasonable. Data plumbing, retrieval, prompt and eval work, one reviewer screen, deploy, handover.

Under Annex III, the same feature picks up:

- Decision-record layer and version registries, including reworking the write paths: **1 to 2 weeks**
- Oversight screens beyond the happy path, covering the evidence view, the explicit decision step, override with reasons, routing of low-confidence cases and the kill switch: **2 to 3 weeks**
- Eval harness built to produce declared accuracy and robustness figures, plus adversarial and subgroup testing: **1 to 2 weeks**
- Technical file maintained alongside the build, with risk-management records and a logging and retention design agreed with legal: spread across the build, roughly **1 week** of concentrated effort
- Post-market monitoring hooks, meaning drift and override-rate dashboards and a defined incident pathway: **half a week to 1 week**

Six weeks becomes eleven to fifteen. That is not a surcharge on the original system, it is a larger system with more surface. A vendor quoting your Annex III feature at the same duration as a normal one has either not read the obligations or is planning to hand you the gap. Compare it against the [seven layers a full build actually has](/en/blog/full-ai-feature-build-scope-cost) and you can usually see which layers got quietly dropped.

## Three questions to put to your own team before the kickoff call

Before you ask a vendor anything, get answers internally. These expose whether an **Annex III compliance build** has been thought about at all.

1. **For a decision taken today, what exactly can we reconstruct in eighteen months, field by field?** If the answer involves "we would have to check the logs", there is no record-keeping layer.
2. **What does the reviewer see, and what can they do about it?** Sketch the screen. If it is a score and an accept button, the oversight obligation fails regardless of what the policy document says.
3. **Who owns the technical file, and does it exist as a living document?** If it is scheduled for the final sprint, move it to week one or accept that late findings will force rework.

A fourth question, this one for the vendor: ask which parts of Annex IV they will produce and which they expect you to write. The answer tells you more about whether they have shipped one of these than any case study will.

A Full Build is where this gets priced correctly, because compliance-by-design goes into the architecture in week one instead of getting retrofitted after an audit flags it. Six to twelve weeks for a normal feature, longer when Annex III applies, and I will say so in the scope rather than after the kickoff. If you want that scoped properly before you greenlight it, see [services](/en/services) or [get in touch](/en/contact).
