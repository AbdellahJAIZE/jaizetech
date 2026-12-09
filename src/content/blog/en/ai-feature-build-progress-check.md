---
title: "How to Know If Your AI Feature Build Is Actually On Track"
description: "AI feature build on track or just looking fine? Five repo and tracker checks to run before approving the next milestone invoice."
published: "2026-12-09"
tags: ["AI feature build", "full build", "project management", "production AI"]
ogImage: "/images/blog/ai-feature-build-progress-check/cover.jpg"
primaryService: "ai-features"
---
---
title: "How to Know If Your AI Feature Build Is Actually On Track"
description: "AI feature build on track or just looking fine? Five repo and tracker checks to run before approving the next milestone invoice."
published: 2026-12-09
tags: ["full build", "AI feature build", "project management", "production AI"]
ogImage: "/images/blog/ai-feature-build-progress-check/cover.jpg"
primaryService: "ai-features"
slug: "ai-feature-build-progress-check"
---

A buyer hires a senior engineer or a small shop for a twelve-week AI feature build. Week six arrives, there is a status call, and the engineer shares a screen. The feature does something. A document goes in, a structured answer comes out, the UI has real styling now instead of the Tailwind defaults from week two. The buyer asks two or three questions, the engineer answers them fluently, everybody says this is great progress, and the call ends after twenty-two minutes. The next morning finance approves the milestone invoice.

That call is the only evidence most buyers have, and it tells you almost nothing about whether the AI feature build is on track. A demo at the midpoint has exactly the same problem as a demo at the start: it proves that one path through the system works under conditions the person driving chose. At kickoff that gap is understood, which is why people commission POC audits. At week six the same gap gets mistaken for progress.

What follows is the check I run when a CTO or founder calls me mid-build and says the thing looks fine but they cannot shake the feeling that it is behind. It takes about ninety minutes with read access to the repository and the ticket tracker, and it does not require you to understand the code.

## A met milestone is weak evidence of an AI feature build on track

Most build SOWs define milestones as deliverables with a demo attached: "week six, end-to-end flow working for the primary use case." An engineer can satisfy that sentence with a flow that works on three hand-picked inputs, calls a hardcoded function where the integration should be, and has never been run twice in a row on the same input.

That is not fraud. It is how building works. You stub the boring parts, get the shape right, then go back and fill in. The problem is that filling in is where most of the remaining weeks live, and the demo hides how much filling in is left. I have written separately about [why milestones should be defined as measurements rather than demos](/en/blog/ai-feature-build-milestones-payment), and this is the failure mode that argument exists to prevent.

So the question at week six is not "does it work." It is: of the work that remains, how much is known and how much is still unexplored? A build that is healthy at the midpoint has usually finished the frightening parts and has boring parts left. A build that is off course has a polished surface and all the frightening parts still ahead of it: the legacy system integration, the eval set, the cost per request at real volume, the behaviour when the model returns something unexpected.

## Five things to check in the repo and tracker, not the demo

Ask for read access to the repository and the ticket board. If the engagement did not give you that from day one, that itself is the finding, and you should fix it this week regardless of what else you learn.

![How to Know If Your AI Feature Build Is Actually On Track](/images/blog/ai-feature-build-progress-check/1.jpg)

**1. Commit cadence against the plan.** Not volume. Shape. Pull up the commit history and look at which parts of the system have been touched in the last three weeks. On a healthy build at week six you will see commits spread across the retrieval or extraction logic, the data layer, tests, and infrastructure. What worries me is a history where everything recent sits in the UI and the prompt file, and the integration directory has not changed since week two. That pattern says the engineer has been making the demo better rather than making the system real. Also check for a wall of commits the day before each status call. Work that materialises in 36-hour bursts around demos is work shaped by demos.

**2. Whether an eval set exists yet.** This is the single highest-signal check, and anybody can run it. Search the repo for a test directory containing labelled examples: a JSONL file, a CSV, a fixtures folder with expected outputs. For an LLM or extraction feature at week six there should be something, even if it is forty hand-labelled cases and a script that scores them. If the only tests are unit tests on the HTTP handlers, nobody has measured quality yet, and nobody knows whether the demo output is representative or lucky. That is the gap I describe in [the continuous eval loop nobody runs](/en/blog/llm-evaluation-production-continuous-eval), and arriving at week ten without an eval set means the last two weeks become guesswork about whether it is good enough to ship.

**3. PR review history.** On a one-person build there are no second reviewers, which is fine, but there should still be pull requests with descriptions, or at minimum commit messages that say what changed and why. Open the last five. If the descriptions read "fixes", "wip", "update prompt", you have no written trail of the build, and a trail is what you would need if you ever had to hand this to somebody else. On a two or three person build, check whether reviews are real or rubber stamps approved four minutes after opening.

**4. What is stubbed versus built.** Grep the codebase for `TODO`, `FIXME`, `mock`, `hardcoded`, `NotImplemented`, and `XXX`. Then ask the engineer to walk you through every hit, grouped by whether it is intentional (scheduled for week nine, tracked in a ticket) or forgotten. Intentional stubs with tickets are a sign of a plan. A dozen stubs nobody has a ticket for is the actual status of the project, and it is usually quite different from the status on the call. Pay specific attention to anything stubbed on a write path: if the feature is supposed to create records, send emails or update a CRM and that call is still mocked, the risky half of the build has not started.

**5. Documented decisions since kickoff.** Every AI build makes decisions in the first six weeks that are expensive to reverse: chunking strategy, embedding model, whether retrieval runs per-query or per-session, where state lives, what happens on a provider timeout. Ask where those are written down. An ADR folder, a decisions page, even a running markdown file is fine. If the answer is "it is in my head" or "it came up on a call", you are paying for architecture that exists in one person's memory. The [four architecture decisions worth making first](/en/blog/ai-feature-architecture-decisions) are the ones I look for by name.

## Three questions to put in writing

Put these in an email or a shared doc, not on a call. Written answers take longer and are more honest, and you want the paper trail before the next invoice.

**"Which parts of the demo are real and which are stubbed or hardcoded, listed component by component?"** A good engineer answers this in ten minutes with a short list, because they already know. A long delay or a reframing of the question into "it is all real, it just needs polish" is the answer.

**"What is the one thing most likely to blow the remaining schedule, and what have you done to reduce it?"** Every build has one. At week six a competent engineer will name it immediately: the customer's SAP export is undocumented, the latency budget is tight for the streaming UI, the volume of edge cases in the source documents is worse than the sample. Someone who says there is no significant risk left at week six either has not looked or is managing you.

**"How will we measure whether the output is good enough to ship, and what is the number today?"** This is the one that separates a build from a prototype with momentum. If there is no number yet and no plan to get one, your acceptance criteria will be settled by argument in week eleven, which is the exact fight [acceptance criteria exist to prevent](/en/blog/ai-feature-acceptance-criteria-contract).

## Normal week-six friction versus a build that is off course

Not every bad sign is a bad sign. Builds are lumpy, and mid-build is when the optimistic plan meets the actual data.

Normal: a week lost because the client's API documentation was wrong and the engineer had to reverse-engineer the payload. Normal: the retrieval approach from week two was replaced because it did not hold up on real documents, and there is a written reason. Normal: scope has shifted because something you asked for turned out to be harder than it looked, and you got told about it with a time estimate. Normal: accuracy is lower than hoped and there is a list of specific causes. Normal: the engineer is grumpy about a dependency.

Off course: the plan has not changed since kickoff, and neither has the confidence. Nothing has been discovered, which almost always means nothing has been tested against reality. Off course: every problem is attributed to something outside the build (the model, the API, your data) with no accompanying change in approach. Off course: scope has grown and nobody priced it, which quietly turns into the [scope creep conversation](/en/blog/ai-feature-build-scope-creep) you will have at the worst possible moment. Off course: you ask the same question two weeks apart and get the same answer with the same remaining-weeks estimate, which is the clearest build milestone red flag there is. A schedule that never moves is not a stable schedule. It is one nobody is tracking.

## What a healthy week-six update actually looks like

For contrast, here is the shape of a mid-build update I would be happy to receive as a buyer. It is usually two paragraphs and a list, sent before the call rather than performed during it.

It names what got finished and what it cost in days against the estimate. It names what moved and why, with the reasoning rather than just the outcome. It gives one quality number, however rough, with the method next to it: "retrieval hits the right document in 83 of 100 labelled queries; the 17 misses are mostly multi-part questions, which is next week's work." It lists what is still stubbed and when each stub gets filled. And it ends with the open decisions that need the buyer, not the engineer, to settle.

Nobody writes that unprompted on the first build together. Ask for it in that format after your AI build status check, and you will have a far better signal for weeks seven through twelve than any screen share.

## If you find a gap, do not blow up the schedule

The instinct when the repo contradicts the demo is to escalate: pause payment, demand a replan, bring in a second opinion loudly. That usually costs you more than the gap did. The engineer goes defensive, the next three weeks go into producing reassurance instead of code, and you still do not have an eval set.

What works better is to fund one week of catch-up explicitly. Agree that week seven goes to the three things the check surfaced, typically the eval set, the real integration replacing the stub, and a written decision log, and that the week-eight milestone shifts accordingly. Pay for it. You are buying back the ability to know where you are, and on a twelve-week build one week is a cheaper correction than discovering the same gap in week eleven, when the only remaining options are shipping something unmeasured or [taking the project over from scratch](/en/blog/ai-feature-build-takeover-stalled-project).

If the engineer resists giving you repo access, cannot produce a stub list, and has no quality number at week six, the gap is not technical. That is the fixed-price AI project risk nobody writes into the contract, and it is worth a hard conversation this month rather than next quarter.

When I run a Full Build, six to twelve weeks end to end, the week-six artefacts above are part of the engagement rather than an extra: the eval set, the decision log, and a number you can check without taking my word for it. If you want a second pair of eyes on a build already in flight, that is what the [services page](/en/services) covers, and the [contact page](/en/contact) is the fastest way to get an hour on it.
