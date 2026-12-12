---
title: "Multi-Agent POC Audit: Why Twelve Passing Demos Fail"
description: "A multi-agent POC audit checks the seams single-LLM reviews miss: hop counts, handoff contracts, and whether a wrong claim survives the pipeline."
published: "2026-12-12"
tags: ["multi-agent systems", "POC audit", "AI agents", "LLM orchestration", "AI engineering"]
ogImage: "/images/blog/multi-agent-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
A three-agent pipeline: a researcher that queries your knowledge base and the web, a writer that drafts from its notes, a reviewer that checks each claim against the retrieved sources and bounces the draft back when something does not hold up. Twelve test cases in the demo, twelve usable outputs, one of which the founder forwarded to a customer without editing. That is the shape of demo that most often arrives at my door asking for a multi-agent POC audit, and it is the shape that hides the most.

I am using a hypothetical here on purpose, because the failure pattern is structural rather than anecdotal. Nothing about that demo is wrong. The agents do what they were told, the framework (CrewAI, LangGraph, AutoGen, pick your orchestrator) wires them correctly, and the output quality is genuinely good. The problem is that twelve runs on hand-picked inputs exercise almost none of the system's real behaviour.

Single-LLM pilots fail in ways the team can usually see coming: a bad retrieval, a malformed JSON response, a cost line that is roughly requests times price. A multi-agent orchestration pilot fails along the edges between the agents, and those edges are invisible in the one place everyone looks, which is the final output.

## A researcher, a writer, and a reviewer that all passed

Let me make the hypothetical concrete enough to audit. The researcher has two tools: vector search over an internal document store, and a web search API. It runs an iterative loop, deciding after each result whether it has enough to hand over. The writer gets the researcher's notes plus a brief and produces a draft. The reviewer gets the draft and the notes, checks claims, and either approves or returns the draft with comments. Maximum two revision rounds, then it approves anyway so the pipeline cannot stall.

In testing, the researcher averaged four tool calls per task. The reviewer approved on the first pass most of the time. Average wall-clock time was comfortable, average cost looked trivial, and the team's internal verdict was that CrewAI production readiness was a deployment question rather than an engineering one.

Four things in that paragraph are measurements of the demo, not of the system. "Averaged four tool calls" is a property of the twelve inputs that were chosen because someone understood them. "Approved on the first pass" is a property of a reviewer that has never seen a draft built on thin research. "Average cost" is the number that breaks first, and it breaks by a multiple rather than a percentage.

## What a multi-agent POC audit checks that a single-LLM audit never does

When I audit a single-call feature, most of the week goes into retrieval quality, prompt stability, evals, and the cost and latency profile under concurrency. Those still matter here. But a multi-agent POC audit spends most of its measurement budget on the four seams that only exist because there is more than one agent: the hop count per task, the contract at each handoff, whether a wrong claim can survive a handoff, and how variance at hop one changes the distribution of outcomes at hop three.

![Multi-Agent POC Audit: Why Twelve Passing Demos Fail](/images/blog/multi-agent-poc-audit/1.jpg)

The practical difference is where I instrument. For a single-call feature I log the request and the response. For a multi-agent system I log every agent turn, every tool call, every handoff payload, and the token counts on both sides of each one, keyed by a single task ID so one row in a dashboard expands into the full trace. Teams nearly always have the final output logged and nothing in between. You cannot audit what you cannot replay, and a multi-agent trace that only records the last message is a postmortem with the evidence removed.

## Cost multiplies per hop, and nobody counted the hops

Here is the arithmetic that surprises people. Take the researcher's loop. Each iteration resends the accumulated transcript, so if every step adds roughly 2,000 tokens of tool output and reasoning, step one sends 2,000 input tokens, step two sends 4,000, step three 6,000, and so on. Four steps is 20,000 input tokens, not 8,000. Eight steps is 72,000. The loop length grew by a factor of two and the input tokens grew by a factor of three and a half.

Now stack the hops. The writer re-reads the researcher's notes. The reviewer re-reads the notes plus the draft. A single revision round means the writer re-reads everything again and the reviewer re-reads a longer version of it. One task with two revision rounds can push the same research notes through a model five times. LLM agent cost scaling is driven by this re-reading, which is why per-task cost in production regularly lands several times above the demo figure even with identical prompts and identical models.

What I measure in an audit week:

- **Hop distribution, not hop average.** The p50 task and the p95 task are different products. If 5% of tasks hit the revision ceiling, those tasks can be 60% of your spend.
- **Tokens per handoff**, separated into input and output, per agent. This is where you find the researcher that pastes 11,000 tokens of raw search results into a note the writer uses 400 tokens of.
- **Cost attributed per task and per customer**, not per request. Averaging over requests in an agentic system tells you almost nothing useful, for the reasons I laid out in [why average cost per request lies](/en/blog/llm-cost-attribution-per-customer).
- **The loop ceiling and what happens at it.** A pipeline with no hard cap is one ambiguous input away from [the 340-call ticket](/en/blog/ai-agent-loop-guardrails-production).

The fix is rarely a cheaper model. It is usually summarising at the handoff, capping the researcher's iterations with an explicit "insufficient evidence" exit, and routing simple tasks past the full pipeline entirely.

## The handoff is where state quietly goes missing

Most frameworks let you pass whatever you want between agents, and most pilots pass prose. The researcher writes notes, the writer reads notes. It works beautifully until the writer needs something the notes did not keep.

Agent handoff failures in the demos I look at almost always come down to one of three things. Source attribution gets dropped, so the writer has the claim but not the document it came from, and the reviewer then cannot verify anything and starts verifying the draft against its own prior knowledge instead. Confidence gets dropped, so "I found one forum post suggesting this" and "this is stated in the signed contract" arrive at the writer looking identical. Or the schema is implicit, so when the researcher's output format drifts slightly, the writer silently interprets a heading as a claim.

The test is simple and uncomfortable: take a real handoff payload from a run, hand it to a colleague who has not seen the source material, and ask them to do the next agent's job. Whatever they have to guess, the next agent is also guessing, except it will not tell you it guessed. I would rather pass a structured object with claims, sources, and an evidence strength field than well-written prose, even when the prose reads better.

## One agent's hallucination becomes the next agent's accepted fact

This is the failure mode that makes multi-agent systems categorically different from single-call features, and it is the one I would audit first if I only had a day.

A single LLM that invents a fact produces one wrong output, and a human reading it has a chance of catching it. In a pipeline, the researcher's invented statistic enters the writer's context as given information. The writer is not asked to doubt its input; it is asked to write well from it. It then expands the claim, gives it a confident framing, and sometimes adds a plausible-sounding detail that was never in the note at all. By the time the reviewer sees it, the claim has been stated twice by two different components, which is exactly the signal that makes a model more likely to accept it.

The reviewer is supposed to catch this, and in the demo it does, because the demo's research was good and the reviewer was comparing against notes that actually supported the draft. Point it at a draft built on a thin or invented note and you find out whether it is verifying against sources or just checking that the draft is internally coherent. Those are very different behaviours and they look the same on passing cases.

So the audit does the inverse test. I inject a known-false claim into the handoff payload, with a source reference that does not support it, and run the back half of the pipeline. Then I vary it: a false number with a real source, a real number attributed to the wrong source, a claim with no source at all. The pass rate on those four variants tells you more about production risk than the entire original test suite does. It also tells you where the containment has to live, which is usually a hard check in code against retrieved text rather than another agent with another prompt. The same reasoning applies to anything the agents can write to, which is why I treat [tool permissions as a deploy-time artifact](/en/blog/ai-agent-tool-permissions-blast-radius) rather than an instruction.

## Three agents, three independent dice rolls

Temperature zero does not make an LLM deterministic, and in a pipeline the variance does not just persist, it changes what the later agents are even working on. I have written about [why non-determinism in production is not just a temperature setting](/en/blog/llm-non-determinism-production). In a multi-agent system the consequence is sharper: the researcher's run-to-run variation does not produce a slightly different sentence, it produces a different set of retrieved documents, which produces a materially different draft, which the reviewer judges against different evidence.

Practically, this means your eval suite has to run the same input many times, not once. Twenty runs of five inputs is a far better use of an afternoon than one run of a hundred. What you are looking for is the spread: how often does the pipeline reach the revision ceiling, how often does the researcher exit early with thin evidence, how often does the final output differ enough that a customer would notice. A pipeline with a 90% good-output rate per hop is not 90% good end to end, and the compounding is the whole point.

This is also where framework choice stops being a preference. Explicit state graphs make traces replayable and handoffs inspectable in a way that implicit role-based delegation does not, which is most of the reasoning behind the [CrewAI to LangGraph migration playbook](/en/blog/crewai-to-langgraph-migration-playbook). An audit should tell you whether you need that migration before scaling or whether you can harden what you have.

## Week one ships instrumentation, not architecture

The honest prioritisation for a 90-day plan starts narrower than most teams expect. First comes tracing: one task ID, every agent turn, every tool call, every handoff payload and its token counts, queryable. Without it, every later decision is a guess. Second comes the hop-count and cost distribution on real inputs rather than curated ones, because that number decides whether the economics work at all and sometimes it kills the project, which is a good outcome in week one and an expensive one in month five.

Hard caps and the "insufficient evidence" exit path come next, since they are a few days of work and they remove the tail risk. Handoff contracts follow. Architecture changes, framework migrations, and fine-tuned judges wait, because they are expensive and because the measurements usually reshape what you would have built. For a wider view of what a one-week engagement covers and what it deliberately does not, [the POC audit explainer](/en/blog/what-is-a-poc-audit) is the better starting read.

If you have a multi-agent demo that passes every case you have thought to write, a POC Audit is the one-week sprint that pressure-tests the handoffs, the per-task cost at real hop counts, and whether a wrong claim can survive the pipeline, ending in a 90-day plan you can budget against. The scope is on the [services page](/en/services), and if you want to walk through your pipeline before committing six to twelve weeks of build budget, [get in touch](/en/contact).
