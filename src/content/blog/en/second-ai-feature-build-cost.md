---
title: "Your Second AI Feature Build Isn't Half the Price"
description: "A second AI feature build rarely costs half the first. See what infrastructure actually saves and which weeks reset to zero."
published: "2026-12-26"
tags: ["AI feature build", "full build", "scoping", "eval sets", "AI infrastructure"]
ogImage: "/images/blog/second-ai-feature-build-cost/cover.jpg"
primaryService: "ai-features"
---
---
title: "Your Second AI Feature Build Isn't Half the Price"
description: "A second AI feature build rarely costs half the first. Here is what the infrastructure actually saves, and which weeks reset to zero."
published: 2026-12-26
tags:
  - "AI feature build"
  - "full build"
  - "scoping"
  - "eval sets"
ogImage: /images/blog/second-ai-feature-build-cost/cover.jpg
primaryService: ai-features
slug: second-ai-feature-build-cost
---

Infrastructure reuse is real. It is just almost never where the weeks went.

The claim arrives in nearly identical wording every time a company comes back for round two: we already have the eval harness, the monitoring, the deploy pipeline, so this one should land at roughly half. Sometimes it comes from the vendor who built the first feature and wants the follow-on work. Sometimes it comes from the CTO, reading their own repo and counting what is already there. Either way, the **second AI feature build** gets a number attached to it before anyone has looked at what the first build actually spent its time on, and the statement of work goes out priced against that number.

I have scoped enough follow-on builds to say the halving almost never holds. Not because vendors pad, and not because the second feature is secretly harder. It is because the reusable parts and the expensive parts are two different sets with very little overlap. What follows is a worked comparison for one hypothetical company, the kind I see often enough that the shape is familiar: a Dutch logistics SaaS with around 200 business customers, who shipped an AI support assistant nine months ago and now wants automatic extraction of inbound transport orders from email and PDF.

## Where the "half the price" number comes from

Nobody invents the halving out of thin air. They derive it from a genuine inventory. Feature one left behind an eval runner wired into CI, a prompt store with versioning, token cost dashboards split by endpoint, structured request logging with trace IDs, a staging environment that mirrors production, an auth layer that already knows which customer a request belongs to, and a provider client with retries and timeouts tuned over a few months of real traffic.

That is a serious list. Building all of it from nothing is maybe three weeks of senior engineering time, and three weeks is not nothing. The error is treating those three weeks as if they were half of the ten the first build took. They were not. They were the part of the first build that went fastest, because that work is well understood, has good libraries behind it, and has no unknowns in it. The weeks that hurt were spent somewhere else entirely, and the follow-on quote usually says nothing about them.

## What a second AI feature build actually inherits

Start with the honest side of the ledger, because AI infrastructure reuse does pay. For the extraction feature, our hypothetical team can genuinely skip: the provider client and its retry and timeout behaviour, request and response logging with correlation IDs, per-customer cost attribution, the secrets and environment setup, the CI job that runs evals on every prompt change, the alerting channel and on-call rota, and most of the deploy path. They also inherit something less tangible but real, which is a team that has already argued about streaming, caching and rate limits once and knows where it landed.

![Your Second AI Feature Build Isn't Half the Price](/images/blog/second-ai-feature-build-cost/1.jpg)

There is a second category that half-transfers and gets over-counted. The eval *harness* carries over; the eval *set* does not. The prompt *versioning* carries over; the prompt does not. The monitoring *stack* carries over; the thing you monitor for does not, because "assistant gave a wrong policy answer" and "extraction put the wrong pickup date in a shipment record" are not detectable by the same checks. When someone shows you a reuse list, make them split every line into infrastructure and content. The infrastructure line is usually days. The content line is usually weeks. It is the same accounting problem as [moving a POC into a full build](/en/blog/poc-to-full-build-code-reuse), where the file count that survives looks reassuring and the hours it saves do not.

One caveat on the inherited plumbing: it was tuned for feature one's traffic shape. A support assistant is bursty, low-volume, latency-sensitive and conversational. Batch extraction over a morning's inbound mail is high-volume, latency-tolerant and spiky in a completely different way. The retry policy that protects a chat widget will happily hammer a rate limit when 400 documents arrive at 07:30. I have written about [rate limits and capacity planning before launch week](/en/blog/llm-api-rate-limits-production), and the follow-on build is exactly where that bites, because everyone assumes the capacity question was settled.

## The parts that reset to zero

Here is where the first build's ten weeks actually went, and why none of it transfers.

**The eval set.** The assistant's eval set is a few hundred support questions with graded reference answers, built by pulling real tickets, arguing with the support lead about what "correct" means, and iterating when the first version turned out to reward verbosity. The extraction feature needs an entirely new set: real transport orders, in the formats customers actually send, with field-level ground truth annotated by someone who knows that a missing reference number is worse than a mis-parsed address. Eval set reuse across features is close to zero, and that annotation work is the single most underestimated line item in any follow-on scope. It is also the line clients most want to do themselves and most often stall on.

**The prompt and output contract.** Feature one's prompt is tuned for a conversational tone, a refusal policy and a citation format. Feature two needs a strict schema, a confidence signal per field, and a defined behaviour when a document is a scanned fax at an angle. That is new design, new failure analysis, and new iteration cycles. The [structured output failures nobody dashboards](/en/blog/llm-structured-output-failures-production) are a feature-two problem that feature one never had to solve.

**The retrieval design.** If feature two needs retrieval at all, its chunking, metadata filters and ranking are a fresh set of decisions driven by this document corpus. Reusing feature one's indexing strategy because it exists is how you end up with a vector store tuned for help-centre articles being asked to serve 14-page freight contracts.

**The domain failure modes.** Every AI feature has a list of ways it goes wrong that only its own domain produces. For the assistant it was tone drift and over-refusal. For extraction it is silent field substitution, confidence that does not correlate with correctness, and the long tail of customers who send three orders in one PDF. Finding that list is empirical work. You cannot inherit it, and the honest version of a [full build scope](/en/blog/full-ai-feature-build-scope-cost) prices the finding, not just the fixing.

## Shared stack, shared blast radius

This is the cost that appears in no quote I have ever read. Once feature two sits on feature one's model router, prompt store and monitoring, you no longer have two independent features. You have one coupled system with two user-facing surfaces.
provider client  -> assistant  (live, customer-facing)
                 -> extraction (live, writes to shipment records)
prompt store     -> shared templates, shared deploy
model router     -> one tier change affects both paths
eval CI gate     -> one red suite blocks both releases

Concretely: a model deprecation now forces two migrations in one window instead of one. A shared system-prompt template edited for extraction quietly changes assistant behaviour. A router change that moves the cheap tier up a notch improves extraction accuracy and adds 600ms to chat. And a red eval suite on one feature blocks the deploy pipeline for both, which is fine until the week someone needs a hotfix. None of this makes shared infrastructure wrong. It makes it an engineering obligation: regression coverage that runs both features' suites on any shared change, and an explicit owner for the shared layer. Budget a week for that, and put it in the SOW rather than discovering it during the first [model migration](/en/blog/llm-model-migration-canary-test).

## Two features, side by side

Same team, same company, one senior engineer with product support. These are the shapes I would put in an AI feature scope estimate for this hypothetical, not benchmarks.

Feature one, the support assistant, roughly ten weeks: infrastructure and plumbing 3, eval set construction and ground truth 2, prompt and retrieval iteration 2.5, UI and escalation path 1.5, hardening and launch 1.

Feature two, the extraction feature, roughly seven: infrastructure 0.5 (configuration, not construction), eval set and field-level annotation 2.5 (larger than feature one, because field-level truth is finer-grained than answer-level truth), prompt and schema iteration 2, integration with the shipment record and its write path 1, shared-layer regression work 1.

Seven against ten is a real saving and worth having. It is not five. And notice that the only line that collapsed is the one everyone points at, while the eval line went up, because document extraction needs more annotated examples than a support assistant does. Anyone quoting five has priced the infrastructure delta and silently assumed the rest is free.

## The question worth asking before you sign

Ask what percentage of the quote is eval and ground truth work, and who is doing it. A follow-on quote that puts eval below 15% of total effort has either copied feature one's harness and called the job done, or it is planning to hand you the annotation work in week three without saying so. That single number tells you more about whether feature two is genuinely smaller than any reuse inventory will. If the answer is credible and the eval set is being built fresh, the halving might even be closer than I suggested. If the answer is vague, the AI feature build cost you signed is not the one you will pay.

A Full Build at Jaize Tech runs six to twelve weeks with one senior engineer owning the feature end to end, and for a follow-on it starts by auditing what the first build's stack actually buys you versus what resets to zero, so the scope reflects the real delta rather than an assumed one. You can read how the [engagements are structured](/en/services), or send me the two feature descriptions and the first build's repo access and I will tell you where the weeks go: [get in touch](/en/contact).
