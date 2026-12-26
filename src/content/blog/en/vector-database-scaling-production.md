---
title: "Vector Database Scaling: What Breaks First, Not Which Store"
description: "Vector database scaling isn't a vendor swap. Learn which layer fails first, why latency degrades before accuracy, and the real signals to migrate."
published: "2026-12-26"
tags: ["vector database scaling", "pgvector", "RAG", "multi-tenant architecture", "database performance"]
ogImage: "/images/blog/vector-database-scaling-production/cover.jpg"
primaryService: "hardening"
---
The question worth asking isn't which vector database you should have picked. It's narrower and more answerable: when the corpus grows from 80,000 chunks to 4 million and the tenant count goes from 3 to 300, what degrades first, and is that thing fixable with a parameter or only with a different storage layout?

Most teams I see at this stage have a RAG feature that ran beautifully on pgvector against a small table and now feels slow and expensive, and the debate inside the team has collapsed into three options: tune the index, put a cache in front, or migrate to a dedicated store. **Vector database scaling** gets discussed as if it were an infrastructure swap. It isn't. The index type, the filtering strategy and the tenant layout are baked into how the data is physically stored, and none of them are config you can flip at 2am during an incident.

What follows is the mental model I use when profiling one of these: which layer actually produces the latency, which failure mode pgvector handles badly by design rather than by misconfiguration, and the decision rule for whether a migration earns the weeks it costs.

## The question isn't which store, it's what breaks first

A vector store does four jobs, and they scale independently. It stores vectors. It builds and maintains an approximate nearest neighbour index over them. It applies metadata filters alongside the similarity search. It keeps tenants apart. Teams benchmark job one and two in the POC, discover both are fine, and ship.

Jobs three and four are the ones that bite, because they only become expensive once the data gets heterogeneous. In dev your filter is `WHERE tenant_id = 1` against a table where tenant 1 is 90% of the rows, which is the easiest possible case for every index on earth. In production the same query shape runs against a table where tenant 1 is 0.3% of the rows, and the index has no idea that the thing you are asking for is rare.

So the first thing to establish is not a vendor shortlist. It's a profile: what fraction of your retrieval requests are filtered, how selective those filters are, how many vectors are in the hot set, whether the index fits in memory, and how often you rewrite embeddings. Five numbers. Without them, any migration decision is a guess dressed as architecture.

## Latency degrades before accuracy, and most dashboards watch the wrong one

Retrieval quality is remarkably stubborn. With a sane HNSW configuration, recall@10 on a 4 million vector corpus is usually close enough to what it was at 80,000 that your eval suite will not flag it. Latency is the thing that moves, and it moves non-linearly, which is exactly the shape that makes it easy to ignore until it isn't ignorable.

![Vector Database Scaling: What Breaks First, Not Which Store](/images/blog/vector-database-scaling-production/1.jpg)

The mechanism is boring. An HNSW index is a graph, and querying it means hopping between nodes. Those hops are random access. While the index and the vectors live in page cache, a hop costs nothing. Once the index outgrows the memory Postgres can actually give it, some fraction of those hops become disk reads, and because the access pattern is random rather than sequential, you don't degrade gracefully. p50 often looks fine for weeks after p95 has doubled, which is precisely why a team can be surprised by its own graphs.

For a 1536-dimension embedding at float32, each vector is about 6 KB before any index overhead. A million of those is 6 GB of raw vector data competing for the same buffer cache as your OLTP workload. That arithmetic alone explains a majority of the "pgvector got slow" reports I have looked at, and it is also why the first fix is usually not a migration: moving retrieval to a read replica, or switching to `halfvec`, or both, buys back real headroom without touching application code.

Before any of that, though, measure where the time goes. I have profiled features where retrieval was 40ms of a 4-second response and the team was planning a six-week store migration. The reranker and the generation call owned the rest. The same discipline I describe in [finding the real bottleneck in LLM latency](/en/blog/llm-latency-audit-production) applies here: instrument the retrieval span separately from embedding the query, separately from reranking, separately from the completion. RAG retrieval latency is a specific number, not a vibe.

## Metadata filtering is where generic SQL extensions lose ground fastest

This is the real architectural difference, and it is worth understanding properly rather than as a benchmark headline.

An approximate index returns the nearest neighbours it can find by walking its graph. A filter says "but only rows matching this predicate". There are two ways to combine them. Filter first, then search the surviving set exactly, which is fast when the predicate is narrow and catastrophic when it isn't. Or search the index, then discard the non-matching results, which is fast when the predicate is broad and returns almost nothing when it's narrow.

Postgres has to pick one of those via the planner, using statistics that know about row counts but nothing about vector neighbourhoods. The classic failure is the second path: HNSW walks `ef_search` candidates, the filter throws away most of them, and you asked for 10 results and got 3. pgvector 0.8 added iterative index scans specifically to address this, and they help, but the way they help is by continuing to scan until enough matching rows are found. That turns a silent recall problem into a visible tail-latency problem. Better, genuinely. Still a cost you pay at query time, and it scales with how unlucky the filter is.

Purpose-built stores attack this in the storage layout instead. Qdrant builds payload indexes and will construct additional graph links so that filtered subgraphs stay connected. Milvus has partition keys. Pinecone has namespaces. The common idea is that the filter is known to the index structure rather than applied on top of it. You cannot replicate that in pgvector by tuning, though you can approximate it for a small number of known predicates with partial indexes, which is an underused option.

Practical test: plot p95 retrieval latency against filter selectivity. If latency rises as the filter gets narrower, filtering is your bottleneck and tuning will only move the cliff, not remove it. If latency tracks corpus size instead, you have a memory problem, and memory problems have cheaper fixes.

## What reindexing actually costs past a few million vectors

In the POC, adding documents is free. You insert rows, the index updates incrementally, nobody notices. That continues to be true for inserts for a long time. What stops being free is the full rebuild.

HNSW builds are memory-bound. If the graph under construction fits in `maintenance_work_mem`, the build is reasonably quick and parallelises across workers. If it doesn't, the build spills and the wall-clock time gets much worse, often by an order of magnitude rather than a percentage. So the cost curve for a rebuild has a knee, and the knee is a function of your RAM rather than your patience.

This matters more than it sounds, because rebuilds are not rare events in a maturing RAG system. You rebuild when you change `m` or `ef_construction`. You rebuild when you switch from float32 to halfvec. And you rebuild the whole thing when you change embedding model, which happens on the provider's schedule rather than yours. I wrote separately about how [embedding model deprecation quietly breaks RAG](/en/blog/embedding-model-deprecation-migration); the storage consequence is that a re-embed is a full backfill plus a full index build, during which you need the old index serving traffic and the new one being written. If your current setup has no room for two copies of the index, you have no zero-downtime path, and that constraint is worth discovering before the deprecation email, not after.

## Multi-tenant isolation changes the index shape, not just the query

Teams usually model tenancy as a column, because that's how the rest of the application does it. For vector search it's a storage decision.

One shared index with a `tenant_id` filter gives you the worst version of the filtering problem above, and it also means a noisy tenant's vectors sit in the same graph as everyone else's. One index per tenant gives clean isolation and predictable latency, but Postgres does not love thousands of partial indexes, and the per-index memory overhead stops being a rounding error. Dedicated stores split the difference with tenant-aware payload indexing, where the engine keeps the per-tenant structure internally without you managing thousands of objects.

The correctness angle matters as much as the performance one. Multi-tenant vector search is a place where a missing predicate does not throw an error, it just returns a plausible chunk from the wrong customer, and it does so with a good similarity score. That's the leak class I covered in [where RAG actually leaks across tenants](/en/blog/multi-tenant-ai-feature-data-leaks), and it belongs in your test suite as explicit cross-tenant retrieval assertions rather than in a code review checklist.

## What a migration re-runs, versus what you can just re-point

The optimistic version of a vector database migration is: write an adapter, backfill, change an environment variable. Some of it really is that. Your chunking strategy, your embedding model, your prompt template and your reranker are all upstream of the store and move across untouched.

What has to be re-done:

- **The index build**, including re-tuning `m`, `ef_construction` and their equivalents. Parameters do not transfer between engines even when the names match.
- **Filter semantics.** Pre-filter and post-filter stores return different result sets for the same query. Your top-k is not stable across the move.
- **Score semantics.** Distance metrics, normalisation and score ranges differ. Any threshold in your code (`if score > 0.78`) is now wrong, and silently so.
- **Tenant isolation tests**, rewritten against the new isolation primitive.
- **Deletion and retention paths.** GDPR deletes, soft deletes, and tombstone behaviour all work differently, and this is the part that gets forgotten until a DPO asks.
- **The eval suite, re-run end to end.** Not as a formality. A store change moves retrieval results, which moves faithfulness, which moves answer quality. If you don't have [retrieval and faithfulness metrics with a ship gate](/en/blog/rag-evaluation-metrics-production), you cannot tell a successful migration from a regression.

Budget three to six weeks for a real one on a production system with live traffic, most of it spent on dual-write, verification and cutover rather than on the adapter.

## Vector database scaling: three signals to move, two to stay

Move when p95 retrieval latency correlates with filter selectivity rather than corpus size, and you have already tried partial indexes. That is a structural mismatch and tuning will not fix it.

Move when the index cannot fit in memory even on a dedicated read replica, and quantisation would cost you recall you can't afford. At that point you want an engine that was designed to serve from disk with mmap and quantised vectors, not one that treats that as an edge case.

Move when you are re-embedding continuously (frequent model changes, per-tenant fine-tuned embeddings, or live document churn at volume) and you need versioned collections with an atomic alias swap. Doing that by hand in Postgres is possible and unpleasant.

Stay when the retrieval span is a small fraction of total response time. Fix the reranker, the chunk count, or the generation call first; a faster store will not show up in your user-facing numbers.

And stay when you are under a few million vectors with coarse filters. At that size, pgvector production performance is usually recoverable with a dedicated replica, `halfvec`, a properly sized `maintenance_work_mem`, a tuned `ef_search`, and partial indexes on your two or three real predicates. That work is days, not weeks, and it leaves the migration available later with better information. Most of the "pgvector stopped being enough" cases I profile turn out to be one of the other failures described in [why RAG breaks in prod](/en/blog/rag-breaks-in-production) wearing a storage costume.

Profiling which of those five situations you are actually in is the first week of a Production Hardening engagement: instrumenting the retrieval path, measuring latency against filter selectivity and index residency, then either tuning the existing store or scoping the migration properly, across three to six weeks of evals, monitoring and a hardened cutover. If you are staring at this decision with a growing corpus and no profile, the [services page](/en/services) covers the scope and you can describe your setup via [contact](/en/contact).
