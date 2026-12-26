---
title: "Why You Need an AI Feature Maintenance Schedule, Not a Contact Name"
description: "A contact person is not a plan. Here is the daily, weekly, monthly and quarterly AI feature maintenance schedule that actually catches silent decay."
published: "2026-12-26"
tags: ["AI maintenance", "LLM evals", "post-launch monitoring", "AI operations", "model drift"]
ogImage: "/images/blog/ai-feature-maintenance-schedule/cover.jpg"
primaryService: "hardening"
---
Six weeks after a handover, the most common question I get asked is not "is it working?" It is "what are we supposed to be doing?" The contract said maintenance transfers to the client team, or to a two-days-a-month retainer, and everyone signed. Nobody wrote the **AI feature maintenance schedule** itself: what happens daily, what happens weekly, what gets looked at once a quarter, and what the person on the hook is actually supposed to open on a Tuesday morning.

That gap is not an oversight in the legal work. It is a gap in the engineering work. An AI feature decays along axes that a normal web service does not, and the decay is quiet. Nothing 500s. The dashboards stay green. The feature answers every request it is given, and some growing fraction of those answers get worse.

Below is the cadence I set up when I harden a feature that someone else shipped. It is deliberately boring and deliberately small, because a schedule that takes four hours a week gets abandoned by month two.

## The handover call covered status, not next Tuesday

Most handover documents I read are inventories. Repo locations, environment variables, the architecture diagram, who has which cloud role, a runbook for restarting the service. All useful. All static.

What they almost never contain is a recurring action list with owners and frequencies. I have written before about [who owns maintenance by month four](/en/blog/ai-feature-maintenance-after-handover) and about [why a handover call is not a transition plan](/en/blog/ai-build-handover-90-day-plan). Both of those answer the staffing question. This is the other half: once a name is on the org chart, what does that person do with the time?

If you cannot answer "what is the first thing the maintainer opens on Tuesday morning, and what number do they write down," you do not have post-launch AI maintenance. You have a contact person.

## What an AI feature maintenance schedule is actually defending against

Four things change underneath a feature that has had no commits for a month.

![Why You Need an AI Feature Maintenance Schedule, Not a Contact Name](/images/blog/ai-feature-maintenance-schedule/1.jpg)

**The model changes.** Provider endpoints that point at a non-pinned alias get updated, and even pinned snapshots sit behind serving-stack changes you do not control. The output shifts in tone, in verbosity, in how willingly it refuses. I have covered the mechanics of this in [silent model updates](/en/blog/silent-model-updates-ai-feature); for the maintenance schedule, the only thing that matters is that you will not be told, and your users will notice before your monitoring does.

**The data changes.** Your knowledge base gets new documents. Someone restructures the Confluence space. A product renames a tier, and now retrieval pulls two documents that contradict each other because the old one was never archived. Retrieval quality degrades without a single line of retrieval code changing.

**The users change.** The questions people asked in launch week are not the questions they ask in month three. Early users ask what the feature was demoed to do. Later users ask what they actually need, which is usually adjacent and often out of scope. Your eval set was built from the first group.

**The prompts change.** This is the one that surprises people. Someone tweaks a system prompt to fix a complaint, ships it on a Thursday, and nobody diffs it against last month's version. Three tweaks later the prompt contradicts itself and the feature is worse at the thing it was originally good at.

None of those four produce an alert. That is the whole reason a calendar is the instrument, not a pager.

## Daily: one check, five minutes, and a number you write down

The daily check is not a review of yesterday's traffic. It is a canary run: a fixed set of 15 to 30 inputs with known-good expected behaviour, executed against production (or a production-identical path) on a schedule, with the pass rate recorded.

Pick the canary set from real traffic, not from imagination. The ones I keep include the two or three questions that broke during the build and got fixed, one input per retrieval source, one multi-turn case, one input in each supported language, and one adversarial case that should refuse.

yaml
schedule: "0 7 * * 1-5"
suite: production-canary.yaml
env: production
record_to: metrics/canary/{date}.json
alert_below: 0.93
notify: team-channel

Two rules make this worth the five minutes. First, the threshold triggers a message to a human, not a silent log line. Second, somebody reads the output even when it passes, because the interesting signal is usually a case that still passes but whose answer got longer, hedgier or differently structured. Pass rate alone hides that, which is the same failure mode I wrote about in [the gap between green evals and user complaints](/en/blog/llm-eval-pass-rate-user-complaints-gap).

Alongside the canary, one glance at the operational basics: error rate, timeout rate, and the count of requests that hit the fallback path. If your feature has a human escalation route, the daily number that matters most is escalations as a share of sessions. A jump there precedes every quality complaint I have ever investigated.

Realistic time cost: five minutes, and zero on most days, because the message in the channel is enough.

## Weekly: the eval re-run most teams quietly skip after week two

The full eval suite is bigger than the canary. A few hundred cases, scored on whatever the feature is actually judged on: retrieval relevance and faithfulness for a RAG assistant, task completion for an agent, extraction field accuracy for a document pipeline.

Run it weekly, against production config, with results stored per run so you can plot them. Not "did it pass" but "what was the number this week against the number three weeks ago." LLM eval drift shows up as a slope, not a failure. A suite that scores 0.91, 0.90, 0.89, 0.88 across four weeks is telling you something that no individual run does.

The weekly block has three parts and takes under an hour when it is in place:

- Re-run the suite and compare against the trailing four weeks.
- Triage the new failures. Not fix them: triage them. Decide whether each is a regression, a case that was always marginal, or a bad eval case that should be rewritten.
- Add between two and five new cases from the week's real traffic, especially from escalated or thumbs-down sessions. An eval set that does not grow stops representing your users within a quarter.

The skipping pattern is consistent. Weeks one and two it runs. Week three the maintainer is on something else, week four the suite fails on an eval-harness dependency nobody updated, and by week six the suite does not run at all and nobody has decided to stop running it. The fix is unglamorous: the weekly run is a scheduled job that fails loudly when the harness itself breaks, not a thing a person remembers to do.

## Monthly: cost per request, p95 latency, and the prompt diff nobody reviewed

Monthly is where you look at the numbers that only make sense over a longer window.

**Cost.** Not the invoice total. Cost per request, and cost per request segmented by the paths that matter. AI feature cost monitoring that only tracks the monthly bill will miss a 40% increase in average tokens per request hidden behind a drop in volume. Pull input tokens, output tokens and cached tokens separately, because a cache hit rate that quietly fell from 60% to 20% after a prompt change looks identical to "we got more expensive" on the invoice. If one tenant or one workflow is distorting the average, [per-customer attribution](/en/blog/llm-cost-attribution-per-customer) is worth the instrumentation.

**Latency.** p50 is reassuring and almost useless. Track p95 and p99, split by request type, and look at time-to-first-token separately from total completion time if anything streams. A p95 that crept from 3.1s to 4.8s over two months is the kind of thing users adapt to by using the feature less, which shows up in your engagement metrics a month after it shows up in your latency chart.

**The prompt diff.** Pull every change to every prompt, system message, tool description and retrieval template since the last review, and read them as a set. This is the single highest-value hour in the whole schedule and the one nobody does. If your prompts are not versioned such that this diff is producible in two minutes, that is the first thing to fix. Prompts edited in a vendor console with no history are an unreviewable surface.

**Usage shape.** What are people actually asking? Cluster a sample of the month's inputs and compare against last month. New intent clusters are either a product opportunity or an out-of-scope risk, and both deserve a decision rather than drift.

Budget half a day a month. Write the four numbers in the same place every time, so that in six months you have a line and not a collection of impressions.

## Quarterly: the deprecation notice and the drill you have not run

Twice I have been brought in because a provider's deprecation date arrived while the team was still on the model being retired. Both times the notice had been sent months earlier, to an address that forwarded to a shared inbox nobody triaged. Model deprecation monitoring is a 20-minute quarterly task: check each provider's deprecation page against every model id your code actually calls, including embedding models, rerankers and whatever the eval harness uses as a judge.

Embeddings deserve their own line on that list, because re-embedding a corpus is a migration with downtime risk and not a config swap. I have written up [why embedding deprecation silently breaks RAG](/en/blog/embedding-model-deprecation-migration) in more detail.

The other quarterly item is a drill. Pick a failure mode and actually execute the response: the provider returns 429s for an hour, the primary model is unavailable, the retrieval index returns empty, a prompt change has to be rolled back. Walk the runbook with a stopwatch. What you are testing is not the system, it is whether the current maintainer (who is frequently not the person the runbook was written for) can follow it under pressure. Most runbooks fail on a missing credential or a step that assumes access someone no longer has.

Finish the quarter with a re-baseline: regenerate the eval set from the last three months of traffic, retire cases that no longer represent anything, and record the current cost and latency numbers as the new reference line.

## What this costs in hours, and why "call us if it breaks" is not a schedule

Added up, the cadence is roughly two to four hours a month for a single feature in steady state, plus whatever the fixes themselves take. That is the honest number, and it is small enough that the usual objection ("we do not have capacity for maintenance") is really an objection to deciding who owns it.

What makes "call us if it breaks" unworkable is that the failures described above do not break anything. There is no alert to respond to. By the time someone calls, the feature has been degrading for weeks, the prompt history is a mystery, and the cause has to be reconstructed from whatever logs happen to exist. Reactive support is priced for incidents, and this is not an incident. It is erosion.

If your feature has shipped and the maintenance plan is a name in a contract, a Production Hardening engagement (three to six weeks) is where this cadence gets built: evals that run on a schedule, prompt versioning that makes the monthly diff possible, cost and latency instrumentation, and a runbook that the person on call can actually follow. You can see how the engagement is scoped on the [services page](/en/services), and if you want to walk through what your current setup is already measuring, [get in touch](/en/contact).
