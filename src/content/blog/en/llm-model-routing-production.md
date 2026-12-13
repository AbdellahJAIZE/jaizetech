---
title: "LLM Model Routing in Production: Stop Flying Blind on Tier Choice"
description: "LLM model routing production systems cut costs but erase visibility. Here's how to log decisions, measure tier correctness, and ship routing policy safely."
published: "2026-12-13"
tags: ["LLM model routing", "AI observability", "LLM cost optimization", "production AI", "model evaluation"]
ogImage: "/images/blog/llm-model-routing-production/cover.jpg"
primaryService: "hardening"
---
When the next quality complaint lands, can you say which model answered that user? Not which model your config prefers for that route, but which one actually produced the response they are unhappy about, and what signal made the router pick it.

In nearly every LLM model routing production setup I have reviewed, the response is stored, the token counts are stored, and the decision itself is thrown away. So the answer is no. The router works, the bill dropped by a third, and a few weeks later the support queue fills with "it used to be better," and nobody can prove whether the cheap model regressed or whether the router dropped a hard request into the cheap lane.

That missing field is the whole problem. A router is a classifier someone wrote in an afternoon, sitting in front of the most quality-sensitive dependency in the stack, and it gets none of the scrutiny the model behind it gets.

## The router bought cost control and spent your visibility

Before routing, a quality complaint had one suspect. The model answered badly, you pulled the trace, you read the prompt and the retrieved context, and you argued about prompt or retrieval. Annoying, but tractable.

After routing, the same complaint has two independent suspects and no way to separate them. Either the model that answered is genuinely not good enough for that class of request, or the request was misclassified and never should have reached that model. Those two have opposite fixes. One means raising the floor of your cheap tier or dropping it entirely. The other means your tier assignment is wrong and the models are fine. Guess wrong and you spend three weeks tuning prompts for a model that was never supposed to see that traffic.

Teams reach this point having already solved the money question. They know what the feature costs, often down to the account, after a spike forced the issue. If you are still at the stage of asking where the money went, the [five causes behind an LLM cost spike](/en/blog/llm-cost-spike-production) and [cost attribution per customer](/en/blog/llm-cost-attribution-per-customer) are the earlier problems. This one shows up after the savings land: the bill is finally under control and quality quietly became unfalsifiable.

## What LLM model routing production code actually decides, and on what signal

Strip the router down and it does one thing: it assigns a request to a tier before anyone knows how hard the request is. The answer would tell you the difficulty. The answer is what you are trying to avoid paying for. So the router runs on a proxy.

![LLM Model Routing in Production: Stop Flying Blind on Tier Choice](/images/blog/llm-model-routing-production/1.jpg)

In practice the proxy is one of five things, sometimes a weighted mix. Input length in tokens, on the theory that long means complex. Keyword or pattern matching against a list someone curated during the first week. Embedding similarity to a set of known-hard examples. A small classifier model asked "does this need the big model, yes or no." Or no content signal at all: route by endpoint, plan tier, or a flag the calling code sets, which is honest and often works better than the clever options.

There is a sixth decision path that nobody calls routing and should. The model router fallback. When the frontier provider returns a 429 or times out, something decides what happens next, and in a lot of codebases that something quietly downgrades to the cheap model and returns a response as if nothing happened. That is a routing decision made under pressure, with no signal at all, and it fires exactly during the traffic peaks your users remember. I have seen a tiered model deployment where the cheap tier's real share of hard traffic came almost entirely from fallback events during two provider incidents, not from the classifier at all.

## Where the classification fails quietly

Short queries are the first thing to check, because length as a difficulty proxy is backwards more often than teams expect. "Is clause 4.2 enforceable under Dutch law?" is nine words and needs your best model. A 600-word pasted email that ends in "summarise this" is long, trivial, and gets the expensive tier because the heuristic counted tokens.

Edge domains are the second. Your keyword list and your hard-example set were built from the traffic you had at launch. Every new customer segment, every new product line, every topic that grows from 0.1% to 4% of volume arrives as vocabulary the router has never scored. It does not fail loudly. It just assigns those requests to whatever tier the default branch points at, which is the cheap one, because that is what the default branch is for.

Third, phrasing that does not match the trained shape. Users who write in a second language, users who paste in fragments, users who ask three questions in one message. Multi-part requests are a specific weakness: the router scores the whole message, the model handles the easy part well and the hard part badly, and the resulting complaint reads like a general quality issue rather than a tier issue.

Fourth, and most commonly missed, conversation turns. The router usually scores the latest user message. By turn seven, "and for the Belgian entity?" is three words of trivial-looking text that requires everything established in the previous six turns plus a jurisdictional distinction. Score the message and you route cheap. Score the conversation and your long sessions all route expensive. Neither default is right, and almost nobody has looked at which one their code does.

## The eval that matters is tier correctness, not answer quality

Standard eval asks whether the output was good. For a router you need a different question: was this the cheapest tier that would have produced an acceptable answer? That is a label about the request, not about one response, and it takes real work to produce.

The method I use is unglamorous. Take 200 to 400 real requests, sampled to over-represent the categories above (short, new-domain, multi-turn, multi-part). Run every one of them through every tier you operate. Grade each output against your actual acceptance criteria, human-graded for at least the first pass, because this is the label everything downstream depends on. Now each request carries a minimum viable tier. That set is your routing eval production asset, and it is more valuable than any dashboard you could buy.

With it you get two error rates instead of one quality number:

- **Under-routing**: sent to a tier below the minimum viable one. This is your quality complaint rate, expressed as a number you can regress against.
- **Over-routing**: sent to a tier above the minimum. This is pure waste, and it is the number that tells you whether the savings in your business case were real.

These failures are not symmetric, which is the point of measuring them separately. An over-route costs you the price difference on one request. An under-route costs you a user's trust, and possibly a support ticket that costs more than a month of frontier calls for that account. So the threshold should be deliberately biased toward escalation, and you should be able to state the bias: "we accept roughly 12% over-routing to hold under-routing near 1%." That sentence is the whole LLM cost vs quality tradeoff, written as a policy instead of an accident. Without the labelled set you are not making that tradeoff, you are inheriting whatever a threshold constant implies. The same gap I described in [why green evals still miss complaints](/en/blog/llm-eval-pass-rate-user-complaints-gap) applies here with a twist: your model evals can be entirely green while the routing layer in front of them is wrong 8% of the time.

## Log the decision, not just the response

You cannot debug any of this without the decision record. One row per request, joined to the response by request id:

json
{
  "request_id": "req_8f21c0",
  "router_version": "policy-2026-11-04",
  "chosen_tier": "cheap",
  "model": "small-v3",
  "signal": { "input_tokens": 46, "classifier_score": 0.31, "turn_index": 7 },
  "threshold": 0.45,
  "margin": -0.14,
  "escalation_rule_hit": null,
  "fallback": { "fired": false, "cause": null },
  "decision_latency_ms": 38
}

The field teams forget is `margin`, the distance from the threshold. Decisions clustered near the boundary are where misclassification lives, and when a complaint comes in you want to know immediately whether this request was routed cheap with high confidence or scraped past the line by 0.02. Sorting complaints by margin finds a bad threshold in an hour.

Then add two things to monitoring that are not quality metrics at all. Tier mix over time, because a gradual drift from 70/30 to 85/15 is either a traffic change or a router change and you need to know which. And fallback rate broken out from the mix, so a provider incident does not get averaged into your routing statistics. This belongs next to the rest of your [production LLM observability](/en/blog/llm-observability-production-monitoring), not in a separate cost dashboard, because when it moves it is a quality signal first and a billing signal second.

## The override path, and who gets to pull it

Thresholds should never be the only way to reach the expensive model. A short list of deterministic escalations will do more for complaint rate than weeks of classifier tuning.

Escalate unconditionally on: requests from accounts under a contractual quality commitment, topics with regulatory exposure (medical, legal, financial advice), anything where the retrieval step returned low-similarity results, and anything a human agent explicitly flagged. These are policy, not prediction, and they should be readable by someone who is not an engineer.

The other override worth building is retrospective. Run the cheap tier, score the output with a cheap grader against task-specific criteria, and escalate to the frontier model when it fails. That costs you one wasted cheap call plus a grading call on the failures, which on most workloads is a fraction of what routing everything expensive would cost. It also makes under-routing self-healing for the cases your classifier will never catch. Worth noting the latency cost: a retrospective escalation roughly doubles time to first token on those requests, so it fits batch and async paths better than streaming chat.

## Ship a routing policy like a canary, not a config flip

A threshold change is a behaviour change for every user, applied instantly, with no gradual rollout and usually no review. Teams who would never deploy a new model without a canary will raise a routing threshold from 0.45 to 0.55 in a config PR on a Thursday.

Run new policies in shadow first. Compute the new decision, log it, act on the old one. After a few days you can compare tier mix, see which request categories moved, and estimate the cost delta against real traffic rather than a spreadsheet. Then canary on 5% of traffic with under-routing and complaint rate watched per cohort, the same discipline I argue for in [LLM model migration](/en/blog/llm-model-migration-canary-test), because a routing change and a model change are the same class of risk wearing different clothes. Keep the previous policy version live and revertable, and keep `router_version` in the logs so a rollback is a decision you can measure rather than a hunch.

If you are designing the split now rather than repairing one, the tier boundary deserves the same weight as the other [architecture decisions you make first](/en/blog/ai-feature-architecture-decisions), and the real unit economics are in [what a production LLM feature costs in 2026](/en/blog/cost-of-production-llm-2026).

Getting a shipped router to this state is a few weeks of work: building the labelled tier-correctness set, adding the decision fields and the two monitoring metrics, writing the escalation rules, and putting a shadow-then-canary process around policy changes. That is a Production Hardening engagement, three to six weeks, and routing is one of the places it pays back fastest. The scope is on the [services page](/en/services), and if your complaint rate went up after the router went in, [tell me what you are seeing](/en/contact) and I will tell you which of the two suspects it probably is.
