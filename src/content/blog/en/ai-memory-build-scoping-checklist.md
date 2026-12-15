---
title: "AI Memory Build Scope: Access Control, Not Retrieval Quality"
description: "Getting the ai memory build scope right means defining clearance, isolation and audit trails first—before picking an embedding model or writing a prompt."
published: "2026-12-15"
tags: ["AI memory", "access control", "professional services", "data privacy", "AI scoping"]
ogImage: "/images/blog/ai-memory-build-scoping-checklist/cover.jpg"
primaryService: "ai-features"
---
The request usually arrives as a single line in a feature list: "the assistant should remember what we did for this client last year." Everyone in the room reads that as a model capability, something you solve with a longer context window, a vector store and a retrieval step. That reading is what makes these projects expensive later. The ai memory build scope that actually matters at a law, accounting or consulting firm is not retrieval quality. It is who can see which memory, under what clearance, for how long, and what you can prove about it afterwards.

I have built and audited enough of these to know where the rework lands. It lands in the data model. A memory layer that was scoped as "RAG over our engagement history" and then has to be retrofitted with per-matter isolation, clearance levels, retention windows and an audit trail is close to a rebuild, because every one of those constraints touches the ingestion path, the index schema, the retrieval filter and the logging. None of them are prompt-level problems.

So before you approve a budget or write a prompt, here is the checklist I work through in a scoping week with a professional services firm, in the order the decisions actually depend on each other.

## The thing you are scoping is an access-control system with a chat interface

A conventional assistant is stateless and therefore mostly harmless. Each question stands alone, the model sees only what the current user pasted or what the current retrieval returned, and the blast radius of a bad answer is one conversation. Add memory and you have built a system that accumulates privileged material from many separate engagements into one searchable surface, then exposes it through a natural-language interface that is extremely good at summarising across boundaries.

That changes what you are procuring. The expensive engineering is in the gate, not the generation. Concretely:

- **Ingestion** has to tag every stored fact with client, matter, source document, clearance and date at write time. You cannot infer those later.
- **Retrieval** has to filter on those tags in the query itself, not post-filter the results.
- **Generation** has to be fed only what survived the filter, with no "helpful" fallback to the general index when the scoped search comes back empty.
- **Logging** has to record which memories were retrieved per answer, not just the prompt and the response.

My post on [how AI memory leaks in professional services firms](/en/blog/ai-memory-professional-services-firms) covers what goes wrong once a system like this is already live. This one is upstream of that: the decisions that stop those failure modes from being possible.

## Draw the walls before you pick the embedding model

Every firm I work with already has information barriers. They exist in the practice management system, in matter numbering, in who gets added to which folder, and in the conflict-check process that runs before an engagement is accepted. Those barriers are usually enforced by convention and by file permissions, which is enough when a human has to go looking for something and weak when a retrieval layer goes looking on their behalf.

![AI Memory Build Scope: Access Control, Not Retrieval Quality](/images/blog/ai-memory-build-scoping-checklist/1.jpg)

So the first artefact of a scoping week is not an architecture diagram. It is a written access matrix. Who can see what, expressed as rules a query planner can execute:

- Can a partner in corporate see memory from a litigation matter for the same client? In most firms the honest answer is "only the parts that were already shared", and nobody has written down which parts those are.
- Can an associate see memory from a matter they were staffed on after they rolled off it?
- What happens to memory from a matter that is now subject to an ethical screen because the firm took the other side?
- Can the assistant surface a fact from Client A's engagement when answering a question about Client B, even in anonymised or aggregated form? For benchmarking questions this is tempting and it is exactly where client data isolation in AI systems fails.

Write the answers as rules with named roles, not as principles. "Need to know" is not implementable. "A user can retrieve memory for matter M if they are on the matter team for M, M is not screened against their current matters, and the memory's clearance level is at or below their role" is implementable.

## Per-client isolation is a schema decision, not a prompt instruction

I still see designs where isolation is a sentence in the system prompt: "only use information relevant to the client being discussed." That holds until someone asks a question phrased across clients, until the retrieval step returns a chunk whose metadata header got stripped during chunking, or until the model paraphrases a neighbouring document because it looked topically relevant.

Isolation that survives contact with real users is enforced at the query, before the model ever sees a candidate:
retrieve(
  query_embedding,
  filter = {
    tenant_id:   user.firm_id,
    client_id:   session.client_id,
    matter_id:   IN user.permitted_matters(session.client_id),
    clearance:   <= user.clearance,
    screened:    false,
    deleted_at:  NULL
  },
  top_k = 20
)

Three things in that snippet are the whole argument. The filter is part of the vector search, so excluded material is never scored and never ranked. `permitted_matters` is resolved from the authorisation system per request, not cached in the session, because staffing and screens change mid-engagement. And there is no code path where an empty result set falls back to an unfiltered search. An empty answer is a correct answer.

Where this breaks in practice is covered in detail in my write-up on [where multi-tenant RAG actually leaks](/en/blog/multi-tenant-ai-feature-data-leaks). For scoping purposes, the point is that these are backend and infrastructure decisions with a real engineering cost, and they belong in the quote.

## What an AI memory build scope costs you in week one

A scoping week on this kind of build is mostly interviews and inventory, and it produces four things worth paying for: the access matrix above, a data inventory of what would be ingested and in what state it currently is, a draft schema for memory objects with their metadata, and a list of decisions the firm has to make before engineering starts.

The data inventory is the part firms underestimate. Engagement letters, matter notes, time entries, email threads, document management folders and the practice management system all hold fragments of what the partner means by "remember". They have different retention rules, different owners and wildly different cleanliness. My [data readiness checklist](/en/blog/ai-feature-data-readiness-checklist) is the version of this I run for any build, and for professional services the specific blocker is almost always matter metadata: documents that sit in the right folder but carry no machine-readable matter identifier.

Expect the scoping week to surface at least one decision that has to go to the managing partner or the compliance officer rather than IT. Whether anonymised cross-client memory may be used for internal benchmarking is the usual candidate. That decision gates the schema, so it is worth putting it on the table in week one rather than week five.

## The retention and erasure question nobody puts in the SOW

Under the AVG a client can ask you to erase their personal data, and a derived memory store counts. Partners assume this means deleting rows. It means deleting rows, re-indexing the vector store, purging the embeddings that encode the erased text, clearing any cached summaries built from it, handling the conversation logs that quoted it, and being able to show that all of that happened.

So the scoping questions are:

- What is the retention period for memory derived from a closed matter, and does it match the firm's existing retention policy for the underlying file? Mismatches here are the most common finding I write up.
- Are memories soft-deleted or hard-deleted, and does the retrieval filter respect soft deletes on every path including any analytics or evaluation harness?
- Can you delete at the granularity a request will actually arrive at: one person within one matter, not just the whole matter?
- What happens to derived artefacts? A summary generated six months ago that mentions an erased fact is still a copy of that fact.

Decide the deletion granularity before the first embedding is written. Retrofitting per-person deletion into a store that only tracks matter identifiers means reprocessing the corpus.

## The audit trail someone's general counsel will ask for

At some point a client's in-house counsel, an insurer, or the firm's own compliance officer will ask a version of this question: show me every time the assistant used information from our matters, and who asked. If the answer is "we log prompts and responses", you have a gap. Prompt text does not tell you which memories were retrieved, which ones were filtered out, or whose clearance applied.

What needs to be in the log, per answer: user, timestamp, client and matter context, the identifiers of every memory object retrieved, the filter that was applied, the model and prompt version, and the response. Keep retrieval logs for a period you have actually agreed with compliance, and keep them somewhere with a different access model than the memory store itself. I wrote more on what survives a security review in [the AI audit trail post](/en/blog/ai-audit-trail-production-logging); the professional services wrinkle is that your log is itself privileged material and needs its own walls.

One more scoping item that is specific to this sector: decide whether the assistant participates in conflict checks or stays out of them entirely. An AI memory layer that can see across clients is technically well-placed to flag a potential conflict, and it is also the fastest way to create one if it surfaces the wrong name to the wrong person. My default recommendation is that the memory system reports to the conflict-check process rather than answering conflict questions in chat.

## Decide these in week one, leave these to real usage

Week one decisions, because the schema depends on them: the access matrix, the metadata every memory object carries, deletion granularity, retention periods, what goes in the retrieval log, and whether cross-client aggregation is permitted at all.

Decisions that can wait, because usage will tell you more than a workshop will: which memories get written automatically versus confirmed by a user, how aggressively to summarise older material, what the ranking should favour when a matter has hundreds of memories, and whether a given practice group needs its own retrieval tuning. Guessing these up front produces a spec you will rewrite in month two anyway. If you want the full layer-by-layer view of what a build of this shape contains, [the seven layers of a full AI feature build](/en/blog/full-ai-feature-build-scope-cost) sets out what most quotes leave out.

## Questions that come up before the SOW is signed

**Can we start with a pilot in one practice group and add isolation later?**
You can start in one practice group, which is a good idea. Adding isolation later is the expensive version, because the access model determines the ingestion schema. Build the walls for one group, then widen.

**Does an AI assistant for a law firm in the Netherlands fall under the EU AI Act?**
An internal knowledge assistant is not high-risk under the AI Act on its own, but the transparency and documentation obligations still apply, and your AVG duties as controller do all the work here regardless. Treat the AI Act assessment as a scoping task, not an afterthought.

**Can we use a commercial assistant product instead of building this?**
Sometimes. The question to put to any vendor is whether retrieval filters on your matter-level permissions at query time, resolved per request from your own authorisation system. If the answer is a system prompt or a per-workspace separation, it will not map onto how a firm actually partitions matters.

**How long before the firm sees something usable?**
A scoping week, then a first working slice against one practice group's real data within a few weeks after that. The slice that matters early is not the chat quality. It is a retrieval path that provably returns nothing when it should return nothing.

If you are at the point of scoping an AI memory layer and want it owned end-to-end, that is a Full Build: six to twelve weeks covering the backend, access model, infrastructure, deploy and a clean handover, with the isolation and audit layer built in rather than bolted on. The [services page](/en/services) sets out what that includes, and you can bring me the access matrix problem directly via [contact](/en/contact).
