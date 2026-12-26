---
title: "AI Build Code Escrow: Why It Still Leaves You Exposed"
description: "An AI build code escrow clause protects the repo, but the eval set, model weights, and infra access are what actually stall a takeover."
published: "2026-12-26"
tags: ["AI build code escrow", "SOW continuity", "vendor risk", "AI vendor contracts", "fixed-price AI build"]
ogImage: "/images/blog/ai-build-vendor-collapse-escrow/cover.jpg"
primaryService: "ai-features"
---
Most continuity protection in an AI build contract is written for a vendor that still exists. The handover clause assumes someone is around to do the handover. The named-engineer clause assumes a company that still employs the engineer. Both are good clauses and I argue for both, but neither one covers the scenario buyers actually worry about when they are days away from signing a six-to-twelve-week fixed-price SOW with a three-person studio: the studio stops being a company. That gap is what an **AI build code escrow** clause is meant to close, and in most of the drafts I read it closes maybe a third of it.

What follows is a hypothetical, built to match the shape of the worry rather than any real engagement. A mid-size Dutch SaaS company, a document-extraction feature, a three-person studio in Utrecht, a signed statement of work, and a KvK deregistration filed in week nine. I will walk through what a standard escrow clause would have released into the buyer's hands on that day, and what it would have left behind.

The short version of my conclusion: the repository is the cheapest thing you lose.

## The clause everyone signs, and the failure mode it doesn't cover

Open ten SOWs from small AI vendors and you will find continuity handled in one of two places. Either there is a handover section ("Supplier shall provide documentation and a knowledge transfer session upon completion") or there is a staffing section naming the lead engineer and restricting substitution. I have written about why [the wording of a handover clause matters more than its existence](/en/blog/ai-build-handover-clause-sow) and why [most SOWs skip the staffing question entirely](/en/blog/ai-build-named-engineer-clause).

Read both of those clauses as a continuity instrument and the problem is obvious. They are performance obligations. They bind a counterparty. If the counterparty dissolves, there is nobody left to perform them, and a performance obligation against a deregistered BV is worth what you would expect.

The second failure mode is quieter and more common than insolvency. The agency does not collapse; it gets acquired. The contract keeps running, the invoices keep arriving, and the two engineers who actually understood your retrieval pipeline take their payout and leave within the quarter. Nothing in the SOW was breached. The named-engineer clause often says substitution requires "a replacement of equivalent seniority", and the acquirer will cheerfully supply one. Equivalent seniority is not equivalent context.

## Week nine: a KvK deregistration and a half-finished extraction pipeline

In the hypothetical, the build is a document-extraction service for incoming supplier invoices. Twelve weeks fixed price, four milestones, milestone three signed off at the end of week eight. In week nine the buyer's CTO gets a short email: the studio is ceasing operations, the KvK filing is in, the remaining work cannot be completed. No bad faith, no drama. One founder had a health problem and the other had a job offer.

![AI Build Code Escrow: Why It Still Leaves You Exposed](/images/blog/ai-build-vendor-collapse-escrow/1.jpg)

Here is what the buyer has at that moment. A GitHub organisation owned by the studio, with the buyer's CTO added as a member rather than an owner. A staging environment running in the studio's own AWS account under their partner credits. API keys for OpenAI and a Dutch OCR vendor, issued on the studio's accounts. A Notion space with the architecture notes. One Loom recording from milestone two. An eval set of roughly 400 labelled invoices that the studio's engineer built by hand over weeks three to five, living in a private bucket. And a Mistral fine-tune, trained on a derived version of that set, served through an endpoint the buyer has never logged into.

The IP clause says all deliverables and work product are assigned to the buyer on payment. That clause is correct, enforceable, and almost useless on week nine, because assignment of ownership is not the same as possession of artefacts. Ownership tells you what you are entitled to. It does not tell you where it is or who can press the button.

## What an AI build code escrow actually releases, and on what trigger

A conventional source code escrow agreement is a three-party contract: buyer, supplier, and an escrow agent. The supplier deposits a build of the source at agreed intervals. On a defined release event, the agent hands the deposit to the buyer along with a licence to use and modify it. In the Netherlands these are usually set up so the licence is granted in advance and merely becomes exercisable on the trigger, specifically because a licence that first has to be negotiated with a curator after a faillissement is not a licence you want to rely on. Get your own lawyer to check the construction; the structure matters more than the brand of the escrow service.

In the hypothetical, escrow would have worked exactly as designed and still left the buyer stuck. Three reasons.

**Deposit cadence.** Most agreements I have seen specify quarterly or milestone-triggered deposits. A twelve-week build has at most four of those. A deposit taken at milestone three is six weeks of commits stale by the time anyone reads it, and in an AI build those six weeks are usually where the prompt iterations and the retrieval tuning live.

**Scope of the deposit.** The standard schedule covers source code, build scripts, and documentation. It does not cover datasets, model weights, API credentials, or cloud configuration, because the template was written for enterprise software in an era when the binary was the product. Nobody updated Schedule 2 for machine learning.

**Trigger definition.** Insolvency triggers are usually drafted around bankruptcy and surseance. A voluntary KvK deregistration by a healthy-but-tired two-person studio may not match any of them. Neither does an acquisition, unless you negotiated a change-of-control trigger, which small vendors resist and which almost no template includes by default.

So the buyer gets the repo. The repo was never the bottleneck. A competent senior engineer can read 11,000 lines of Python in two days.

## The three assets worth more than the repository

Rank what you actually lose when a vendor evaporates and the code comes third.

**Infra access comes first.** If the build ran in the vendor's cloud account, you do not own the environment, the IAM policies, the secrets manager, the queue configuration, or the logs that tell you what production traffic looked like. Recreating that from a repository is weeks, not days, and it is weeks of guessing. This is the single cheapest thing to fix before signature, and I have argued the whole case for it in [who really holds the keys to your AI build infrastructure](/en/blog/ai-build-cloud-account-ownership). Your account, your org, vendor gets scoped roles. No exceptions for "it's faster with our credits".

**The eval set comes second.** Those 400 labelled invoices represent a specific, expensive judgment: what counts as a correct extraction for this business, including the ambiguous cases somebody had to rule on. That labour is not in the code and it is not reproducible from the code. Lose it and your successor cannot tell whether their changes improved anything, which means the first six weeks after takeover are spent rebuilding the measuring instrument instead of shipping. A [continuous eval loop](/en/blog/llm-evaluation-production-continuous-eval) is an asset on the balance sheet of the build, and it should be delivered incrementally rather than at the end.

**Fine-tune artefacts come third.** Base model, exact training file, hyperparameters, the provider account the job ran under, and the resulting model identifier. Without the training file you cannot retrain when the base model gets deprecated, and base models do get deprecated. Without access to the hosting account you cannot even serve the thing you own. "We own the model" and "we can serve the model on Tuesday" are different sentences.

None of the three fit neatly into a standard escrow schedule, which is why I would rather force them into continuous delivery than into a vault.

## Single-vendor dependency is a risk you can actually price

CTOs tend to file vendor collapse under staffing risk, where it gets a shrug. File it under continuity risk and you can put a number on it, which changes the conversation with your CFO.

The number is: how many weeks and how much money does it take a new senior engineer to reach the state the old vendor was in? Call it a takeover cost. In my experience a takeover on a half-built AI feature [reprices closer to zero than to half](/en/blog/ai-feature-build-takeover-stalled-project), because the incoming engineer will not own code they cannot measure. With infra access, an eval set and the training artefacts in hand, that same takeover is a real discount against a from-scratch rebuild. Without them, the discount is mostly imaginary.

Which means every missing artefact converts into weeks of exposure you can estimate before you sign. That estimate is also the honest answer to whether a fixed-price structure is carrying the risk you think it is, a question worth settling early when you are [choosing between fixed price and time and materials](/en/blog/fixed-price-vs-time-materials-ai-build).

## Escrow terms that fit a fixed-price build without insulting the vendor

Small vendors read escrow demands as distrust, and sometimes they are right. The framing that works is continuity, not suspicion, and the cheapest version of it barely involves an escrow agent at all.

- Deposit cadence tied to commits, not quarters. A mirrored private repository in your own GitHub org, pushed weekly by CI, costs nothing and removes the staleness problem entirely.
- Schedule 2 rewritten for AI. Name the datasets, the labelled eval set with its labelling guidelines, training files, model identifiers, prompt versions, and infrastructure-as-code. If it is not listed, assume it is not deposited.
- A change-of-control trigger alongside insolvency, plus a plain cessation-of-business trigger that does not require a court filing to fire.
- A release test. Once during the build, your engineer takes the deposit and stands the system up in a clean environment. An untested deposit is a belief, not a control.

Most vendors I know would rather do the weekly mirror and the asset list than negotiate a formal escrow agreement, and the buyer ends up better protected. The paid escrow route earns its keep when there is something you genuinely cannot hold yourself, usually proprietary vendor tooling the studio reuses across clients.

## Three questions to ask before the filing, not after

Ask these in the vendor call, not in a redline round.

1. **Whose cloud account will this run in on day one, and whose on day ninety?** Any answer involving the vendor's account for production is a renegotiation.
2. **When does the eval set land in my repository?** "At handover" means you have no instrument until the end and none at all if the end never comes.
3. **If you stopped trading next month, what would I need that is not in the repo?** A vendor who has thought about continuity answers this in thirty seconds with a specific list. A vendor who has not will say "everything is in the repo", which is the wrong answer and a useful signal. It pairs well with the rest of the [technical questions worth asking before signature](/en/blog/vet-ai-vendor-before-you-sign).

A Full Build with me, six to twelve weeks end to end, is structured so none of this needs a vault: your cloud accounts, your repository from commit one, the eval set delivered as it grows, and a named engineer who owns the thing through handover. If you are about to sign with someone else and want a second read on the continuity terms, [the services page](/en/services) sets out the scope and [contact](/en/contact) reaches me directly.
