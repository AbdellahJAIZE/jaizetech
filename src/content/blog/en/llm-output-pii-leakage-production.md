---
title: "LLM Output PII Leakage: Why Clean Isolation Tests Still Fail"
description: "Tenant isolation doesn't stop LLM output PII leakage. Learn the four leak sources, why regex fails, and the AVG breach rules that apply at 02:00."
published: "2026-12-12"
tags: ["LLM output PII leakage", "AVG", "RAG", "data protection", "AI compliance"]
ogImage: "/images/blog/llm-output-pii-leakage-production/cover.jpg"
primaryService: "hardening"
---
Tenant isolation testing proves exactly one thing: customer A cannot retrieve customer B's documents. It says nothing about whether customer A's own response contained a real name, a mobile number or a home address that had no business being on that screen. LLM output PII leakage is a different failure mode with different entry points, and I keep finding it in systems whose isolation test suite is entirely green.

The call usually comes from the same place. A user forwards a screenshot, or the DPO runs her own prompt during an internal review, and a response contains personal data about someone the user has no relationship with. Engineering's first instinct is to look for a cross-tenant bug, because that is the leak everyone has a test for. Four hours later the tenant filters check out, the vector query was scoped correctly, and nobody can explain the output.

What follows is the pipeline walk I do in that situation, in the order I do it, plus what the AVG actually requires once you know what happened.

## Isolation and PII safety are two different guarantees

Multi-tenant isolation answers a routing question. Given a request from tenant X, does every byte of context come from tenant X's partition. You test it with adversarial prompts, forged tenant IDs, missing metadata filters, and a query that should return nothing. I have written about [where RAG actually leaks across tenant boundaries](/en/blog/multi-tenant-ai-feature-data-leaks), and that work is necessary.

PII safety answers a content question. Given that every byte came from the right tenant, is this specific personal data appropriate for this specific requester, in this specific response. A support agent at tenant X querying "what did we promise this customer" can be perfectly isolated and still get a response quoting three other customers' email addresses from a ticket thread that happened to be semantically similar. Correct lane, wrong passenger.

The distinction matters because the two failures have no overlapping fix. Isolation is solved with hard metadata filters and a deny-by-default query path. PII surfacing is solved inside the tenant, with context-level redaction and role-aware retrieval. Teams that have shipped the first one often assume the second came free.

## Where LLM output PII leakage actually starts

There are four entry points, and I check them in this order because that is roughly the order of frequency in my own incident notes.

![LLM Output PII Leakage: Why Clean Isolation Tests Still Fail](/images/blog/llm-output-pii-leakage-production/1.jpg)

**Retrieved context.** The dominant source. Your knowledge base was built from ticket exports, CRM notes, contract PDFs, Slack archives, or email threads, and nobody stripped personal data during ingestion because the plan was "it's internal anyway". Then the retriever does its job: it finds the three most semantically similar chunks, and chunk two is a 2024 email signature with a direct line and a private address. This is classic RAG data leakage, and it is an ingestion problem that presents as an output problem.

**Conversation memory.** A user pastes a customer list into turn three to get it summarised. Turn nine, after a summarisation pass compressed the history, the model still has a residue of those names and attaches one to an unrelated answer. Session memory that persists across users (a shared agent, a team workspace, a cached "assistant state") turns this into a genuine cross-person disclosure, and it is worth checking whether the memory store is actually keyed per user or per workspace. I have seen that distinction get lost in a refactor.

**The prompt itself.** Few-shot examples are where real PII hides in plain sight, because someone built them by copying a good real exchange out of production. It works beautifully, so nobody touches it again. Now every single response is generated with a real person's name and account number in context, and the model will occasionally repeat it, usually when the user's query is vague enough that the example is the strongest signal available. Same story for system prompts carrying an escalation contact's mobile number. The related trap is test fixtures: if your eval set is a raw production export, that data is now in CI logs, in trace storage, and in whatever the eval vendor keeps. That is its own compliance problem, which is why I argue for [synthetic test data built on purpose](/en/blog/ai-feature-build-test-data-gdpr) rather than a sanitised export.

**Generation.** The model invents a name, an IBAN-shaped string or an email that looks exactly like real PII. Sometimes it is pure fabrication. Sometimes it is memorised from pretraining. For breach assessment, the difference is not obvious to your DPO at first look, and "it was hallucinated" is a claim you have to be able to support with the trace. A response that confidently gives a user someone's fabricated phone number is a hallucination problem and a data-protection problem at the same time.

## The regex filter catches the PII you already thought of

Nearly every team arrives at the same first fix: a post-processing pass over the response with patterns for email addresses, phone numbers, BSN, IBAN, postcodes. Ship it, close the ticket.

Pattern matching is genuinely good at structured identifiers. An IBAN has a checksum. A BSN has an 11-proef. A Dutch postcode has a fixed shape. Validate those properly and you will catch nearly all of them with a very low false-positive rate. Keep that layer.

What regex cannot do is names, and names are most of your exposure. "Spoke with the facility manager at the Eindhoven site, Jeroen, about the invoice" contains personal data and matches no pattern you will write. Neither does a free-text address written as "above the bakery on Kerkstraat". Neither does a job title plus an employer plus a city, which under the AVG is perfectly capable of identifying one person. Effective PII redaction for LLM pipelines needs an NER layer (a small transformer model trained on Dutch and English entities, or a provider's detection API) running alongside the deterministic patterns, and you need to measure its recall on your own corpus rather than trusting a model card. In my experience the gap between a vendor's reported recall and what you get on real Dutch business documents is large enough to change your architecture.

Two things to watch. Entity detection trained mostly on English under-performs on Dutch name morphology and on transliterated names, which skews your misses toward exactly the population most likely to complain about it. And a redactor tuned for high recall will shred legitimate answers, so you need the over-redaction rate in your evals too, next to [the over-refusal metric nobody tracks](/en/blog/llm-over-refusal-production).

## Filter the context, not the answer

Here is the architectural point that actually changes outcomes. Output filtering runs after the personal data has already been sent to the model provider, already been written to your trace store, and in a streaming UI already been rendered token by token on the user's screen. You are scrubbing a copy while the original is in four other places.

Run detection on retrieved context before it enters the prompt:
query -> retrieve (tenant-scoped) -> PII detect + pseudonymise chunks
      -> role-based policy check -> assemble prompt -> generate
      -> output check (regex + NER, assertion only) -> stream

Pseudonymise consistently inside the request: replace "Jeroen de Wit" with `[PERSON_1]` everywhere it appears in the context, so the model can still reason about who did what, then either leave the placeholder in the answer or re-hydrate it only for requesters whose role permits that field. The model never receives the real value it does not need. The provider never logs it. Whether you are allowed to send it at all is a separate question I worked through in [the practical GDPR read on sending company data to OpenAI](/en/blog/company-data-openai-gdpr-netherlands).

The post-generation check stays, but its job changes. It is no longer the control. It is the assertion that the control worked, and every time it fires you have found a hole upstream. Alert on it, count it, treat each hit as an incident with a root cause rather than a successful block. Output filtering in production AI is a smoke detector, not a sprinkler.

## What makes it reportable, and who decides that at 02:00

Under Article 33 of the AVG you have 72 hours from becoming aware of a personal data breach to notify the Autoriteit Persoonsgegevens, unless the breach is unlikely to result in a risk to the rights and freedoms of the people involved. Article 34 adds notification of the affected individuals themselves when the risk is high. Article 33(5) requires you to document every breach internally, including the ones you decide are not reportable.

The word that bites is "aware". Awareness is organisational, not individual. The clock does not wait for the incident channel to agree on a severity label. An unexplained PII response reported by a user on Friday evening is a candidate breach from the moment someone in your organisation reads it.

Which means the decisions that matter get made before the incident:

- Who classifies an AI output disclosure, and what is their escalation path outside office hours. The on-call engineer should never be deciding reportability alone.
- Can you reconstruct, for that one response, which chunks were retrieved, which prompt version was active, what the detector returned, and which model served it. Without that, the honest answer to "whose data was exposed and how many times" is "we don't know", and that answer tends to turn a judgement call into a notification. The [decision-record layer](/en/blog/ai-audit-trail-production-logging) is what makes the assessment possible at all.
- Can you query backwards. One leaked response is an incident. The real question is how many other users got a similar answer in the past 90 days, and that requires replaying historical queries through your current detector.

A hallucinated identifier that matches no real person is typically not a breach, but you need the trace to show it. "The model made it up" is a defensible position only when it is evidenced.

## One week of fixes, versus what needs a sprint

Things a competent team can do in a week, roughly in this order:

1. Grep every prompt template, few-shot block and system message in the repo for real personal data, and replace it with synthetic equivalents. This finds something surprisingly often.
2. Add validated detectors for the structured identifiers that matter in your domain (BSN with checksum, IBAN, email, phone) and log every hit without blocking, so you learn your actual base rate before you change behaviour.
3. Confirm your conversation memory and any response cache are keyed per user, not per workspace or per tenant.
4. Sample 200 real production responses and have a human mark PII. You cannot prioritise this without knowing whether your rate is 0.2% or 6%.
5. Write the escalation path: who gets called, who classifies, where it gets documented under Article 33(5).

What does not fit in a week: ingestion-time pseudonymisation across an existing corpus with consistent entity mapping, role-aware retrieval policy, a Dutch-tuned NER layer with measured recall and over-redaction rates, an eval suite with adversarial extraction prompts that runs in CI, and the trace schema that lets you answer the regulator's questions in hours instead of days. That is three to six weeks of work, and most of it is plumbing rather than modelling.

A Production Hardening engagement is where I take that second list: map every path personal data takes into the context window, build the pre-generation filter and the post-generation assertion, and wire the evals and monitoring that catch the next one before a user does. The shape of the work is on the [services page](/en/services); if you have an output you cannot explain yet, [send me the trace and the question](/en/contact) and we can start from there.

## FAQ

**Is an LLM response containing another customer's personal data automatically a data breach under the AVG?**
Not automatically, but it is a candidate breach that you must assess and document. The test in Article 33 is whether the unauthorised disclosure is likely to result in a risk to the rights and freedoms of the people concerned. One internal user seeing a colleague's work email sits differently from a customer-facing assistant disclosing health or financial details. Either way, Article 33(5) requires an internal record, and the 72-hour clock starts when your organisation becomes aware, not when the assessment finishes.

**Can I just rely on my LLM provider's content filters to stop PII leaking?**
No. Provider safety filters target harmful content categories, not your definition of personal data in your jurisdiction. They do not know that a combination of employer, job title and city identifies one person in your dataset, and they have no view of which fields your requester is authorised to see. Role-aware policy is yours to implement.

**Does pseudonymising retrieved context degrade answer quality?**
Less than teams expect, provided the mapping is consistent within a request and the placeholders are typed (`[PERSON_1]`, `[ORG_2]`, `[IBAN_1]`). Models handle referential reasoning over placeholders well. Quality drops when the redactor is inconsistent, so the same person becomes two different tokens, or when it strips context the answer actually needed. Both are measurable with a before-and-after eval set.

**How do I tell whether PII in an output was retrieved or hallucinated?**
Check the retrieved chunks for that request against the output string, and search your corpus for the value. If it appears in neither, it was generated. This requires that you store retrieved document IDs and chunk hashes per inference. If you are not logging that today, it is the single most useful thing to add before the next incident, because without it you cannot distinguish a fabrication from a disclosure under time pressure.
