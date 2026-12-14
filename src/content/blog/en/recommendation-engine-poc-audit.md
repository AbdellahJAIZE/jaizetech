---
title: "Why Your Recommendation Engine POC Audit Must Precede Rollout"
description: "A recommendation engine POC audit catches offline NDCG wins that hide exposure bias, cold-start gaps, and feedback loops before a costly rollout."
published: "2026-12-14"
tags: ["recommendation engine", "poc audit", "a/b testing", "machine learning", "e-commerce"]
ogImage: "/images/blog/recommendation-engine-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
NDCG@10 of 0.41 against 0.33 for the existing rules-based carousel, measured on six months of replayed click logs. That is the slide that gets a recommendation engine pilot greenlit, and it is the weakest input into the rollout decision you are about to make. An offline replay tells you that the new model ranks historical clicks higher than the old system did. It does not tell you what happens to revenue per session when the model starts deciding what people see. A recommendation engine POC audit exists to separate those two claims before the rollout budget is committed.

The divergence is structural, not a matter of sloppy evaluation. Offline ranking metrics are computed on a dataset of impressions and clicks that your current recommender produced. The model being scored never had the chance to show anything outside that set, so every item it would have surfaced and that nobody ever saw is counted as a non-click by default. You are asking "does this model agree with history" and reading the answer as "does this model make more money".

I have watched three retail pilots clear an offline bar comfortably and then land flat or negative in their first real A/B test. The reasons repeat, and they are checkable in a week.

## The offline win and the online number it predicts poorly

Start with what NDCG actually measures. It rewards putting relevant items near the top of a ranked list, discounted by position. Relevance, in a replay, means "the user clicked or bought this item in the logged session". So the metric is a measure of agreement with past behaviour under past exposure.

Online lift is a different quantity: incremental revenue, or incremental conversions, or incremental items discovered, attributable to the new policy against a control. The two correlate weakly and the correlation is not stable across verticals. In fashion and grocery, where repeat purchase dominates, a model can win offline by learning to re-rank what the customer already buys every week. That is nearly free offline accuracy and nearly zero incremental revenue, because those items were going into the basket through search anyway.

This is the first thing I check and the easiest to decompose. Split the offline evaluation by whether the clicked item appeared in the user's own history or in the top decile of catalogue popularity. In most pilots, a large share of the NDCG gap between the new model and the baseline sits in exactly those two buckets. If the advantage disappears once you restrict to items the user had never bought and that are not already bestsellers, the model learned recency and popularity, which your old carousel was already doing.

Offline NDCG vs online lift stops being a mystery once you decompose it that way. Nobody does the decomposition, because the headline number already cleared the bar.

## What a recommendation engine POC audit checks that NDCG never shows

An audit week on a recommender is not a model review. I spend a few hours on the model and the rest on four things the replay cannot see: how biased the training logs are, how the system behaves for users and items with no history, what the feedback loop does to catalogue coverage over weeks, and whether the serving path holds up at full catalogue and full traffic rather than at pilot scale.

![Why Your Recommendation Engine POC Audit Must Precede Rollout](/images/blog/recommendation-engine-poc-audit/1.jpg)

Each of those produces a concrete artefact. The exposure-bias diagnosis produces a propensity-corrected re-estimate of the offline lift. The cold-start breakdown produces per-cohort numbers instead of one average. The feedback-loop check produces a simulation of coverage and popularity concentration over a realistic rollout horizon. The latency work produces a p95 and p99 under full-catalogue candidate generation. Together they tell you whether the pilot number survives, and what the online test needs to look like to confirm it.

The pattern will be familiar if you read my [demand forecasting POC audit piece](/en/blog/demand-forecasting-poc-audit): a single historical accuracy metric is a legitimate answer to a question nobody is actually asking at rollout time.

## Your logs train the model on exposure bias you already had

Every click in your training set is conditioned on an impression, and every impression was chosen by the incumbent system. If your current carousel shows eight items and the first two get most of the attention, your logs contain heavy position bias on top of selection bias. Items that were never shown have no clicks, and a model trained on that data learns they are not worth showing.

The practical consequence is circular. The new model is trained on what the old system exposed, evaluated against what the old system exposed, and scored as better because it agrees more precisely with the old system's exposure pattern. You cannot escape this with a cleaner train/test split. It is baked into the data-generating process.

There are two ways out and an audit tells you which is available to you.

The first is inverse propensity weighting. If you logged the probability that your incumbent system assigned to each shown item, you can reweight the offline evaluation to approximate what an unbiased exposure would have produced. Most teams have not logged propensities, because the incumbent was deterministic rules. Deterministic logging means propensity is one for shown items and zero for everything else, and off-policy estimators with zero-propensity support are not estimators, they are extrapolation.

The second is an exploration budget. Allocate a small slice of impressions, something like 2 to 5 percent, to randomized or epsilon-greedy placement, and log the randomization. That slice becomes your unbiased evaluation set from then on. It costs you a little short-term conversion and it is the only way to get an honest offline estimator for the model after this one. I recommend starting it before the rollout, not after, because you will want several weeks of it by the time the next model arrives.

What I report back is usually blunt: with deterministic logging and no exploration slice, the offline number cannot be corrected, and the only valid evidence is an online test. That changes the rollout plan from "ship it" to "ship it to 5 percent with a defined readout".

## Cold start: the users and items the pilot never had to score

A replay evaluates the model on sessions that exist in the log. Sessions from first-time visitors with no history and no identity are either absent or trimmed, and newly listed items with no interactions get filtered out of the candidate set during data prep. The pilot therefore never had to recommend for the two cohorts that matter most commercially.

Pull the cohort split yourself before anyone runs an audit. Group sessions by: logged-in with more than twenty interactions, logged-in with one to twenty, anonymous returning with a cookie history, and genuinely new. In the retail logs I have looked at, the long-tail and new-user cohorts are a large minority of sessions and a smaller share of revenue, but they are where your growth spend lands. If your pilot's NDCG was computed mostly on the heavy-history cohort, the number describes your most loyal customers and nothing else.

Item-side recommendation engine cold start is the sharper risk for merchandising. A collaborative filtering model has no embedding for an SKU listed this morning, so new arrivals are structurally invisible until they accumulate interactions they can only get by being shown. Buyers notice this fast, and it surfaces as "why is the new collection not in any carousel". The fix is a content-based or two-tower fallback keyed on attributes and text, plus a reserved exploration slot that new items always get for their first weeks. That is a design decision, and it should be made before rollout rather than patched in month two.

## A lift can become a rut, and nobody is dashboarding it

Feedback loop bias in a recommender is the slowest failure and the hardest to detect from an A/B readout. The model surfaces items it is confident about, those items collect more interactions, the next training run becomes more confident about them, and catalogue coverage narrows week over week. Click-through rate can rise the whole time. Revenue follows for a while, then flattens as the recommendable catalogue shrinks toward the head.

A two-week A/B test will not catch it, because the loop needs retraining cycles to compound. What catches it is monitoring, defined before launch:

- **Catalogue coverage**: share of distinct SKUs that received at least one impression in the last 7 days, tracked against the pre-rollout baseline.
- **Popularity concentration**: Gini coefficient or top-1% impression share across items, trended weekly.
- **Novelty**: share of recommended items the user has never interacted with.
- **New-item time to first impression**: median days from listing to first recommendation slot.

Those are guardrails, not optimization targets. The point is that a 4 percent conversion lift bought with a 30 percent drop in catalogue coverage is a trade your merchandising and buying teams should make consciously, and most of them find out eighteen months later when supplier reports start arriving.

## Serving latency at full catalogue scale

The pilot scored a few thousand candidates offline with no deadline. Production has to retrieve from the full catalogue, score, apply business rules (stock, regional availability, margin floors, excluded brands, promotional pinning), and return inside the page budget. Above roughly a hundred thousand items you need approximate nearest neighbour retrieval, and ANN index choice, recall at k, index build time and memory footprint all become live decisions.

Three things I measure during the audit week: p95 and p99 latency at realistic concurrency with the real candidate set, cost per thousand recommendation requests including the feature store reads, and behaviour when the model service times out. That last one matters more than it sounds. A recommender without a defined fallback to a cached or rules-based carousel turns a model blip into an empty homepage shelf. Recommendation engine production readiness is largely about that fallback path and how fresh the features behind it actually are, which is the same ground I covered for retrieval systems in [RAG evaluation metrics and ship gates](/en/blog/rag-evaluation-metrics-production).

## What ships in 90 days, and the test that actually proves lift

The output of the week is a punchlist and a plan, and the plan is usually shaped like this. First two weeks: exploration slice live in production logging propensities, cold-start fallback for new items and anonymous sessions, guardrail dashboards built. Weeks three to six: the online test, sized properly, with revenue per session as the primary metric and coverage, latency and new-item exposure as guardrails. Weeks seven to twelve: retraining cadence, drift monitoring and the rollback path, assuming the test reads positive.

On the test itself, the details that decide whether you can trust it: randomize on user, not session, or you will contaminate both arms with the same person. Check sample ratio mismatch on day one before looking at any outcome. Size the test on revenue per session variance rather than click-through variance, which usually means it runs longer than anyone expected. Define the readout date and the decision rule in advance. If you sell on a marketplace or your inventory is finite per item, add a check for interference between arms, because treatment buying out stock changes what control can convert on.

A pilot that cleared an offline bar is good news. It is evidence that a signal exists. It is not evidence that the signal survives being used as a policy, and the four checks above cost a week to run against a rollout that costs a quarter.

If you have a recommendation pilot sitting at exactly that decision point, the [POC Audit](/en/services) is a one-week sprint: I measure the exposure bias in your logs, break out the cold-start cohorts, stress the serving path at full catalogue scale, and hand back a prioritized report plus a 90-day plan with the A/B design written out. [Get in touch](/en/contact) with your pilot results and your logging setup, and I will tell you in the first call whether the offline number is correctable or whether an online test is the only honest evidence you can get.
