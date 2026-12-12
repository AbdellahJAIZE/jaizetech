---
title: "AI Solution Handover: Why a Call Isn't a Transition Plan"
description: "A proper AI solution handover needs 90 days, not a demo call. Here's the capability test, ownership shifts, and artifacts that make it hold."
published: "2026-12-12"
tags: ["AI handover", "AI solution handover", "kennisoverdracht", "AI onderhoud", "productie AI"]
ogImage: "/images/blog/ai-build-handover-90-day-plan/cover.jpg"
primaryService: "ai-features"
---
Here is the workflow a typical AI solution handover actually follows. The engineer books a 90-minute call, shares a screen, walks through the repo and the deploy pipeline, drops a link to a docs folder, and takes questions for the last 20 minutes. Someone records it. The invoice goes out the next day. For about two weeks the Slack channel still gets the occasional "quick one", then it goes quiet. Four months later an internal developer who was never on that call is reading a retrieval function nobody can explain, with a support queue that says the assistant has been "weird since last Tuesday".

Nothing in that sequence was done badly. The problem is that it compresses a transition into an event. A six-to-twelve-week build produces a system whose behaviour depends on a prompt registry, an eval set, a retrieval index, a model version you do not control, and a set of judgment calls that exist only in the builder's head. You cannot transfer that in one call any more than you can transfer the operation of a warehouse by handing someone the keys.

What I run instead is a 90-day transition plan with three explicit ownership shifts and a fixed list of artifacts that have to outlive me. It is the part of the engagement nobody writes into the SOW, and it decides whether the build is still running in month six.

## An AI solution handover is a capability test, not a call

A handover is complete when the receiving team can operate the system without the person who wrote it. That is a capability test, not a documentation test, and it comes down to four things their engineer can do alone:

- Ship a prompt change to production and roll it back.
- Trace a bad answer to a specific step: retrieval returned the wrong chunk, the model ignored the instruction, the tool call failed, the context got truncated.
- Pull yesterday's cost and latency numbers and say which feature path drove them.
- Respond to the three failure modes most likely to happen, without inventing a process in the moment.

If you run the walkthrough call and then test those four, most teams fail at least two. Not because the docs are thin, but because reading a deploy script is not the same as having deployed. I have written about what belongs in an [AI feature definition of done](/en/blog/ai-feature-definition-of-done) at the code level. The 90 days after that checklist is about moving the hands, not the files.

## Day 1 to 30: the shadow period, and who actually holds the pager

The word "shadow" gets read backwards almost every time. Teams assume it means their engineer watches the builder work for a month. It should mean the opposite: their engineer does the work from day one, and the builder watches, reviews, and still carries the pager if it goes wrong at 23:00. Responsibility stays with the vendor; the hands move to the client immediately.

![AI Solution Handover: Why a Call Isn't a Transition Plan](/images/blog/ai-build-handover-90-day-plan/1.jpg)

That only works if one named person receives the system. Not a team, not "platform engineering". One engineer who is accountable for the AI path, with a second as backup. Builds handed to a group tend to land nowhere, and the knowledge transfer on an AI build is more specific than normal backend work: knowing which eval cases are load-bearing is not something you pick up from a channel.

Three exercises in the first two weeks, run by their engineer with me reviewing rather than typing:

1. **Ship a prompt change.** Edit a prompt, run the eval set, see a regression, fix it, promote to staging, promote to production, roll back. The point is the full loop including the rollback, which almost nobody practises. If your prompts are not versioned with evals attached, [that gap comes first](/en/blog/prompt-versioning-regression-testing).
2. **Break it on purpose in staging.** I revoke the vector database credential, or repoint the embedding config at a deprecated model name, and they diagnose it from the dashboards and the runbook. Twenty minutes of real debugging teaches more than the whole walkthrough.
3. **Explain one day of spend.** Open the cost view, find the top line item, say why it is the top line item. Teams that cannot do this discover their cost structure during the first spike instead.

By day 30 the shift is formal: their engineer is primary responder, I am escalation. Write the date down. Unnamed transitions do not happen.

## Day 31 to 60: the ramp, and the bugs only real usage finds

This is where the interesting failures arrive, and they are almost never the ones the eval set covers. Real users send input your test distribution never contained. In the Dutch market that routinely means a query that mixes Dutch and English in one sentence, a pasted email thread with a signature block and a disclaimer longer than the question, or a photograph of a document instead of the PDF. Sessions run longer than anyone tested, so the context window fills and the oldest turns get silently dropped. Concurrency hits provider rate limits at a time of day no one predicted.

The second category is subtler: the feature works, and people use it in a way the design did not anticipate. An internal assistant built for policy lookup starts getting used to draft client emails. The retrieval is fine. The tone is wrong, the hallucination risk profile is completely different, and nobody made a decision about it. That is a product conversation, and it needs to happen while the builder is still reachable.

Ownership in this window: their engineer writes, reviews and merges the fixes. I am available on scheduled hours, typically two fixed sessions a week plus async review of any pull request touching the AI path. Not on-call. The distinction matters, because an open Slack channel with no cadence is how post-handover support quietly becomes free consulting that nobody plans around.

The thing I watch hardest in days 31 to 60 is whether fixes are landing in the eval set. A team that patches a bad answer with a prompt tweak and no new test case has started the slow drift back to "it seems fine". Every fix in this window should add a case. By day 60 the eval set should have grown from real traffic, and that growth is the clearest signal the handover is holding.

## Day 61 to 90: steady state, and the maintenance decision you deferred

The last 30 days are not technical. They are calendar and budget. Recurring work on a production AI feature is real and mostly unexciting: eval maintenance as the input distribution shifts, dependency and SDK upgrades, provider deprecation notices, re-running regressions when a model gets [silently updated underneath you](/en/blog/silent-model-updates-ai-feature), and the occasional [embedding model migration](/en/blog/embedding-model-deprecation-migration) that forces a full re-index.

In my experience a single stable production AI feature with one model dependency and a retrieval layer needs somewhere between half a day and two days of engineering attention per month, with sharp spikes when a provider retires something or usage doubles. That range is wide because it depends on traffic and how much the feature touches. The useful move at day 61 is to measure your own number from the preceding 60 days rather than guess, then decide who holds it. The staffing options and their trade-offs are the subject of a separate piece on [who owns maintenance by month four](/en/blog/ai-feature-maintenance-after-handover); the decision belongs in this window, before the builder's calendar closes.

One operational item for the same week, and it catches more teams than it should: revoke the builder's access and rotate every credential they ever saw, then verify the system still deploys and still runs. This is where you find out the production pipeline authenticates with the vendor's personal API key, or that the scheduled re-index runs from a cron job on a machine you do not own.

## The five artifacts that have to survive the vendor leaving

Documentation rots. These five do not, because each one is executable or owned by someone with a name on it.

- **The eval set, in CI, with its history.** Not a notebook. A runnable suite where each case traces to the real failure that caused it, so the next engineer knows which assertions are load-bearing and which were aspirational.
- **The prompt registry with versions and approvals.** Every production prompt, which eval run cleared it, who promoted it, and when. Without this, the first regression after handover is unexplainable.
- **A runbook per failure mode, not a generic incident doc.** Provider outage, cost spike, retrieval returning nothing, output schema breaking, latency doubling. Each with the first three things to check and the kill switch. The shape I use is in [the AI incident runbook](/en/blog/ai-incident-response-runbook).
- **A cost and latency dashboard with an owner and thresholds.** Alerts that reach a person, attributed per feature path rather than one account total.
- **A decision log.** Why this architecture, what was rejected and why, and what is known-fragile. Three pages. This is the artifact that makes the system changeable instead of merely runnable, and it is the one most builds skip entirely.

A receiving team that can run four commands on day one is in decent shape:
make eval                  # full suite against the current prompt versions
make eval-case ID=47       # one case, verbose, with retrieved chunks
make promote ENV=prod VERSION=prompt-2026-11-14
make rollback ENV=prod

## What "handover complete" needs to mean in the contract, not the demo

Most SOWs define handover as a deliverable from the builder: clean code, docs, a walkthrough. Every one of those can be satisfied while the receiving team is still helpless. Write the criteria as actions the client's engineer performs instead. Their named engineer deploys a prompt change to production unaided. Their engineer resolves a staged incident using the runbook. Their engineer presents the cost breakdown. Date-stamped, witnessed, done.

Then tie money to it. If you are structuring payment around [build milestones rather than the calendar](/en/blog/ai-feature-build-milestones-payment), hold a meaningful final tranche against the day-30 capability test rather than the production deploy. It changes the incentive from "ship and leave" to "make sure they can run it", which is the only version of handover worth paying for. It also forces the transition work into the scope conversation at the start, where it belongs alongside the [layers a full build actually contains](/en/blog/full-ai-feature-build-scope-cost).

A Full Build with me runs six to twelve weeks and ends with clean code, documentation and a walkthrough, plus the 90-day transition above so the system still works when I am gone. If you are mid-build with a vendor and no transition plan, or about to scope one, the [services page](/en/services) describes how the engagement is shaped and you can [get in touch](/en/contact) to talk through where your handover currently stands.
