---
title: "POC Code Reuse: Why Only 10-15% Survives the Full Build"
description: "Most founders assume 70% POC code reuse into production. The honest number is 10-15%. Here's the real arithmetic vendors should quote."
published: "2026-12-26"
tags: ["POC code reuse", "AI product development", "software scoping", "MVP to production", "AI engineering"]
ogImage: "/images/blog/poc-to-full-build-code-reuse/cover.jpg"
primaryService: "ai-features"
---
"We already have 70% of it working" is the single most expensive sentence in a full-build kickoff. It is almost always said in good faith, by a founder who has watched their demo answer a real question with real company data, and it is almost always wrong by a factor of five. Honest **POC code reuse** on a typical AI prototype lands somewhere between 10% and 15% of the full build, not 70%, and the gap is not because the demo was badly written. It is because the demo and the product are different artifacts that happen to share a prompt.

I inherit POC repos regularly. Some of them are genuinely good: typed, readable, sensibly structured, written by a competent engineer in a hurry. The reuse number barely moves when the code is good, which is the part founders find hardest to accept.

So here is the arithmetic, run against a hypothetical but entirely ordinary case, and what a vendor should actually subtract from a quote when real POC code exists.

## The 70% number comes from demoing the output, not the system

The POC gets judged on one axis: does the thing happen on screen. A founder types a question, the model answers using their own documents, and the answer is good. From the outside that looks like the feature, finished, minus some polish.

What the demo proves is that the problem is solvable with current models and your data. That is real information, and it is worth the two weeks it took to get. It is also the cheapest question in the project. It says nothing about whether forty users can do it at once, whether user A can see user B's documents, what happens when the retrieval returns nothing, who gets paged at 02:00, or what the thing costs per month at real volume.

A POC answers "is this possible". A build answers "can this run unattended, for paying users, under someone's name". Those are not 70% the same project. The honest framing I use with clients is the one in [AI POC diagnostic: audit, harden, or rebuild](/en/blog/ai-demo-diagnostic-audit-harden-rebuild): the demo is evidence, not a foundation.

## Real POC code reuse is the prompt, not the pipeline

The artifacts that carry over from almost every POC I have taken on are small, and they are almost all knowledge rather than code.

![POC Code Reuse: Why Only 10-15% Survives the Full Build](/images/blog/poc-to-full-build-code-reuse/1.jpg)

The prompt survives. Not verbatim, but the structural decisions inside it: what context the model needs, what format the output has to be in, which instructions were load-bearing and which were decoration. If somebody spent two weeks discovering that the model only behaves when the source document's section header is included in the context block, that discovery is worth days of build time and it transfers completely.

The chunking and retrieval strategy usually survives in part. Chunk size, overlap, whether to embed headers, whether hybrid search beat pure vector on your corpus: these are empirical findings about your data and they hold. The code implementing them gets rewritten, because the POC version reads from a local folder and the production version reads from a document store with permissions, soft deletes and a reindexing job.

The model and provider choice survives, with a caveat. Knowing that the mid-tier model is good enough for 80% of queries and the top tier is needed for the rest is a finding. Hardcoding that split in a function is not an implementation, as I argued in [LLM model routing in production](/en/blog/llm-model-routing-production).

The evaluation examples survive, if they exist. More on that at the end, because it is the one artifact I would protect above all others.

Notice what is on that list: decisions, parameters, findings, examples. Maybe 200 to 400 lines of actual code in a build that will run to tens of thousands.

## Three layers that get rebuilt regardless of what the demo had

**Identity and data access.** The POC either has no auth or has a shared API key and a service account that can read everything. Production needs per-user identity, per-tenant isolation, row-level or document-level filtering applied at retrieval time rather than after it, and an answer to what happens when someone's permissions change mid-session. This is not a port of the POC's data layer, it is a different data layer. The failure modes are documented well enough in [multi-tenant AI data isolation](/en/blog/multi-tenant-ai-feature-data-leaks) that I will not repeat them, but the short version is that filtering after retrieval leaks and almost every POC filters after retrieval.

**Failure handling.** The demo has a try/except around the model call, if that. Production needs timeouts, retries with backoff that distinguish between a 429 and a 500, idempotency so a retried write does not fire twice, a fallback when the provider is degraded rather than down, partial-failure handling when retrieval succeeds and generation fails, and structured output validation with a repair path. Every one of those is new code. Together they are frequently a third of the backend work.

**The application shell.** The POC's UI is Streamlit, a Gradio box, or a single React page with a fetch call. The product needs streaming with cancellation, conversation persistence, loading and error states that are not a spinner, feedback capture, an admin view, and mobile behaviour. The styling of the demo page is throwaway. The interaction design underneath it was never written.

## Why the model call was always the cheapest line in the quote

Look at where hours go on a shipped AI feature and the LLM integration itself is a small slice. The provider SDK is twenty lines. Streaming is maybe a day. The expensive parts are the ones that exist in every serious software product and have nothing to do with AI: access control, persistence, background jobs, observability, deployment, CI, migrations.

That is why a working POC moves the **AI feature build cost** so little. The demo optimised the one part that was already cheap. [A full AI feature build has seven layers](/en/blog/full-ai-feature-build-scope-cost) and most POCs touch one and a half of them.

This also explains a reaction I see often, which is a founder feeling cheated by the quote. The feeling makes sense from inside their experience: they got from nothing to a working answer in two weeks with one engineer, so twelve weeks for "the same thing plus login" reads as padding. It is not padding. It is the first time anyone has priced the other six layers.

## A worked case: a lead-qualification POC, repriced for its backend

Take a hypothetical B2B SaaS company with a lead-qualification assistant. The POC ingests inbound form submissions, enriches them against the company's historical CRM export, scores each lead against an ICP definition, and writes a short qualification summary. It works. The founder has shown it to the sales team and two of them want it live next month.

The POC is about 900 lines of Python across four files, plus a Streamlit page. It was built in three weeks by a strong generalist developer. Nothing about it is sloppy.

What transfers to a twelve-week **POC to production build**: the scoring prompt and its rubric, the finding that the model needs the lead's company size bucket and industry in the context or it over-scores enterprise fits, the decision to use a mid-tier model, the CSV field mapping from the CRM export, and roughly 40 hand-labelled leads with agreed-correct scores. Call it two weeks saved on prompt iteration and rubric design, plus a few days of integration discovery.

What gets rebuilt: live CRM integration with OAuth and webhooks instead of a CSV export, per-rep visibility rules, idempotent writes so a retried webhook does not create two qualification records, a queue because form submissions arrive in bursts, an audit trail for why a lead was scored the way it was, monitoring and cost attribution, the actual UI inside the existing app, and an eval suite that runs on every prompt change.

Against a twelve-week scope, the honest subtraction is roughly one and a half to two weeks. That is somewhere around 12% to 15%. Not nothing, and worth naming in the SOW. Nowhere near the 70% the founder started from. The same arithmetic is why [an AI build takeover reprices from zero, not half](/en/blog/ai-feature-build-takeover-stalled-project).

## What a vendor should honestly subtract when real POC code exists

If I am quoting a **full AI build scope** and you hand me a POC repo, the reductions I will actually apply are these:

- **Prompt and rubric development:** reduced, often by half, if the prompt has been iterated against real inputs rather than three happy-path examples.
- **Retrieval tuning:** reduced if chunking and search strategy were measured, not guessed. Ask the POC author whether they compared anything. If the answer is "it seemed to work", there is no saving.
- **Discovery:** reduced by a few days, because the POC proves data access is possible and surfaces the awkward fields.
- **Model selection:** reduced to near zero if cost and latency were measured at realistic input sizes.

What I will not reduce: auth, data isolation, error handling, observability, deployment, UI. Those scale with your product, not with your demo. A vendor who discounts those lines because "you already have code" is either not reading the repo or is planning to hand you the demo again with a login screen on it.

Be suspicious of a quote that drops 40% on sight of a POC. It usually means the original estimate was inflated, or the vendor intends to build on top of demo-grade foundations and call it done. The scoping conversation worth having is the one in [how to scope an AI pilot that ships](/en/blog/ai-pilot-to-production-scoping), run before the SOW rather than after.

## The POC artifact worth protecting from day one

If you take one thing from this: keep a labelled example set. Thirty to fifty real inputs with the output you consider correct, written down while you are building the demo, updated every time you discover a case the model gets wrong.

That file is the single highest-transfer artifact a POC can produce. It becomes the eval suite, the acceptance criteria, the regression guard on every prompt change, and the thing that settles arguments about whether a model swap made quality better or worse. It costs almost nothing to maintain during the POC and it is nearly impossible to reconstruct afterwards, because nobody remembers which twelve inputs were the hard ones. Most POCs do not have it. The ones that do genuinely start the build a few weeks ahead, and it has nothing to do with their code.

A **rebuild vs reuse AI code** decision gets much easier when the demo shipped with evidence of what "correct" means.

A Full Build runs six to twelve weeks and almost always inherits a POC repo. I would rather tell you in week zero which two weeks your demo actually saved than discover in week eight that we both assumed the other one had priced auth. The [services page](/en/services) has the scope, and [contact](/en/contact) if you want your repo read before you sign anything.
