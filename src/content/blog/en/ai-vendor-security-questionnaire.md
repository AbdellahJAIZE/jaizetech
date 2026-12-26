---
title: "AI Vendor Security Questionnaire: Why Your Form Fails Solo Vendors"
description: "Your AI vendor security questionnaire was built for a company with an org chart. Here's how to score it when the vendor is one engineer."
published: "2026-12-26"
tags: ["AI vendor security questionnaire", "vendor due diligence", "data processing agreement", "SOC 2", "AI build governance"]
ogImage: "/images/blog/ai-vendor-security-questionnaire/cover.jpg"
primaryService: "ai-features"
---
Most of the AI vendor security questionnaire that lands on my desk was written for a company with a floor plan. I can usually tell by page two: it asks for an organisational chart, the name of the person accountable for security governance, the documented offboarding procedure for departing personnel, and the date of the last penetration test performed by an independent third party against our production environment. On a full build engagement with me, your cloud account is the production environment. There is no departing personnel. There is one person, and he is in the kickoff call.

Procurement is not being stupid here. The risk they are controlling for is real, and on an AI feature build it is arguably larger than on a normal software project, because the thing being built sends your data to third-party model providers and produces output that a user will act on. The problem is that the form scores pass/fail. Run it that way and you get one of two outcomes: you disqualify the most accountable vendor on your shortlist, or you pass the agency that has learned which boxes to tick and will put a junior on the build in week three.

The useful move is to stop treating the questionnaire as a gate and start treating it as a way to size the risk you are about to accept. Some questions have a legitimate substitute when the vendor is one engineer. Some expose a real gap that belongs in the contract and in the price. And a few should make you stop, because a confident answer to them is evidence of nothing but practice.

## The line that was written for a company, not a person

"Describe your information security organisation, including the role responsible for security governance and the reporting line to the board."

There is no honest answer to that from a solo operator other than: it is me, and there is no reporting line. What I can tell you is what I actually do, which is a different kind of statement. I work from one machine with full-disk encryption and a hardware key for MFA. Client code lives in your repository, not mine. Credentials live in your secret manager, issued to an account you control. I do not keep production data locally, and the test data I use is whatever we agreed to generate or mask in week one.

None of that fits in the box. All of it is checkable. The gap between those two sentences is the whole subject of this article, and if your process has no way to accept a verifiable practice in place of an unverifiable attestation, the process will reject exactly the vendors who tell you the truth. Worth reading alongside this: the staffing question most SOWs skip, because "who is actually doing the work" is the security control that matters most and almost never appears on the form.

## What the AI vendor security questionnaire can actually verify, and what it is guessing at

Split the form into two columns before you send it. Column one is everything you can independently confirm. Column two is everything where you are trusting a PDF.

![AI Vendor Security Questionnaire: Why Your Form Fails Solo Vendors](/images/blog/ai-vendor-security-questionnaire/1.jpg)

You can verify: the KvK registration and VAT number, the certificate of insurance with its limits and renewal date (ask for the certificate, not a claim that cover exists), a signed data processing agreement, references you call yourself rather than read, the commit history once work starts, and the access list in your own identity provider. You can verify the architecture, because you can ask the engineer to draw the data flow and then check it against the code at the first milestone.

You cannot verify: that a security policy document describes what the vendor does rather than what a template said. Anyone can buy a fourteen-page information security policy and put their logo on it. I have seen them from firms whose engineers were sharing an API key in a Slack channel. A policy document is the single lowest-signal artefact in the whole packet, and it is usually the one procurement weights highest because it is the one that arrives fastest.

So weight column one. On a build engagement, the strongest control you have is not a document the vendor wrote. It is the fact that you own the cloud account, you issue the identity, and you can revoke it in thirty seconds.

## SOC 2 is the wrong ask here, and there is an honest substitute

SOC 2 is an audit of a service organisation's controls over its own systems, across a period, signed by a CPA firm. The question it answers is "can I trust the environment this vendor operates on my behalf". If I am building inside your AWS or Azure tenant, there is no environment I operate on your behalf. There is nothing for the auditor to scope. A SOC 2 report from a one-person company, if you ever get offered one, covers a laptop and a password manager, and it costs more than it tells you.

The substitute that actually reduces risk is inheritance. You are already running on a certified platform, so write the engagement so the build inherits your controls instead of recreating them:

- All work happens in cloud accounts you own, with billing in your name. If the vendor proposes to build in their account and migrate later, that is a separate and much larger conversation about [who really holds the keys](/en/blog/ai-build-cloud-account-ownership).
- Identity is issued by you, through your IdP, with MFA enforced and least privilege scoped to the resources in the SOW. No shared credentials, no personal API keys for model providers.
- Access logging stays in your tenant, where the vendor cannot alter it.
- Offboarding is one access review on the last day, which your own team performs.
- The vendor's device requirements are stated in the SOW: disk encryption, screen lock, no client data at rest outside approved storage.

That set is a better SOC 2 alternative for a freelancer than any certificate, because every line of it is enforced by your systems rather than promised by theirs. Where the SOC 2-shaped questions genuinely still apply is the sub-processor chain: the model providers, the vector database, the observability vendor. Those are real service organisations, they do have reports and EU data residency options, and they are the ones who will actually hold your data.

## A data processing agreement sized for one engagement

Most DPAs I get sent are the buyer's SaaS template, which assumes a multi-tenant platform processing data continuously for years. A build engagement is not that. It is a defined period, a defined dataset, and a hard stop.

Article 28 still requires what it requires: subject matter and duration, nature and purpose, categories of data subjects and personal data, processing only on documented instructions, confidentiality, Article 32 measures, sub-processor authorisation, assistance with data subject rights, and deletion or return at the end. For a data processing agreement on an AI build, four of those clauses are where the actual negotiation happens.

Sub-processors need to name the model providers explicitly, with the endpoint and region, not a generic "cloud service providers" line. If the feature calls a US model API, say so in the DPA and handle the transfer basis properly rather than discovering it during a customer audit. I wrote a longer practical read on [sending company data to OpenAI under the GDPR](/en/blog/company-data-openai-gdpr-netherlands) that covers the retention settings and the transfer question in more detail.

Test data is the clause people skip. Developers need realistic data to build against, and the fastest path is a production export, which is also the fastest path to a reportable incident. Agree the masking or synthesis approach before week one, not when the pipeline is already running on [a raw export that fails the AVG](/en/blog/ai-feature-build-test-data-gdpr).

Deletion at the end of the engagement must cover local working copies, not just the shared drive. And the audit right should be proportionate: an interview, a walkthrough of the data flow, and access to the repository is a real audit of a one-person vendor. A demand for an on-site inspection of their home office is theatre.

## Professional indemnity insurance: what it covers, and the gap nobody prices

Professional indemnity insurance for an AI consultant covers claims against the vendor for negligent work, up to a limit per claim and per year. It is worth having and worth asking for the certificate. It is not a recovery plan for your project, and the questionnaire never explains why.

Three things to understand before you treat the insurance line as a tick. First, data breach liability is often sat in a separate cyber policy rather than the professional indemnity cover, so "we are insured" and "we are insured for a breach" are different sentences. Ask which policy responds to which event. Second, almost every SOW you sign will cap the vendor's liability, frequently at the fees paid under the agreement, and that cap sits in front of the insurance limit. The policy limit is not what you can recover if the cap is lower. Third, and this is the real gap: your first-party losses from a build that goes sideways, the rebuild cost, the delayed launch, the internal time, are not an insurable claim against your vendor in any practical sense.

Which means the insurance question is a hygiene check, and your actual protection is structural. It lives in milestone-based payments, in a handover clause that cannot be satisfied with a phone call, and in choosing a [contract shape whose risk you understand](/en/blog/fixed-price-vs-time-materials-ai-build). I would rather give a buyer a stage-gated SOW with working acceptance criteria than a bigger policy limit.

## An incident SLA that doesn't pretend there is a team on call

"Vendor shall acknowledge P1 incidents within 15 minutes, 24x7x365."

I will not sign that, and neither should any honest independent engineer or three-person shop. One person sleeps, takes holidays, and occasionally gets on a plane. A vendor who signs it has either not read it or has no intention of honouring it, and you will find out which at 02:40 on a Sunday.

What is signable, and what I do sign:

- The processor notification obligation under Article 33(2): if I become aware of a personal data breach, you hear about it without undue delay, so your DPO can run the 72-hour clock to the Autoriteit Persoonsgegevens. That duty does not depend on headcount.
- A response window during defined business hours, with the hours written down, plus a best-effort out-of-hours path with no promised time.
- Severity definitions that mean something for an AI feature. A model provider outage, a cost spike, a wrong-but-confident output reaching a customer, and a data exposure are four different pages in the runbook.
- A named escalation on your side who can act without me, which is the part that actually shortens outages. The deliverable that makes this work is a written runbook your own on-call can execute: kill switch, fallback path, how to disable the feature without a deploy. I keep [an incident runbook](/en/blog/ai-incident-response-runbook) as a build deliverable for exactly this reason.
- A stated fallback for vendor unavailability: who else has repository access, and what your team does if I am unreachable for a week.

That package gives you faster real-world recovery than a 15-minute acknowledgement clause from someone who is asleep.

## Three questions that separate a real answer from a practised one

If you only have twenty minutes with the vendor before signature, skip the form and ask these.

**"Name every sub-processor that will see our data, and tell me the retention setting you have with each."** A real answer names the model provider and the specific endpoint, states whether zero-retention or enterprise terms apply, and mentions the region. A rehearsed answer says "we use enterprise-grade providers with industry-standard security".

**"Which of our systems will you have access to on day one, and who removes that access on the last day?"** The answer should be short, specific, and should assign the removal to your team. If the vendor cannot list their own access, they will not notice when it is excessive.

**"What is in your limitation of liability, and what actually happens if the build is late or the feature does not pass acceptance?"** This is the question the security questionnaire never asks, and it is the one where the money is. A vendor who answers it crisply, in terms of milestones and acceptance criteria and what gets handed over regardless, has thought about failure. One who deflects to "we have never had that happen" is telling you they have not.

Vendor due diligence on an AI build is mostly this: find out whether the person answering has shipped the thing before and knows where it breaks, or whether they have shipped the questionnaire before. A longer version of that process is in my write-up on [vendor selection as a process rather than a pitch review](/en/blog/ai-build-vendor-selection-process).

A Full Build with me runs six to twelve weeks, end to end, with one senior engineer who owns the feature and signs the DPA, the handover clause and the incident terms personally. The scope, including what I can and cannot attest to, is on the [services page](/en/services), and if you have a questionnaire open right now you can send me the awkward lines through [contact](/en/contact) and get a straight answer per line before you decide.
