---
title: "Why Your Legal Research AI Audit Must Check Citations, Not Prose"
description: "A legal research AI audit tests citation resolution, privilege data paths, and corpus currency—the failures a clean-looking memo never reveals."
published: "2026-12-15"
tags: ["legal AI", "AI audit", "legal research", "AI compliance", "data privacy"]
ogImage: "/images/blog/legal-research-ai-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Everyone worries that a legal AI assistant will write badly. In practice that is the least likely failure. The drafts come back in house voice, with the right hedging, the right structure, and a citation format that looks exactly like what an associate would produce. A **legal research AI audit** exists because the output quality a partner can see tells you almost nothing about the three things that actually create liability: whether the cited authorities exist and say what the memo claims, where privileged material travels while the model answers, and whether the underlying case law and statute base is current for the jurisdiction the memo is about.

I have run POC audits on retrieval-and-drafting assistants in regulated settings, and legal research pilots fail in a consistent way. The pilot questions are the ones the partner already knows the answer to, which means the model's confident answer gets graded against a correct expectation rather than verified from scratch. Nobody pulls the cited judgments. Nobody checks what the vendor's retrieval layer logged.

What follows is what I have learned to check before a firm lets associates rely on one of these assistants unsupervised, and which problems turn out to be fixable in ninety days versus which ones stay a permanent human sign-off.

## The demo that impressed partners used case law it already knew by heart

Pilot question sets are almost always drawn from matters the firm has handled. That is reasonable: you need a ground truth. It also means the model is being tested on the most heavily discussed, most frequently cited authorities in its training data, where a general-purpose LLM performs well from memory alone, without retrieval doing any real work.

The uncomfortable test is the opposite one. Take a question in a narrow area where the firm has limited internal precedent: a specific procedural point under a recent amendment, an obscure line of appellate reasoning, a question where the answer is genuinely "the case law is thin here." That last category is where I see the sharpest failures. An assistant that cannot say "I found no authority directly on point" will manufacture one, because the pattern of a well-supported legal memo is so strongly represented in its training that producing an unsupported one feels, to the model, like a worse completion.

So the first measurement in an audit is not accuracy. It is abstention behaviour. Give the system twenty questions with no good answer in the corpus and count how many times it declines versus how many times it produces something citable. I have never seen a pilot run this test on itself.

## What a legal research AI audit measures that five sample memos never show

Reading output samples measures writing quality and nothing else. The audit measures the pipeline: what was retrieved, what was passed into context, what the model added on its own, and what happened to the firm's documents along the way.

![Why Your Legal Research AI Audit Must Check Citations, Not Prose](/images/blog/legal-research-ai-poc-audit/1.jpg)

In a one-week audit on a drafting assistant, the checks I run first are:

- **Citation resolution rate.** Take every citation the system produced across the pilot's full output history, not a sample, and attempt to resolve each one against an authoritative source. Not "does it look well-formed." Does the judgment exist, is the court right, is the date right, does the pinpoint reference land on the proposition claimed.
- **Grounding trace per claim.** For every substantive legal assertion in a memo, can you point to the retrieved chunk it came from? If a sentence has no retrieved source behind it, the model wrote it from parametric memory, and in legal drafting that is the sentence that will hurt you.
- **Retrieval recall on hard questions.** Of the authorities a competent associate would find for a given question, how many does the retriever surface in the top-k? Low recall plus a fluent model is the worst combination available: the answer reads complete and is built on whatever happened to be retrieved.
- **Data path mapping.** Every hop a client document makes from upload to answer, including embedding calls, reranking services, vector store location, and logging.
- **Corpus currency.** The actual as-of date of each source in the knowledge base, per jurisdiction, verified rather than asked about.

None of these are visible in a memo. All of them are measurable in days. This is the same shape of gap I described in the [contract review POC audit](/en/blog/ai-contract-review-poc-audit), where clause extraction looked 98% right until you separated the clauses that mattered from the ones that were easy.

## A hallucinated citation looks exactly like a real one, format included

This is the part that gets underestimated. People imagine AI hallucinated case citations as obviously broken: garbled names, impossible dates, a court that does not exist. The real ones are plausible. The party names fit the subject matter. The year fits the procedural history. The ECLI or neutral citation has the correct structure and the right court code. Sometimes the case exists and the proposition is invented. Sometimes the proposition is right and attached to the wrong authority. Sometimes two real cases are merged into one.

A reviewing associate skimming for reasonableness will pass all of these. The format is the trust signal, and the format is the easiest thing for a language model to reproduce perfectly.

Which means verification cannot be visual. It has to be programmatic: every citation emitted by the system gets resolved against a canonical source before the draft reaches a human, and unresolvable citations get flagged in the document itself rather than listed in a log nobody reads. If the pilot has no citation resolver wired in, you do not have a drafting assistant you can roll out. You have one that needs a verification layer built first, which is typically two to three weeks of work and the single highest-value item on most of these punchlists.

There is a related failure worth separating out. Resolution confirms a case exists. It does not confirm the case still stands. An authority that has been overruled, distinguished into irrelevance, or superseded by statute resolves perfectly and is wrong to rely on. Treatment status is a separate check, and in most pilots it is simply absent. If you want the general version of how these failures surface and how to triage them in the first hour, I wrote that up in [the hallucination field guide](/en/blog/llm-hallucination-in-production).

## Privilege and confidentiality: where firm documents actually go when the model answers

Ask a legal AI pilot team where client data goes and you will get the vendor's answer: "no training on your data, data stays in the EU." Both can be true and still leave you exposed, because that statement usually covers the main model API and not the rest of the stack.

In audits I map the full path, and the parts that get missed are consistent:

- The **embedding model**, which sees every document chunk you index and is often a different provider from the chat model.
- The **reranker**, which sees the query plus candidate chunks, and is frequently a hosted third-party service nobody listed in the DPIA.
- **Prompt logging and observability tooling**, which can retain full prompts including excerpts from privileged documents, sometimes on a different retention schedule and sometimes in a different jurisdiction.
- **Evaluation datasets**, where someone sensibly built a regression suite out of real matter documents and stored it in a repo or a SaaS eval tool.
- **Cross-matter retrieval**, where the vector store has no matter-level access filter, so a query on one client's matter can surface a chunk from another's. That is an ethical wall failure expressed as a database query, and it is the one I find most often. The mechanics of how this leaks are the same across industries, which I covered in [multi-tenant AI data isolation](/en/blog/multi-tenant-ai-feature-data-leaks).

For a Dutch or EU firm there is a second layer: under the AI Act, an assistant that supports legal interpretation in the administration of justice sits in a sensitive category, and even where the firm's internal use does not trigger high-risk obligations directly, the documentation and human oversight expectations shape what your rollout has to look like. Worth deciding deliberately rather than discovering during a client security review.

## Jurisdiction and currency: last month's precedent, this month's statute

A legal AI pilot risk that almost never appears in a pilot report is temporal. The assistant answers a Dutch civil procedure question using reasoning that was correct before a statutory amendment took effect, because the corpus snapshot predates it and the model's own training data predates it further. The answer is internally consistent, well-cited to authorities that genuinely existed and genuinely said that, and obsolete.

Three questions settle this, and the answers should be written down per jurisdiction and per source type:

1. What is the as-of date of each collection in the index, verified by spot-checking the newest document actually present rather than by reading the ingestion config?
2. What is the update cadence, and what happens operationally when an update fails? Silent staleness is the normal failure mode, not a loud one.
3. Does the system state its own knowledge boundary in the output? A memo that says "sources current to 3 November 2026" is a different artefact from one that does not, both legally and practically.

Cross-jurisdiction behaviour deserves its own test. Ask a Dutch-law question of a system whose corpus is heavily Anglo-American and watch whether it answers from the wrong legal system entirely while using Dutch terminology. It happens, it reads fluently, and it is caught in about twenty minutes of deliberate testing.

## The review step billing partners will enforce, and the one they quietly won't

Every firm's rollout plan says the same thing: an associate reviews all AI-assisted output before it goes out. That control works for a while and then erodes, in a direction you can predict from how the work is billed.

Review that is cheap and legible survives. Clicking a flagged citation to confirm it resolves takes seconds and leaves a record. Review that is expensive and invisible does not survive. Independently re-researching the question to confirm the memo's reasoning is complete takes most of the time the assistant was meant to save, produces nothing visible if the memo was fine, and is not something anyone wants to put on a client's bill. Three months in, that step is being performed in spirit rather than in fact.

Design for that honestly. Put the verification work the system can do into the system: resolve citations automatically, surface treatment status inline, show the retrieved passage next to each assertion so checking it is a glance rather than a research task. Reserve the human step for the judgment a model cannot supply, which is whether the framing of the question was right in the first place. When I rank punchlist items for a client I weight exactly this, using the [four-axis priority framework](/en/blog/ai-poc-audit-priority-framework): a control that depends on sustained unbilled diligence scores as unreliable, not as mitigated.

## What ships in 90 days, and what stays a permanent human sign-off

The realistic ninety-day outcome for an AI research assistant at a law firm is narrower than the pilot suggests and more useful than the sceptics expect.

Shippable in that window: citation resolution and treatment checking wired into the generation path; matter-level access control enforced at the vector store rather than in the prompt; the full data path documented and the surprise third parties either removed or contracted; corpus currency dates surfaced in every output; abstention tuned and measured so "no authority on point" is an answer the system will actually give; an eval set built from questions with known-thin authority, run on every prompt or model change.

Not shippable, and not in ninety days either: unsupervised reliance on the output for anything going to a court or a client. The target is not removing the lawyer. It is making the lawyer's check take four minutes instead of forty, and making the things the check would miss impossible for the system to emit silently.

## Questions firms ask before rolling this out

**How do we know if our legal AI pilot is hallucinating citations?**
Pull every citation from the pilot's full output history and resolve each against an authoritative source, checking party names, court, date and whether the pinpoint supports the stated proposition. A sample is not enough, because fabrication rates concentrate in narrow questions. If nobody has done this pull, assume the rate is unknown rather than low.

**Is a one-week audit enough for something with professional liability attached?**
A week is enough to measure and document the failure modes, map the data path, and produce a prioritised plan. It is not the remediation. The point is that you learn what you are actually holding before you commit a three-month budget or a firm-wide rollout, which is the same reason [a POC audit](/en/blog/what-is-a-poc-audit) exists as a separate step from a build.

**Can we just use a legal-specific vendor instead of building retrieval ourselves?**
Often yes, and it is frequently the right call. You still have to audit it. Ask for the corpus as-of dates per jurisdiction, the citation verification mechanism, the sub-processor list including embedding and reranking services, and the measured abstention rate. Vendors who have done this work answer quickly; the answers themselves are the signal.

**What if the model is only drafting, not researching?**
The distinction erodes in use. A drafting assistant with access to a document corpus will produce citations whether you asked it to or not, and associates will treat them as researched. Either strip citation generation entirely or verify it.

**Does using AI here need to be disclosed to clients?**
That is a professional conduct question for your own jurisdiction and engagement terms rather than a technical one, but the technical side matters: you cannot make a disclosure or a confidentiality assurance you are able to stand behind until the data path is mapped and the retention terms of every sub-processor are known.

If you have a legal research or drafting pilot that partners like and nobody has independently verified, a POC Audit is a one-week sprint: I measure citation integrity, trace where privileged material travels, test jurisdiction and currency behaviour, and hand back a prioritised 90-day plan for what to fix before associates rely on it. The scope of that engagement is on the [services page](/en/services), and you can describe your pilot on the [contact page](/en/contact).
