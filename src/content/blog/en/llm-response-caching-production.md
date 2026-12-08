---
title: "LLM Response Caching in Production: Why Hit Rate Lies"
description: "LLM response caching production rollouts often show high hit rates but flat bills. Here's the trace-key-TTL workflow to find the real savings and bugs."
published: "2026-12-08"
tags: ["LLM caching", "AI engineering", "production AI", "cost optimization", "multi-tenant AI"]
ogImage: "/images/blog/llm-response-caching-production/cover.jpg"
primaryService: "hardening"
---
A hit rate of 61% with a bill that dropped 4% is the most common result I see from LLM response caching production rollouts. The dashboard says the cache is working. Finance says it isn't. Both are right, because hit rate measures how often you avoided a model call, not how much money those avoided calls were worth, and the cheap repeated calls are almost always the ones that repeat.

The second result is worse and takes longer to find. Two users ask questions that are close enough in embedding space to collide, and the second one gets an answer written for the first. Nobody files a ticket, because a confident wrong answer looks exactly like a confident right answer. I have found caches that had been serving responses scoped to the wrong tenant for weeks, discovered only because one customer noticed a project name that was not theirs.

So here is the workflow I use when a team tells me caching is in and the savings are missing: trace the request path, classify the match strategy, treat TTL as correctness, check the key, then instrument the one number nobody has.

## Trace where the cache actually sits in the request path

Before arguing about match strategies, find the layer. In most stacks there are four candidate positions, and they cache completely different things.

- **Provider-side prompt caching.** OpenAI, Anthropic and Google all discount repeated input prefixes. This is not your cache. It applies automatically or with a cache marker, it only helps the input side, and it expires in minutes. It is also the single highest-leverage change for long system prompts, because you pay for the prefix once instead of on every turn.
- **Your own response cache in front of the model call.** Key in, full completion out. This is what most people mean by caching and where both failure modes live.
- **The retrieval cache in a RAG pipeline.** Caching embedding lookups and retrieved chunks, not the generated answer. Usually the safest win and almost always skipped, because it is less exciting than caching the answer.
- **The HTTP or CDN layer.** Fine for static assets, and a trap for anything personalised. If a logged-in user's answer reaches a shared edge cache, you have built a data leak, not a cost optimisation.

Write down which of these you have. I ask teams to sketch it and about half discover they have two caches at different layers, added by different people, with different TTLs, and no single place to invalidate either. That is the state where a cache invalidation AI feature bug becomes impossible to reason about: you fix the stale answer in Redis, the edge serves it anyway for another hour, and the engineer who shipped the fix concludes the cache is haunted.

The position also decides what you can measure. A cache inside your application code can log the key, the match type, the age of the entry and the tenant. A cache at the edge gives you a hit header and nothing else. If you want to debug correctness later, keep the cache where your [observability stack](/en/blog/llm-observability-production-monitoring) can see it.

## Exact match and semantic caching hide different lies

An exact-match cache keys on a hash of the full prompt, usually normalised for whitespace and casing. Its false positive rate is close to zero, which is why it is a reasonable first build. Its problem is coverage: natural language input almost never repeats byte for byte. Real traffic gives you hit rates in the low single digits on open-ended questions, and much higher on anything templated, which brings us to the economics.

![LLM Response Caching in Production: Why Hit Rate Lies](/images/blog/llm-response-caching-production/1.jpg)

The calls that hit an exact-match cache are the boring ones. Classification. Tag extraction. The same 12 FAQ questions phrased identically because they come from buttons in your UI. Those calls were already short, already running on your cheapest model, and already a small slice of spend. Meanwhile the 8,000-token RAG answer with a 40-document context, the one that actually drives the bill, is unique every time because the user wrote their own sentence. Hit rate climbs, spend barely moves. If you have not already split your spend by request type, the [cost attribution](/en/blog/llm-cost-attribution-per-customer) work is a prerequisite rather than a nice-to-have, because without it you cannot tell which cached call was worth caching.

Semantic caching LLM responses is the usual next step: embed the incoming query, search for a prior query above some cosine similarity threshold, return that answer. Coverage goes up immediately. So does the false positive rate, and the false positives are not random. They cluster exactly where the stakes are highest, because the distinguishing token is often tiny and semantically light:

- "Can I cancel my annual plan?" versus "Can I cancel my annual plan after 14 days?"
- "What is the notice period for a contractor?" versus "What is the notice period for an employee?"
- "Show me Q3 revenue" versus "Show me Q3 revenue excluding intercompany"
- Anything containing a negation. Embeddings are famously weak at "not".

Pick a threshold and you are choosing a tradeoff you cannot see. At 0.95 you catch paraphrases and still collide on numeric qualifiers. At 0.85 you will serve the wrong answer to a materially different question several times a day. There is no safe global number, which is why I treat threshold selection as an eval problem: build a set of query pairs from your real logs, label each pair same-answer or different-answer, and measure the false positive rate of your threshold against that set. If you already run [continuous evals](/en/blog/llm-evaluation-production-continuous-eval), this is twenty labelled pairs away from being a ship gate.

Two mitigations earn their keep. First, never cache semantically across intents that write or commit anything. Second, make the cache return its source query to the application, so you can log what matched and, where the product allows it, show the user what question was actually answered.

## TTL is a correctness decision, not a performance knob

The TTL I see most often is 3600 seconds, and the reason it is 3600 is that it was the number in the example in the docs. That is not a policy. The correct TTL is a function of how fast the underlying data behind the answer changes, and different answers in the same product have wildly different clocks.

A question answered purely from a static policy PDF can be cached for a week. A question answered from a pricing table that marketing edits in a CMS can be cached until the next CMS publish, which means the right mechanism is not a TTL at all but an invalidation event. A question answered from live inventory or a user's own account state should not be cached longer than the staleness the business will tolerate, and that number comes from the business, not from engineering.

The practical move is to tag each cached entry with the data sources that produced it, then invalidate by tag when a source changes. In a RAG system that means the document IDs that were retrieved. When a document is reindexed, drop every cached answer that cited it. This is more work than a TTL and it is the difference between a stale LLM response being a bounded risk and being a permanent possibility.

One more thing that bites: cache the model and prompt version in the key. A prompt revision that fixes a tone problem does nothing if 60% of traffic is still being served answers generated by the prior prompt. Same for a model upgrade. If you are mid-[migration](/en/blog/llm-model-migration-canary-test), the cache will happily hide your canary from the very users you are testing on.

## The tenant goes in the key before the model does

In a multi-tenant product, the cache key starts with the tenant ID. Not the user ID, not the session, the tenant, and then whatever scoping your authorisation model uses below that. This sounds obvious written down and it is one of the most frequent findings I report.

The failure is structural rather than careless. Someone builds the cache as a thin wrapper around the model client, because that is the clean place for it. At that layer the prompt is already assembled and the tenant context has been flattened into a string of retrieved text. Hash the prompt and you are fine by accident. Hash a normalised version of the user's question, which is what semantic caching forces you to do, and the tenant boundary vanishes.

The rule I apply: the cache lookup must happen inside the authorisation boundary, with tenant and role as explicit key components, never derived from the prompt body. If a user's permissions can change what the answer should contain, permissions belong in the key too. I wrote up where this goes wrong in retrieval in the post on [multi-tenant data isolation](/en/blog/multi-tenant-ai-feature-data-leaks). The cache is the same bug one layer later, and harder to spot because the retrieval code looks correct in isolation.

Test it the blunt way. Two tenants, identical question, assert different answers. Put it in CI. It takes ten minutes to write and it is the only test that would have caught every tenant-key incident I have seen.

## Track stale-serve rate, not hit rate

Cache hit rate monitoring tells you the cache is being used. It tells you nothing about whether it was right to use it. The number I want on the dashboard is the stale-serve rate: the share of cache hits that returned an answer materially different from what a fresh model call would have produced.

You measure it by shadow sampling. Take 1% to 5% of cache hits, serve the cached answer to the user as normal, and in the background run the live call anyway. Compare the two with a judge or a similarity check and record the divergence. The sampled calls cost real money, which is the objection I always get, and at 2% of hits it is a rounding error against the savings the cache is producing. If the cache is not producing enough savings to fund 2% shadow traffic, you have learned something more important.

Three numbers then drive decisions instead of one:

- **Cost per request, split by cached and uncached**, so you see whether the hits are landing on expensive traffic or only on the cheap tail.
- **Stale-serve rate, split by match type.** Exact match should be near zero. If it is not, your TTL or your invalidation is wrong. Semantic match tells you whether your threshold holds.
- **Age at serve, p50 and p99.** The p99 is where you find the entry that has been answering a question for nine days because an invalidation path quietly stopped firing.

Alert on the stale-serve rate, not on the hit rate. A hit rate that drops is a cost problem you will notice next month. A stale-serve rate that climbs is a correctness problem your customers are noticing today.

## The LLM response caching production rollout order I actually use

Order matters here because the cheap steps also happen to be the safe ones.

1. Turn on provider prompt caching for your system prompt and any fixed context. No correctness risk, immediate input-token effect, roughly an afternoon of work.
2. Cache embeddings and retrieval results, keyed by query hash plus index version. Cuts latency and embedding spend without touching the generated answer.
3. Measure what your spend is actually made of before caching any completions. If the top 10% of requests by cost are all unique long-context answers, a response cache is the wrong fix and the [real cost drivers](/en/blog/llm-cost-spike-production) are elsewhere.
4. Add exact-match response caching with tenant, role, model and prompt version in the key, plus source tags for invalidation. Ship the two-tenant test alongside it.
5. Only then consider semantic matching, and only with a labelled pair set and a stale-serve metric already running.

Most teams do step 5 first, because it is the step that moves the hit rate. It is also the only step that can serve the wrong customer's answer. The order above gets you most of the saving before you take on any of that risk. If you want the fuller picture of where the money goes in a production LLM feature, I broke the components down in [what it really costs to run one in 2026](/en/blog/cost-of-production-llm-2026).

Caching is one of the cheapest levers in a production LLM feature and one of the easiest to get quietly wrong, which is why it keeps showing up as a finding rather than a fix. A Production Hardening engagement runs three to six weeks and is where this gets settled properly: tenant-scoped keys, a TTL and invalidation policy tied to how fast your data actually changes, eval-backed thresholds if you want semantic matching, and stale-serve rate on the dashboard next to cost. The scope is on the [services page](/en/services), and if your hit rate is up while your bill is flat, [send me the numbers](/en/contact).
