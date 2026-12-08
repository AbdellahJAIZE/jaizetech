---
title: "LLM Cost Attribution: Why Average Cost Per Request Lies"
description: "LLM cost attribution turns vague monthly bills into a per-tenant, per-feature ledger you can price, cap and defend to finance."
published: "2026-12-08"
tags: ["llm cost attribution", "ai observability", "finops", "llm engineering", "production ai"]
ogImage: "/images/blog/llm-cost-attribution-per-customer/cover.jpg"
primaryService: "hardening"
---
Most teams I talk to about LLM spend can tell me their average cost per request. Very few can tell me what their most expensive customer costs them. The first number feels like control and is mostly decoration: it moves slowly, it hides everything interesting, and it cannot answer the question that eventually arrives from finance, which is whose usage this is. That gap is what LLM cost attribution closes.

This matters more after you have already fixed the obvious leaks. Teams that get a spike under control with caching, model routing and loop caps usually stop there, because the graph went down. Then they want to put a price on the AI feature, or cap a trial account, or decide whether the enterprise pilot is profitable, and they discover their provider invoice is one line item for the whole product.

What follows is the instrumentation I build when that happens. It is a few days of work if you already log requests, and it pays for itself the first time someone asks you to defend a price.

## The average cost per request is the most comforting number you have

Average cost per call flattens a distribution that is almost never flat. In every production AI feature I have measured, usage follows a long tail: a small number of tenants, users or workflows generate a disproportionate share of tokens. The mean sits comfortably in the middle, far away from both the accounts that cost you nothing and the one that costs more than its subscription.

Three things get hidden by averaging:

- **Per-tenant variance.** One customer uploads 400-page contracts, another pastes two paragraphs. Same feature, same prompt, order-of-magnitude different input tokens.
- **Per-feature variance.** The summariser is cheap and runs constantly. The agentic research flow runs rarely and costs fifty times as much per invocation.
- **Non-user traffic.** Retries, cron jobs, backfills, eval runs and your own staging environment all hit the same API key. On more than one audit the single largest cost driver turned out to be an internal job nobody had thought of as a user.

You cannot price, cap or renegotiate any of that from an average. The useful artefact is a per-tenant and per-feature ledger, and the only way to get one is to record the attribution at the moment of the call, because the provider will never send it to you.

## Where the money actually goes inside one request

Before you build the ledger, get the cost model right, otherwise you will attribute confidently wrong numbers. Completion tokens are the part everyone thinks about and often the smaller half of the bill.

![LLM Cost Attribution: Why Average Cost Per Request Lies](/images/blog/llm-cost-attribution-per-customer/1.jpg)

On the current Anthropic tiers, output is priced at five times input (Opus 5 at $5 per million input and $25 per million output). Cached input reads bill at roughly a tenth of base input, while writing to the cache carries about a 1.25x premium over base input. Extended thinking is billed as output tokens whether or not you display the reasoning. So a single logical "request" can contain four different unit prices, and your ledger needs all four fields or your per-tenant numbers will drift from the invoice within a week.

Then there is the structural cost that has nothing to do with the model. A RAG answer is not one call: it is an embedding call, possibly a rerank, the generation itself, and sometimes a second generation because the first output failed schema validation. An agent turn can be ten calls with a growing message history, where every step resends the full transcript. Tool results, retrieved chunks and system prompts dominate input tokens in most of the systems I have looked at. If you are charging per "AI action", measure the whole workflow and not the last call in it. I wrote about where this spend concentrates in [what it really costs to run a production LLM feature in 2026](/en/blog/cost-of-production-llm-2026); the attribution layer here sits on top of that cost model rather than replacing it.

## LLM cost attribution starts at the call site, not in the invoice

Attribution is cheap if you do it at the point of the model call and nearly impossible if you try to reconstruct it afterwards. The rule I apply: nothing calls the provider SDK directly. Everything goes through one thin wrapper that requires the tags as arguments, so an untagged call is a type error rather than a gap you find three weeks later.

python
def complete(*, tenant_id, feature, trigger, workflow_id, **kwargs):
    resp = client.messages.create(**kwargs)
    u = resp.usage
    usage_log.write({
        "ts": utcnow(),
        "tenant_id": tenant_id,      # the billable account, not the user
        "user_id": kwargs.pop("user_id", None),
        "feature": feature,          # "support-reply", "contract-summary"
        "trigger": trigger,          # user | cron | retry | eval | internal
        "workflow_id": workflow_id,  # one id across every call in a chain
        "model": resp.model,
        "input_tokens": u.input_tokens,
        "cache_read_tokens": u.cache_read_input_tokens,
        "cache_write_tokens": u.cache_creation_input_tokens,
        "output_tokens": u.output_tokens,
        "cost_eur": price(resp.model, u),
    })
    return resp

Five fields carry almost all the value. `tenant_id` is the account you invoice, which is not always the user who clicked. `feature` has to be the business-level name, not the function name, or the ledger stops being readable the moment you refactor. `trigger` separates real demand from retries and your own jobs. `workflow_id` is the one people skip and later regret: without it you can total an agent run's cost but never explain it, because you cannot see that step four looped nine times.

Compute `cost_eur` at write time from a pricing table you version in code, and keep the raw token counts next to it. Prices change, and a ledger that stores only money cannot be recomputed. Cost per call also changes quietly in the other direction when a provider shifts model behaviour under a stable alias, which is a separate problem I have written about in [silent model updates](/en/blog/silent-model-updates-ai-feature).

One warning if you are multi-tenant: `tenant_id` in the cost log is the same identifier that has to be enforced on the retrieval path, and getting it right for billing while leaving it loose in the vector store is a familiar failure. [Where multi-tenant RAG actually leaks](/en/blog/multi-tenant-ai-feature-data-leaks) covers that side.

## Building the per-tenant ledger from logs you probably already have

If you run any kind of request logging, you are most of the way there. The ledger is a table with one row per model call and a handful of rollups on top of it. Token cost tracking does not need a vendor platform to start; it needs a table and a daily aggregate.

sql
select tenant_id, feature,
       sum(cost_eur)                     as cost_eur,
       sum(cost_eur) filter (where trigger in ('retry','cron')) as non_user_cost,
       count(*)                          as calls,
       count(distinct workflow_id)       as workflows,
       sum(cost_eur) / nullif(count(distinct user_id), 0) as cost_per_active_user
from llm_usage
where ts >= date_trunc('month', now())
group by 1, 2
order by cost_eur desc;

Two columns here do the real work. `non_user_cost` tells you how much of a tenant's bill is your own machinery rather than their behaviour, and it is often embarrassing. `cost_per_active_user` is the number you can actually compare against what that account pays you per seat.

Reconcile the ledger against the provider invoice once a month. If your total lands within a few percent, trust it. If it does not, you have untagged traffic somewhere, usually a script, a notebook or a second API key nobody attached to the wrapper. Finding that gap is itself worth the exercise. Most of this data belongs in the same place as your latency and failure telemetry rather than a separate cost tool, which is why I treat llm cost allocation as part of [LLM observability](/en/blog/llm-observability-production-monitoring) rather than a finance project.

## Budgets that fire before the bill does

Once spend is attributed, alerting gets specific enough to be useful. Thresholds on your total monthly spend fire too late and too vaguely. Thresholds per tenant and per feature fire while you can still do something.

The three alerts I actually set:

1. **Per-tenant month-to-date against expected.** Not a fixed euro cap, but a multiple of that tenant's own trailing median. A 3x deviation on a quiet account is a better signal than a 20% rise on your biggest one.
2. **Per-workflow cost ceiling, enforced in code.** If a single agent run exceeds its budget, stop the loop and return partial results rather than letting it run to the token limit. This is the guardrail that prevents the ugliest incidents, the ones described in [AI agent loop guardrails](/en/blog/ai-agent-loop-guardrails-production).
3. **Cost per unit of output, by feature.** Cost per resolved ticket, per processed document, per generated draft. When a prompt change raises this by 40% you want to know on the day of the deploy, not in the invoice.

AI feature cost monitoring only works with a daily cadence. Monthly reconciliation catches the mistake after you have paid for it; a daily rollup with per-tenant deltas catches a runaway prompt change within a day of shipping it. The causes behind those deltas are usually the same five I listed in [the LLM cost spike post](/en/blog/llm-cost-spike-production), and the ledger is what tells you which one you are looking at this time.

## The account you should reprice, and the one you should let go

Attribution turns a vague worry into a short list, and the list is uncomfortable in a useful way. A flat per-seat price over a workload that varies by two orders of magnitude means some accounts subsidise others. That is fine until the heavy ones grow.

What I have seen the ledger justify, repeatedly: a usage component added on top of a flat fee for the top few percent of accounts, a hard cap written into the lower tier, and in one pattern a deliberate decision to keep an expensive flagship customer unprofitable on the AI feature because the rest of the contract paid for it. That last one is only a decision if you know the number. Without the ledger it is an accident.

There is also a technical outcome. Per-tenant data usually shows that one or two workflows generate most of the spend, which tells you exactly where caching, a smaller model or a prompt rewrite earns the most. Optimising evenly across a feature is almost always wasted effort.

## What it buys you in a negotiation

Going into a volume discount conversation with a provider, or a pricing review with your own board, the difference between "we spend roughly €9k a month on LLM calls" and a ledger showing spend by tenant, feature and trigger, with a reconciled total and a trend, is the difference between being quoted at and negotiating. The same table answers the investor question about gross margin per customer, which otherwise turns into a week of guessing.

Building this is standard scope in a **Production Hardening** engagement, three to six weeks, alongside the evals, prompt versioning and latency work: the call-site wrapper, the ledger and its reconciliation, the per-tenant budgets and the alerts that fire on deltas instead of totals. If your AI feature is live and you cannot name your three most expensive accounts, that is the gap to close first. The [services page](/en/services) has the scope in detail, and the [contact page](/en/contact) is the fastest way to get a look at your current numbers.
