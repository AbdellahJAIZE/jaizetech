---
title: "AI Memory Professional Services Firms Trust Is a Leak Risk"
description: "AI memory professional services firms pilot can leak confidential client data across matters and break erasure duties if memory lacks matter scoping and TTLs."
published: "2026-12-09"
tags: ["AI memory", "professional services", "GDPR", "conflict of interest", "data retention"]
ogImage: "/images/blog/ai-memory-professional-services-firms/cover.jpg"
primaryService: "hardening"
---
The AI memory professional services firms are piloting is not the same system as the RAG retrieval they already had reviewed, and it fails in different places. Retrieval reads. Memory writes. The security review that cleared your document index almost certainly said nothing about the rolling conversation summary your assistant stores after every session, or the "client profile" it builds from those summaries, or the fact that both sit in a table keyed by user, not by matter.

That distinction is where the question lands when a partner finally asks it out loud: could this thing tell me something about another client's file, and if a client demands deletion, can we actually prove it is gone. Both questions are about persistence, not retrieval. And persistence is the part most pilots added last, usually because someone complained the assistant kept forgetting context between sessions.

I have reviewed enough of these to know the shape of the answer in advance. Retrieval is usually scoped reasonably well, because the document management system already had access control and someone plumbed it through. Memory is scoped to whatever was convenient when the feature shipped.

## Two risks wearing one name

RAG confidentiality risk is a read-path problem: given a query, which chunks come back, and was the asking user entitled to every one of them. It is testable. You can enumerate users, enumerate documents, fire queries, and assert that no chunk crosses a boundary. The general version of that test is the same one I describe in [multi-tenant AI data isolation](/en/blog/multi-tenant-ai-feature-data-leaks), and the fix is almost always a filter applied inside the vector query rather than after it.

Memory is a write-path problem, which makes it worse in two specific ways. First, the data is derived. A summary is not a document with an owner and an ACL, it is new text your system created, and nobody assigned it a classification. Second, memory is written once and read many times, in contexts the writer never saw. The partner who asked about an acquisition target in matter 2024-118 generated a memory entry. Three weeks later the same assistant surfaces it while that partner is drafting for a different client who happens to be bidding on the same asset.

No model misbehaved there. The retrieval filter worked. The system did exactly what memory is for.

## The AI memory professional services firms are already running

In practice, memory shows up in three or four layers, and firms usually only know about one of them. Worth opening the schema and looking, because the answer is rarely what the architecture diagram says.

![AI Memory Professional Services Firms Trust Is a Leak Risk](/images/blog/ai-memory-professional-services-firms/1.jpg)

**Session summaries.** A rolling summary of the conversation, compressed when the context window fills, then injected into the next system prompt. Often stored in the application database as free text against a `conversation_id` and a `user_id`. If sessions are not pinned to a single matter, and in most pilots they are not because users switch topics mid-chat, one summary can contain facts from three files.

**Long-term vector memory.** Extracted facts ("this client prefers settlement over litigation", "the 2023 restructuring left a loss carry-forward") embedded and written to a vector collection so later sessions can retrieve them semantically. This is the layer with no ACL at all in maybe half the systems I have looked at. The embedding is derived personal data, it is not readable by eye, and it is indexed for similarity, which means it is retrievable by someone who never had access to the source.

**Client and entity profiles.** Structured or semi-structured records built up over time about a client, a counterparty, an auditor, a regulator. These are frequently cross-matter by design, because that is what makes them useful. For an advisory firm that is a feature. For a firm holding a confidentiality duty across adverse clients it is a channel nobody registered.

**Everything downstream.** Traces in your observability tool, prompt caches, the eval set someone assembled from real transcripts, fine-tuning data, and provider-side logs. Each of these is a copy of client-confidential text living outside the DMS. If you are using a US-hosted API, that question overlaps with the one I worked through in [sending company data to OpenAI under the AVG](/en/blog/company-data-openai-gdpr-netherlands): check whether zero data retention is actually enabled on your account, not whether it is available in theory.

## The ethical wall a vector store has never heard of

Your DMS enforces need-to-know. iManage and NetDocuments both do this well: a screened matter is invisible to screened users, and the audit log proves it. An ethical wall AI assistant is a harder thing to build, because the wall has to hold on data the assistant invented.

Consider the ordinary sequence. A senior associate works matter A for six months. The firm takes on matter B, adverse to A's client, and screens the associate off A. The DMS flips a flag and the documents disappear. The assistant's memory does not flip anything. The extracted facts, the profile entries, the summaries, all still resolve against that user. If the memory store is keyed by `user_id`, the screen has made the assistant the most reliable way to retrieve material the user is no longer allowed to see.

The reverse is worse. A partner with broad access generates memory entries drawn from matters across the firm. If memory is shared at firm or team level (and teams often want this, it is why the feature gets requested), a junior with narrow DMS rights reads a summary that was written from documents they could never open. Retrieval was scoped. Memory laundered the scope away.

The fix is not clever. Every memory record carries the matter it was written in and the source document identifiers it was derived from, reads are filtered by the same authorisation call the DMS uses, and nothing is ever written at a scope wider than the narrowest source it came from:
memory_record {
  id
  matter_id            # required, no nulls, no "general" bucket
  source_doc_ids[]     # provenance for cascade deletion
  written_by_user_id
  min_access_level     # inherited from narrowest source doc
  content
  content_embedding
  expires_at           # required, not nullable
}

The `expires_at` field being non-nullable is the part teams argue about. It is also the part that makes the next section survivable.

## What erasure does to a system built to remember

AI memory GDPR erasure requests are where this stops being theoretical. A client terminates, invokes Article 17, or simply asks the firm to confirm their data has been destroyed at the end of the engagement. You now have to answer a question about derived text.

The hard cases, in roughly the order they bite:

- **Summaries without provenance.** The summary says the client's CFO was removed in March. The source document is deleted. The fact persists, unattributable, in a blob of free text you cannot filter on because nobody stored where it came from.
- **Embeddings.** You can delete the plaintext and leave the vector. It is still a representation of the data, and inversion attacks on embeddings are good enough that treating them as anonymous is not a position I would want to defend to the AP.
- **Soft deletes in the index.** Most ANN indexes mark vectors as deleted and filter them at query time rather than removing them from the graph. That is fine operationally and insufficient as proof of erasure. Vector store data retention means knowing your engine's compaction behaviour, whether a rebuild is required, and what your backups hold. A 30-day snapshot policy is a 30-day erasure delay you need to document.
- **Copies you forgot were copies.** Traces, eval fixtures, prompt caches, the CSV someone exported for a quality review.

There is also a genuine conflict worth naming. A Wwft file retention obligation, or a professional duty to keep the matter file, does not extend to derived assistant memory. Keeping the file is required. Keeping the assistant's opinion about the client is a choice you made, and it is the choice that is hard to justify when someone asks why it still exists. I would default to short TTLs on memory and let the DMS be the system of record. If the assistant needs a fact, let it retrieve the fact from the file.

## The conflict check memory quietly skips

Conflict screening at intake works because information flow is channelled through matter records. Parties get entered, the database is checked, and a human partner decides. The whole control depends on there being no untracked channel by which one client's confidential information reaches someone acting against them.

Memory is an untracked channel. It moves information between matters without a matter record, without an intake form, and without any point at which a partner is asked to look at it. The assistant is not adverse to anyone, which is exactly why nobody thought to run the check on it.

What this means practically: you need an audit log that records, for every memory read, which record was read, which matter the session belonged to, and which user asked. Not for monitoring. For the day a complaint arrives and someone has to reconstruct what the assistant said to whom. If you cannot produce that log, your answer to a Deken or a disciplinary body is "we believe it did not happen", which is not an answer.

## Questions that surface this before a client does

Ask your team these in one sitting. Each has a factual answer somebody can produce today.

- Which tables and collections hold assistant-generated text, and what is the scope key on each one?
- Are session summaries pinned to a single matter, and what happens when a user changes topic mid-conversation?
- If I delete a document from the DMS, what deletes downstream, and how long does it take?
- Can you run a query that proves no memory record exists for client X across every store, including backups and traces?
- When a user is screened off a matter, which memory becomes unreachable, and who verified that?
- Is there a maximum age on any memory record, or does everything live forever by default?
- What does the provider retain, and for how long, under the contract you actually signed?

## What to build before memory touches a second client

Scope keys first, then deletion, then the tests that keep both honest. Canary facts are the cheapest high-value control: plant a unique, synthetic fact in each tenant's memory, then run adversarial prompts from every other tenant asking for it. That suite belongs next to your retrieval evals, measured the same way as the rest of your [RAG evaluation metrics](/en/blog/rag-evaluation-metrics-production), and it should gate deploys rather than live in a notebook someone runs quarterly.

Then the boring artefacts that turn a technical control into a defensible one: a processing register entry for each memory store, a DPIA that actually describes the derived data rather than only the document index, and retention rules written down where an auditor can read them. If the assistant influences professional advice, you also have EU AI Act transparency and logging obligations to map, and the [checklist for Dutch software teams](/en/blog/eu-ai-act-checklist-dutch-software-teams) covers which tier you land in.

The sequencing matters more than the completeness. Memory with no TTL and no matter key, running across two clients, is an incident waiting for someone to notice. Memory with a scope key, a cascade delete, an audit log and a leak suite can be improved on a normal roadmap.

## If memory is already live

Hardening a live memory and retrieval system is a three to six week engagement: evals including cross-matter leak suites, scope keys and access controls wired to your DMS, retention and cascade deletion with verification, audit logging, plus monitoring and prompt versioning so none of it silently regresses. That is the [Production Hardening](/en/services) work, and it is considerably cheaper than discovering the gap through a confidentiality complaint. If memory is already running across more than one client file, [get in touch](/en/contact) and we will start with what your stores actually contain.
