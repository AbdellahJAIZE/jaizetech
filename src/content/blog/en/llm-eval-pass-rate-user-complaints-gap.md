---
title: "The Eval Pass Rate Gap: Why Green Evals Still Miss Complaints"
description: "Your evals pass but tickets pile up. Learn how to find and close the eval pass rate gap between your test suite and real production complaints."
published: "2026-12-13"
tags: ["LLM evaluatie", "eval pass rate gap", "AI monitoring", "production hardening", "RAG evaluatie"]
ogImage: "/images/blog/llm-eval-pass-rate-user-complaints-gap/cover.jpg"
primaryService: "hardening"
---
Start with a question you can answer this afternoon, without buying anything: of the last twenty complaints about your AI feature, how many have a matching case in your eval set? Matching, not merely similar: same input shape, same user intent, same expected outcome. If the answer is zero, or nobody can tell you, the eval pass rate gap is already measurable and you can describe it to the budget committee before they describe it to you.

A green dashboard next to a full complaint queue tells you something quite precise about what you chose to measure, which is why I treat it as a diagnostic rather than a contradiction. Somewhere between the eval set, the metric definitions and the product surface, the thing you score and the thing users react to have drifted apart. That drift has a small number of likely causes, and they are cheap to tell apart.

I run this diagnostic at the start of most hardening engagements where the team has already done the hard work of building evals. Nobody did it wrong. The loop they built answers one question well, and they are now being asked a different question.

## If the evals are green, why is the support queue still full?

There are four explanations, and in my experience they show up in roughly this order of frequency.

The eval set is sampling different traffic than production sees. The metric being scored sits on a different dimension than the one users are upset about. The model is right and the product around it is wrong. Or complaints live in a tool that never touches the eval set, so nothing the users say has ever become a test case.

Before you theorise, do the join. Pull the last 50 tickets and Slack complaints about the feature, and for each one write down the actual user input if you can recover it, the response, and in one short phrase what the person was annoyed about. Then put that list next to your eval set. Most teams discover within an hour that the two documents describe different products. That exercise costs half a day and it reframes the whole conversation, because the question stops being "are our evals broken" and becomes "which of these four things is it".

## Is your eval set still describing today's traffic, or last quarter's?

Eval sets are born curated. Someone sat down during the pilot, wrote 120 representative questions with gold answers, and that file became the ship gate. It was representative of the pilot. Production then did what production does: real users arrived, pasted entire email threads into a box designed for a sentence, asked follow-up questions that depend on turn three, switched between Dutch and English mid-conversation, uploaded a scan instead of typing, and asked things the pilot users never thought to ask.

![The Eval Pass Rate Gap: Why Green Evals Still Miss Complaints](/images/blog/llm-eval-pass-rate-user-complaints-gap/1.jpg)

AI eval set drift is measurable without much machinery. Embed a week of production inputs and embed your eval inputs, then for each production query find its nearest eval neighbour and record the distance. The number you want is the share of production traffic with no close neighbour at all. When I do this on a feature that has been live for six months against an eval set frozen at launch, somewhere between a third and half of real traffic typically has no representative in the eval file. Those requests never failed your evals; they were never eligible to be scored in the first place.

Two specific blind spots are worth checking by hand, because distance metrics hide them:

- **Multi-turn.** Single-turn eval cases cannot catch an assistant that answers turn one correctly and then loses the thread on turn four. If production is a chat and your evals are a quiz, you are not testing the product.
- **Input length and format.** A 4,000-token pasted contract behaves nothing like a 12-word question, and if every eval case is short, [context window overflow](/en/blog/context-window-overflow-production) never appears in your results.

## Are you scoring what the model got right, or what the user wanted?

The second cause is metric mismatch, and it is the one teams find hardest to accept because the metrics are genuinely good ones. Faithfulness, retrieval recall and answer correctness are the right place to start, and I have written a whole piece on [which retrieval and generation numbers to score](/en/blog/rag-evaluation-metrics-production). The problem is that user complaints are rarely phrased in those terms.

Go back to your list of 50 and classify what people actually said. The categories that keep appearing are refusal ("it won't answer a reasonable question"), tone and register ("it talks to our clients like a help centre"), verbosity ("I asked for a date and got five paragraphs"), formatting ("the output breaks when I paste it into the CRM"), and speed ("I gave up waiting"). Factual accuracy is on that list too, but it is rarely the top entry once a RAG pipeline has been through a correctness pass.

Refusal deserves separate treatment because it is invisible by construction. Correctness scoring waves it through, since nothing in a refusal is false. Faithfulness waves it through as well, because a declined answer cannot contradict its sources. Meanwhile the user reads a polite paragraph declining to help with the exact thing your product exists to help with, and files a ticket. I have described how to instrument this in [the over-refusal metric nobody tracks](/en/blog/llm-over-refusal-production), and the short version is that you need a held-out set of legitimate-but-sensitive requests scored on whether the system answered at all.

Your LLM evaluation metrics in production should be weighted by what users escalate, not by what is easiest to score. If 40% of complaints are about tone and zero percent of your eval suite scores tone, a 97% pass rate can be entirely accurate and still tell you nothing you need.

## Could the model be correct and the product still be wrong?

Yes, and this is where I spend more hardening time than people expect. The model generates a correct, well-sourced, appropriately-toned answer, and the user still has a bad time:

- The first token arrives after nine seconds, so the user hits send again, and now two requests are in flight. A [latency audit](/en/blog/llm-latency-audit-production) usually finds that the model is not the slow part.
- The stream dies at 80% and the UI shows a half-sentence with no error state, which reads as a broken product rather than a network event. The [three bugs behind every frozen chat](/en/blog/llm-streaming-response-failures-production) all live on your side of the wire.
- The citation link renders, but it points at a document the user's role cannot open.
- The answer is right and the user is not permitted to act on it, so the whole interaction was a detour.

No eval harness that calls the API directly and scores the returned string will ever see any of this. The failure happens at a boundary your evals do not cross, which means you fix it by evaluating through the same path the user takes, at least for a small smoke suite, with the frontend contract and the auth context included.

## Where does a complaint go after someone reads it?

In most teams, a support agent reads it, applies a macro, closes the ticket, and tells a colleague in Slack that "the AI is being weird again". Engineering hears an aggregate sentiment and no cases. That broken user feedback loop carries the worst compounding cost of the four causes, because it keeps every other cause invisible for months.

What a working loop needs is boring and specific:

1. **A trace ID in the UI.** Every AI response carries an identifier the user or agent can quote. Without it you cannot reconstruct what actually happened, which is the point of [production observability](/en/blog/llm-observability-production-monitoring) in the first place.
2. **A complaint taxonomy with six to eight tags**, derived from your real tickets rather than invented in a meeting. Support picks one when they close the ticket. This is what turns AI monitoring complaints from anecdote into a weekly distribution you can watch.
3. **A triage slot.** Thirty minutes a week where someone looks at the tagged cases, picks the ones that represent a class rather than an individual, and promotes them into the eval set with an expected outcome written down.
4. **Regression protection.** Promoted cases become permanent. They run against every prompt change, which is only possible if you have [prompt versioning with regression testing](/en/blog/prompt-versioning-regression-testing) wired in.

The loop is the part the [continuous eval pipeline](/en/blog/llm-evaluation-production-continuous-eval) was always supposed to feed. Plenty of teams build the pipeline and never connect the input side to the people who hear from users.

## What closes the eval pass rate gap in a hardening sprint, not a rebuild?

Nothing here requires a new model or a new vendor, which is why this work fits in weeks rather than quarters. The sequence I use: sample a week of real production traffic and rebuild the eval set from it, keeping the old curated cases as a subset rather than the whole; re-weight the scored dimensions against the actual complaint distribution, which usually means adding refusal rate, response length and a tone rubric; extend a small part of the suite to run through the real product path so latency and streaming failures are in scope; then wire the trace ID, the tags and the weekly triage so the set keeps refreshing itself after I leave.

Done looks specific. The pass rate drops, often sharply, on the first run against refreshed data. That drop is the gap finally becoming visible, and it is the most useful number you will take into the budget review, because it arrives with a ranked list of what to fix and an eval suite that will prove when each item is fixed.

If your evals pass and your users disagree, that is what a three to six week Production Hardening engagement is for: refreshing the eval set from real traffic, re-weighting metrics toward what people actually escalate, and connecting complaints back into the loop. The scope is on the [services page](/en/services), and if you want to talk through which of the four causes you are looking at, [get in touch](/en/contact).
