---
title: "Embedding Model Deprecation: Why It Silently Breaks RAG"
description: "Embedding model deprecation can degrade retrieval without errors. Learn why shadow indexes, eval diffs, and staged cutovers are non-negotiable."
published: "2026-12-09"
tags: ["embedding model deprecation", "RAG", "vector search", "retrieval evaluation", "AI infrastructure"]
ogImage: "/images/blog/embedding-model-deprecation-migration/cover.jpg"
primaryService: "hardening"
---
Your embedding provider sends a deprecation email with a date on it, maybe nine months out, and a migration note saying the replacement model scores better on every retrieval benchmark and happens to have the same number of dimensions. That reads like a one-line config change. Embedding model deprecation is the one RAG change I know of that can degrade retrieval quality without breaking a single request, because nothing in a normal stack validates that the query vector and the stored vectors came from the same model.

A migration that actually holds has three moving parts: a shadow index, a retrieval eval diff, and a staged cutover. The reason it needs all three is geometric rather than operational, so that is where to start.

## Your vector store doesn't know an embedding model deprecation happened

The vector store will happily accept the new vectors. pgvector checks that the array has the right length. Pinecone, Qdrant and Weaviate check the same thing. None of them know or care which model produced the floats, so a mixed index returns results, returns them fast, and returns them with confident-looking similarity scores that no longer mean what your code thinks they mean.

There is no type system here. A 1536-float array from one provider and a 1536-float array from another are the same object as far as your schema is concerned, and almost nobody stores the producing model as metadata on the row. That single missing field is why these migrations turn into archaeology later, and it is also why the failure mode is silence instead of a stack trace.

## Same dimensions, different space

Two embedding models with 1536 dimensions do not share a coordinate system. Each model learned its own arrangement of meaning during training, and the axes of that arrangement are an artefact of that specific training run. Dimension 412 in model A encodes nothing related to dimension 412 in model B. Matching output size is a storage coincidence, not compatibility.

![Embedding Model Deprecation: Why It Silently Breaks RAG](/images/blog/embedding-model-deprecation-migration/1.jpg)

So cosine similarity between an old-model document vector and a new-model query vector is not a weak signal or a noisy signal. It is a meaningless one. In practice it does not look meaningless, which is the whole problem: the dot product still produces a number between -1 and 1, the index still ranks by it, and the top-k still comes back with ten chunks. They are just closer to arbitrary than to relevant. A user asks about parental leave accrual and gets the chunk about expense policy, phrased confidently by the LLM on top.

Partial re-embedding is worse than a hard failure, because it produces partial damage. Backfill 70% of your corpus, leave 30% on the old model, and retrieval now systematically favours whichever subset shares the query's model. Documents in the stale 30% become effectively invisible. No error rate moves, p95 latency is fine, and the support tickets about "it used to find that document" arrive three weeks later, well past the point where anyone connects them to the backfill job.

### The thresholds in your code stop meaning anything

Most production RAG has numbers hardcoded somewhere in the retrieval path. A minimum similarity of 0.78 below which you suppress the chunk. A fallback to "I don't have that information" when nothing clears 0.72. A reranker that only sees candidates above some floor. Possibly a cache key, a dedup threshold, or a clustering step that groups near-identical chunks.

Those constants were tuned against the score distribution of one specific model, and different models produce different distributions. Some sit in a narrow band where almost everything scores between 0.7 and 0.9, so a 0.78 cutoff is a real discriminator. Others spread scores far wider, and the same 0.78 either passes everything or passes nothing. I have seen a swap where the new model's distribution was tighter and the existing floor silently started suppressing correct chunks, which turned a retrieval change into a visible rise in "I cannot find that" answers. The model was better. The constant was now wrong.

So before anything else, grep the retrieval path for float literals and write down what each one was supposed to accomplish. If nobody can say why it is 0.78, that is the first thing the migration has to re-derive rather than carry over.

## Build the shadow index before you touch production

The only version of this that I let teams run is a second index, fully populated with the new model, living beside the production one. Separate collection, separate table, separate namespace, whatever your store calls it. Production keeps serving from the old index the entire time.

A shadow index gives you three things an in-place backfill cannot. You can run the backfill at whatever pace your rate limits allow without any window where the index is mixed. You can query both indexes with the same input and compare, which is the only way to quantify what changed. And if the new model turns out worse on your corpus, which does happen for domain-specific text, rollback is deleting a collection instead of re-embedding everything back.

Build it from the source documents, not from the old index. Re-run the ingestion pipeline end to end, because the new model may have a different maximum input length, and if your chunker was sized against the old limit the chunk boundaries themselves change. This is also the moment to check whether the new model supports dimension truncation, since storing 1536 of 3072 dimensions versus all 3072 is a decision with real storage and recall consequences, and it is much cheaper to make now than after the index is live.

## The eval diff that tells you whether retrieval held

Average similarity scores across the two indexes tell you nothing useful, because the distributions are not comparable. What you need is a labelled set of queries with known correct chunks, run against both indexes, scored the same way.

Three measurements settle it. Recall at k, meaning how often the correct chunk appears in the top k for each index. Rank shift for the queries where both indexes find the right chunk, because moving from position 2 to position 8 matters when you only pass five chunks to the model. And the set of queries where old found it and new did not, which is the actual regression list and usually the most informative output of the whole exercise. If you already have the eval harness I described in [RAG evaluation metrics that work in production](/en/blog/rag-evaluation-metrics-production), this is one extra run against a different index.

Two hundred labelled queries is enough to catch a retrieval eval regression that matters. You do not need thousands and you do not need a perfect sample, but you do need the queries to come from real traffic rather than from someone imagining what users ask. Pull them from logs, label the correct chunk by hand, and accept that this is an afternoon of unglamorous work. Teams skip it and then have no way to answer the one question the deadline forces: did retrieval get better or worse.

## What re-embedding a few million chunks actually costs

The API bill is usually the least interesting number. Take a corpus of three million chunks averaging 400 tokens, so roughly 1.2 billion tokens. At a published rate of $0.02 per million tokens that is about $24 of embedding calls. At $0.13 per million it is around $156. Either way it is not the line item that decides anything.

Wall clock is. If your account's embedding rate limit is one million tokens per minute, 1.2 billion tokens needs 1,200 minutes of pure throughput, so about 20 hours with perfect batch packing and zero retries. Real runs get neither. Batches fail, documents need re-fetching, and someone discovers at hour six that 40,000 PDFs re-extract differently than they did eighteen months ago. Plan two to three days of elapsed time for a corpus that size, and build the job so it resumes from a checkpoint rather than restarting.

Then there is the index itself. New vectors mean a new HNSW or IVF structure, and building that is CPU and memory work on your database rather than on the provider's side. Running both indexes concurrently roughly doubles vector storage for the duration. On a managed vector store that can be the largest real cost in the whole vector store migration, and it is worth checking the number before the shadow index surprises your finance team.

## Dual-write, compare, retire

Once the shadow index exists and the eval diff looks acceptable, the shadow index cutover is a traffic problem rather than a data problem. Dual-write first: every new or updated document gets embedded into both indexes, so the shadow stops drifting from reality while you evaluate. Then route a small share of live queries to the new index, log both result sets for the same query, and have a human read a sample of the disagreements. The same canary discipline I use for generation models applies here, and [why an LLM model migration is never just a config change](/en/blog/llm-model-migration-canary-test) covers the traffic-splitting mechanics in more detail.

Keep the old index alive for at least two weeks past full cutover. Retrieval regressions surface through user behaviour rather than through alerts, and two weeks is roughly how long it takes for the long tail of rare queries to exercise the parts of your corpus that your eval set does not cover.

One documentation step pays for itself every time. Store the embedding model name and version as metadata on every vector, or at minimum stamp it on the collection. When the next notice arrives, possibly after the person who ran this migration has left, that field is the difference between a planned project and a forensics exercise. It belongs on the same list of vector store assets I argue should be written into any build contract in [who owns the model at handover](/en/blog/ai-feature-build-ip-ownership).

## The week the notice lands

Before you accept the provider's date as your date, five things are worth checking:

- **Find every embedding call site.** Ingestion, query path, any reranking or dedup step, and the offline scripts nobody has run since launch. Teams routinely find a fourth one.
- **Count the corpus in tokens, not documents.** That number drives both the cost estimate and the rate-limit math, and nothing else in the plan is credible without it.
- **List the hardcoded thresholds** and write down the intent behind each.
- **Confirm the source documents are still retrievable.** Re-embedding RAG content needs the original text. If your pipeline discarded source files after ingestion, that is a much bigger problem than the deprecation, and better discovered now.
- **Check the new model's dimension count and max input length** against your current schema and chunker.

The deadline is usually generous enough that none of this needs to be rushed. What goes wrong is that the work gets scheduled against the deadline instead of against the eval, so the swap happens in the final week with no baseline to compare against and no way to tell whether anything broke.

## Questions I get asked about this

### Can I keep old and new embeddings in the same index if I filter by model?

Technically yes, if your store supports metadata filtering and you partition every query. In practice it doubles your query path, and you still need a rule for which partition answers which question. Treating the two as separate indexes and cutting over once is simpler.

### The new model has identical dimensions. Do I really have to re-embed everything?

Yes. Dimension count describes the shape of the output, not the space it lives in. Query vectors from the new model are not comparable to document vectors from the old one, regardless of matching size.

### Does a reranker protect me from this?

Only partially, and only if the reranker is a separate cross-encoder that scores query and text together rather than comparing embeddings. A reranker can reorder a bad candidate set, but it cannot retrieve a chunk that first-stage search never returned. Broken recall stays broken.

### Would self-hosting an open embedding model avoid deprecations entirely?

It removes the vendor's schedule, which is a real benefit if you have the inference capacity to serve it. You still own the upgrade decision eventually, because better open models ship too, and you take on the GPU cost and the ops work. It changes who sets the timeline rather than removing the migration.

If a deadline is now in your calendar and your RAG system has no eval set, no shadow index pattern and no record of which model wrote the vectors currently in production, that is squarely what a Production Hardening engagement covers: three to six weeks to build the retrieval eval harness, run the shadow index and eval diff, and execute a staged cutover with monitoring that would actually catch a regression. The [services page](/en/services) describes the scope, and you can describe your corpus size and deadline through [contact](/en/contact) if you want a view on whether the date is realistic.
