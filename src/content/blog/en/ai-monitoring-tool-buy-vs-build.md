---
title: "Production AI Monitoring Tools: What the Pricing Demo Hides"
description: "Production AI monitoring tools price on span volume, not users. Learn what to ask before the demo on tracing, evals, alerting, and pricing traps."
published: "2026-12-08"
tags: ["AI observability", "LLM monitoring", "RAG", "Langfuse", "GDPR"]
ogImage: "/images/blog/ai-monitoring-tool-buy-vs-build/cover.jpg"
primaryService: "hardening"
---
Count the spans in one request before you take the call. In the RAG and agent systems I harden, a single user-facing answer rarely emits one trace: there is a retrieval call, sometimes a rerank, the generation, a guardrail or classifier pass, and one or two tool calls. Six to ten spans per answer is normal. At 2,000 answers a day that is somewhere between 360,000 and 600,000 spans a month, and most production AI monitoring tools price on exactly that number, not on how many users you have.

That arithmetic is the single most useful thing you can do before a pricing demo, because it turns a vendor conversation from "does this look nice" into "what does this cost at the volume I expect in month six, and which of my three actual problems does it solve". Most technical leads walk into the call with neither number.

The other thing worth doing beforehand is deciding what you want the tool to do. That sounds obvious. It is not, because the three jobs people mean when they say "AI observability" are three different products, and nearly every vendor UI presents all three on the same left-hand nav.

## Three products wearing one UI

**Tracing** is the one that is nearly commoditised. You want to open a bad answer from last Tuesday at 14:12 and see the retrieved chunks, the exact prompt after templating, the model version, token counts, latency per step, and the tool calls with their arguments and responses. This is distributed tracing with LLM-shaped attributes on the spans. OpenTelemetry's GenAI semantic conventions exist, several SDKs emit them, and if your backend speaks OTLP you can point it at a vendor or at your own collector with a config change. Tracing is the part you should refuse to be locked into.

**Evals** are a different product entirely. An eval platform stores datasets, runs scorers (LLM-as-judge, regex, exact match, retrieval metrics like hit rate and faithfulness) against those datasets, versions the results, and tells you whether prompt v14 is better or worse than v13 on the cases you care about. The hard part here was never the runner. It is the dataset: 150 to 400 real, labelled, adversarial cases from your own traffic. A vendor can give you the runner in an afternoon. Nobody can give you the dataset, which is why eval tooling bought without a labelling plan sits unused after six weeks. I wrote about the loop that actually works in [LLM evaluation that survives production](/en/blog/llm-evaluation-production-continuous-eval).

**Alerting** is the third, and it is the one that gets quietly undersold. You want a page when the refusal rate doubles, when p95 latency crosses the number in your SLA, when cost per conversation jumps 40% in an hour, when the retrieval hit rate drops after someone reindexes. That means thresholds, windows, dedup, routing into PagerDuty or Opsgenie or wherever your on-call actually lives, and the ability to alert on a derived metric rather than a raw count. Several platforms that are excellent at tracing have alerting that amounts to an email when an error span appears.

Score a vendor on all three separately. In my experience the ranking flips: the best tracing UI in your shortlist is often the weakest at alerting, and the strongest eval platform is often the one that stores traces for the shortest window.

## What production AI monitoring tools should answer on the demo call

Send these questions ahead of the call. A good sales engineer will answer them live, and the quality of the answer tells you more than the demo does.

![Production AI Monitoring Tools: What the Pricing Demo Hides](/images/blog/ai-monitoring-tool-buy-vs-build/1.jpg)

**On instrumentation.** "Does your SDK emit OpenTelemetry, or a proprietary format?" If it is proprietary, instrumenting is a rewrite and leaving is a second rewrite. Follow with: "If I'm already running an OTel collector, can I fan out to you and to my own backend simultaneously?" Then: "Which frameworks have first-class auto-instrumentation, and what happens to spans from a custom orchestration layer I wrote myself?" Plenty of teams are not on LangChain or LlamaIndex, and auto-instrumentation demos quietly assume you are.

**On data.** "What is the retention on raw traces at my volume, and what is kept after that window?" Many plans keep aggregates for a year and full payloads for two weeks, which is exactly backwards for incident work, because the awkward customer complaint arrives three weeks late. Also: "Can I redact or hash fields before they leave my network, client-side, or does redaction happen in your ingest pipeline?" There is a legal difference between those two answers.

**On evals.** "Can I run your scorers in my CI, offline, against a dataset in my repo?" If evals only run inside their cloud, your deploy gate now depends on their uptime. And: "How do I get 300 production traces into a labelled dataset?" The honest answer involves a human labelling for a day or two. If the answer is "our LLM judge handles that automatically", you are being sold a dataset generator, and a judge that grades its own homework will tell you everything is fine.

**On alerting.** "Show me an alert on a derived metric with a time window, and show me where it lands in PagerDuty." Ask them to do it in the demo, not describe it.

**On the thing nobody volunteers.** "What is the ingest latency between my span closing and it being queryable?" Thirty seconds is fine. Five minutes changes how you debug a live incident. And "what happens to my application if your ingest endpoint is down or slow?" The correct answer is a bounded in-memory queue that drops spans and never blocks the request path. I have seen a monitoring SDK add 800ms of p99 to a chat endpoint because its exporter went synchronous under backpressure.

## Pricing that looks fine in the sandbox and bites at 50x the trace volume

Three LLM monitoring pricing models dominate, and they fail in different ways.

**Per-trace or per-span ingest.** The sandbox feels free because you are generating a few hundred spans a day by hand. Then you ship, and your agent loop produces 40 spans per conversation instead of six. Agentic traffic is where this gets ugly: a retry storm or a tool-calling loop that should have been capped at eight iterations produces thousands of spans for one ticket, and you pay to observe your own bug. Ask explicitly what happens when you exceed the tier: hard stop, soft overage at a published rate, or a conversation with your account manager. Then ask whether sampling is configurable per route, because you want 100% of error traces, 100% of a named customer's traffic, and maybe 5% of the happy path.

**Per-seat.** Looks cheap at three engineers. The whole value of these tools is that a support lead or a product manager can open a bad answer themselves instead of asking you to grep. If read-only access costs a full seat, you have bought a tool that only engineers use, and you remain the bottleneck.

**Token or spend-based.** Priced as a percentage of, or a function of, your model spend. This is the model to interrogate hardest, because your spend is going to move. If you switch to a cheaper model and your bill for watching it does not move with you, the ratio gets strange fast. Model your own numbers against [what a production LLM feature really costs in 2026](/en/blog/cost-of-production-llm-2026) before you accept this one.

One line item people forget: the self-hosted or enterprise tier is usually where SSO, audit logs, a DPA with reasonable terms, and data residency live. If you need those for compliance, you are not buying the plan you saw in the demo, and you should ask for the real quote on the first call.

## Where self-hosting still wins in the Netherlands, budget aside

For a decent number of Dutch and EU teams, the build vs buy AI monitoring question gets answered by the data, not the price. Traces are the richest possible payload: the full user prompt, retrieved document chunks, tool arguments. For a healthcare platform, a lender, or anyone handling employee or patient records, that means special category data and operational detail leaving your perimeter to a third processor, often one with US parent-company exposure. I went through the practical version of that analysis in [the GDPR read on sending company data to OpenAI](/en/blog/company-data-openai-gdpr-netherlands), and the logic applies more strongly to observability, because the trace store accumulates everything your model ever saw rather than one request at a time.

This is where self-hosted AI observability has become genuinely reasonable. Langfuse and Arize Phoenix are both open source and both run on your own infrastructure; an OTel collector plus ClickHouse plus Grafana gets you tracing and alerting with components your platform team already understands. The cost moves from a licence to engineering time plus storage, and trace volume at scale means storage is not trivial: plan for retention tiers and a TTL rather than keeping full payloads forever. If you are already running models inside your own network for the same reasons, the [on-prem hosting economics](/en/blog/on-prem-llm-hosting-netherlands) and the observability decision belong in the same conversation.

Field-level redaction before export is the middle path, and it works better than people expect. Hash the user ID, strip the document text and keep chunk IDs plus retrieval scores, keep prompt templates and drop the interpolated values. You lose some debugging fidelity. You gain a story your DPO will sign.

## Buy, build, or hybrid: the call for three team shapes

**Two to six engineers, one AI feature, no platform team.** Buy. A managed AI observability vendor with OTel-native ingest, and configure sampling on day one. You do not have a spare week to run ClickHouse, and the opportunity cost of building this is a feature you did not ship. Keep the instrumentation vendor-neutral so the decision stays reversible.

**Fifteen to fifty engineers with an existing Grafana, Prometheus and OTel stack.** Hybrid, almost always. Traces and metrics go to the platform you already page from, because splitting on-call across two alerting systems is how incidents get missed. Buy the eval and prompt-versioning layer, which is the part your existing stack genuinely does not do. The signals worth wiring into tooling you already run are in [LLM observability in production](/en/blog/llm-observability-production-monitoring).

**Regulated, EU data residency required, or on-prem models.** Self-host, and budget two to three weeks of engineering for it rather than two days. Langfuse or Phoenix behind your own auth, retention tiers set deliberately, and a redaction layer in the exporter. The licence you did not buy pays for roughly that much of the work.

In all three cases the tool is the easy half. The half that decides whether it was worth anything is the wiring: which 300 cases make up the eval set, what the alert thresholds are and who they page, which traces get sampled at full fidelity, and how prompt versions get tied to eval runs so a regression blocks a deploy instead of being discovered by a customer.

That wiring is most of what a [Production Hardening engagement](/en/services) does, over three to six weeks: evals, monitoring, prompt versioning, latency and cost controls, a hardened deploy. It works the same whether you bought a platform, built one, or split the difference. If you have a demo call in the calendar and you want the questions above pressure-tested against your actual architecture first, [get in touch](/en/contact).
