---
title: "The AI Integration Build Nobody Priced Into the Buy Decision"
description: "Buying an AI tool doesn't skip the AI integration build: auth, tenant mapping, sync, and monitoring still cost six weeks of engineering."
published: "2026-12-26"
tags: ["AI integration", "build vs buy", "software engineering", "SaaS", "enterprise AI"]
ogImage: "/images/blog/ai-tool-integration-build-scope/cover.jpg"
primaryService: "ai-features"
---
You signed the contract to avoid a build. The build starts anyway, and nobody on either side has put a number on it.

That is the recurring shape of a buy decision for an AI capability. The vendor demo was good, the per-seat pricing beat a six-figure internal project, procurement is happy, and the kickoff call is next Tuesday. What nobody scoped is the **AI integration build**: the four to eight weeks of your own engineering that sit between "we bought it" and "it works inside our product, with our auth, our data, our on-call rotation". The vendor's SDK README makes that look like an afternoon. It is not an afternoon.

I am not relitigating the decision here. [Build vs buy quietly becomes a build](/en/blog/build-vs-buy-software-netherlands) covers that argument, and the ownership question has been chewed over enough. This is the execution plan: what the six weeks after signature actually contain, who has to staff them, and which parts of the integration the vendor's documentation leaves silently to you.

## The contract is signed, and the integration project just started

Use a concrete shape to think about. A B2B SaaS company with roughly 300 enterprise customers buys a support AI product: it reads an incoming ticket, drafts a reply from the customer's own knowledge base, suggests a category and priority, and hands anything uncertain back to a human agent. The company already runs a ticketing stack (Zendesk or a self-hosted equivalent), a customer database, and a knowledge base that is half Confluence and half markdown in a repo.

The vendor's onboarding doc says: create an API key, POST a ticket payload to `/v1/draft`, render the response. Three endpoints. A TypeScript SDK with types. An example app that works in ten minutes.

Everything in that paragraph is true, and none of it is the project. The project is that your tickets do not look like their example payload, your knowledge base is not one corpus, your customer identities live in a different system than your ticket identities, and the moment a draft reply with the wrong customer's contract terms reaches a real inbox, it is your incident, not the vendor's.

## Auth and data mapping eat the first two weeks of the AI integration build

In every integration of this shape I have seen, the SDK call is the smallest line item. The first two weeks go to identity and shape.

![The AI Integration Build Nobody Priced Into the Buy Decision](/images/blog/ai-tool-integration-build-scope/1.jpg)

Identity first. The vendor needs to know which of your 300 customers a ticket belongs to, because the drafting must retrieve from that customer's knowledge base and nobody else's. So you now own a tenant mapping: your internal `account_id` to their `workspace_id`, created and kept in sync, with a defined behaviour for a customer who churns and a customer who gets merged into another after an acquisition. If the vendor offers one workspace per tenant, you are provisioning 300 workspaces and writing the script that does it. If they offer a `tenant_id` field on the request and promise isolation inside their system, you have inherited a trust assumption you cannot verify, and you should read it the way [multi-tenant AI data isolation](/en/blog/multi-tenant-ai-feature-data-leaks) describes before you accept it.

Then there is the machine-to-machine auth. The SDK example uses a long-lived API key in an env var. Your security review will not accept one shared key for all tenants, because a leaked key then reads every customer's knowledge base. So you need per-tenant credentials or a signed-request scheme, a rotation path, and a place to store secrets that is not the repo. If the vendor only issues one org-level key, the mitigation lands in your code: a proxy service that holds the key, authenticates your own callers, and enforces the tenant boundary before the request ever reaches the vendor. That proxy is not in anyone's estimate and it is a real service with a deploy, a health check, and an owner.

Data mapping is the other half. Your ticket object has a `subject`, a threaded `comments` array with internal notes mixed into customer-visible replies, attachments, a custom field for contract tier, and a `requester` that is sometimes an email address with no account behind it. The vendor wants a flat `{ticket_text, customer_context}`. Deciding what goes into `ticket_text` is a product decision disguised as a field mapping: include internal notes and you leak agent chatter into customer drafts, exclude them and the model loses the context that makes the draft good. Someone has to make that call, test it against real tickets, and write it down. That someone is on your team.

## The sync job the vendor's docs never mention

The demo indexed one knowledge base once. Production needs that index to stay true, and continuous sync is almost always left entirely to the buyer.

Concretely, for the support example:

- **Initial load.** 300 customers, a few hundred articles each. Rate limits on the vendor's ingest endpoint mean this is a batched job with resumability, not a loop. Expect it to run for hours and to fail partway the first time.
- **Incremental updates.** When a customer edits an article, the index must follow. Confluence webhooks are flaky and the markdown repo has no webhook at all, so you end up with a scheduled diff job plus a webhook path, and both need idempotency so a double-fire does not create duplicate documents.
- **Deletions.** The case that gets skipped. A customer deletes a pricing article because the pricing changed. If your sync only upserts, the old article keeps answering questions for months. Soft-delete semantics, tombstones, or a periodic full reconcile: pick one deliberately.
- **Backfill after a vendor-side change.** When the vendor migrates embedding models or changes chunking, your whole corpus may need reindexing. If your sync job cannot do a full replay on demand, that week becomes a scramble. I have written about why [embedding model deprecation silently breaks retrieval](/en/blog/embedding-model-deprecation-migration), and a bought tool does not exempt you from it, it just removes your visibility into when it happens.

A reconciliation check belongs here too: a nightly job that counts documents on your side and on theirs per tenant and alerts on drift. It takes maybe a day to build and it is the single thing that catches silent sync failure before a customer does.

## Monitoring and cost become your obligation the day it goes live

The vendor dashboard shows vendor metrics: requests, average latency, maybe a satisfaction score. Your support leads will ask different questions. Which customers get drafts that agents discard? Did the suggestion quality drop after Tuesday? Why did last month's bill jump 40%?

None of that is answerable from the vendor dashboard, because the discard signal lives in your ticketing system and the attribution lives in your request logs. So the integration includes your own telemetry: log every vendor call with tenant, ticket id, latency, token or unit count if the API returns it, and the outcome you can observe downstream (draft sent as-is, draft edited, draft discarded, escalated). That join between vendor call and human outcome is the only thing that tells you whether the tool works, and it is the same per-customer attribution problem as [LLM cost attribution](/en/blog/llm-cost-attribution-per-customer), except the usage meter is now someone else's black box.

Failure handling is yours as well. When the vendor's API returns 503 for eleven minutes, what does an agent see? A spinner, a stale draft, or a clean "drafting unavailable, continue manually"? Timeouts, circuit breaking, and a degraded path are integration work, and they only exist if someone writes them.

## A worked six-week plan for the support AI drop-in

Here is the shape I would put in a plan for that example, assuming one senior engineer owning it with part-time help from someone who knows the ticketing stack. It is a realistic sketch for this scenario, not a measured average.

**Week 1.** Tenant mapping model and provisioning script. Auth design, proxy service skeleton if the vendor only issues org keys. Pull 500 real tickets into a fixture set.

**Week 2.** Ticket payload mapping, including the internal-notes decision, tested against the fixtures. First end-to-end draft on staging for three pilot tenants.

**Week 3.** Knowledge base ingest: initial load with batching and resume, plus the Confluence webhook path. Reconciliation counter.

**Week 4.** Deletions and incremental sync for the markdown repo. Telemetry schema and the join to ticket outcomes. Degraded path and timeouts.

**Week 5.** Pilot with two or three internal-facing customers. Review discarded drafts with the support lead, fix the mapping issues that surface, tune what gets escalated. This week always finds something.

**Week 6.** Rollout tooling: per-tenant enablement flag, runbook for "drafts are wrong for one customer", cost dashboard, on-call handoff.

Six weeks, one senior engineer, for a tool you bought. That is the number that was missing from the business case, and it is the honest **AI vendor integration timeline** for anything that touches tenant data and a system of record.

## Three questions to ask before you sign, not after

If you are still pre-signature, these three move the most risk:

1. **"Show me a customer who integrated into a multi-tenant product, and what they had to build."** Not a logo slide. Ask what the buyer's engineers wrote. If the vendor cannot answer, your team is the first to discover it.
2. **"How does sync work, including deletions and full reindex?"** The quality of this answer predicts your week three and four almost exactly.
3. **"What do I get in my own logs?"** If the answer is "use our dashboard", budget for building the telemetry join yourself.

Then put the integration in the business case as a line with a number on it. A buy that needs six weeks of senior engineering is still often the right call. A buy that was costed as zero weeks of engineering is just a build with worse planning, and the comparison with [a full feature build's real layers](/en/blog/full-ai-feature-build-scope-cost) is only meaningful once both sides of it are priced.

When the integration turns out to carry the real engineering risk, auth boundaries, sync reliability, tenant isolation, observability, that work has the same shape as a Full Build: six to twelve weeks with a senior engineer owning the feature and the product around it end to end, pointed at a vendor's API instead of a model. That is the engagement I run for teams in exactly this position, and the [services page](/en/services) sets out what it covers. If you have a signed contract and an unscoped integration, [get in touch](/en/contact) before week one rather than after week five.
