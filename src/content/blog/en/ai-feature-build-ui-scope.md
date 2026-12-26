---
title: "AI Feature UI Scope: The Line Your Vendor Quote Hides"
description: "Most AI vendor quotes skip the ai feature ui scope entirely. Here are five interface decisions that quietly break adoption after launch."
published: "2026-12-26"
tags: ["AI feature development", "UX voor AI", "projectscoping", "LLM producten", "softwareadvies"]
ogImage: "/images/blog/ai-feature-build-ui-scope/cover.jpg"
primaryService: "ai-features"
---
The frontend is the cheap part of an AI feature build. That assumption sits underneath almost every quote I get asked to review, and it is wrong in one specific, expensive way: the **ai feature ui scope**, meaning everything the user sees while the model is thinking, unsure, or wrong, never shows up as a line item. Three vendors write some version of "model integration and backend: 5 weeks, retrieval and evals: 3 weeks, infra and deploy: 2 weeks, frontend: 1 week", and that last line is not an estimate. It is a placeholder for decisions nobody has made yet.

Those decisions are product logic wearing a frontend costume. They determine whether your shipped feature gets used or gets quietly abandoned by week three, which is a different outcome from "the model performs well". I have been handed features that passed every eval they were given and still felt broken to the people who had to use them, because the interface made the model look confused when it was fine, and confident when it was guessing.

What follows is the pattern I keep correcting: five mistakes in how interface states get scoped, and what each one costs when you discover it after launch instead of before signature.

## The AI feature UI scope your vendor quote is hiding

Ask any of your three vendors one question: which of these did you price, and where is it in the quote. Streaming and progress states. A confidence or provenance signal. Feedback capture that writes somewhere useful. Error and fallback behaviour per failure class. Perceived latency work. If the answer is "that's in the frontend week", you have found the gap. If the answer is "that's design's job", you have found a bigger one, because design cannot specify a confidence signal without knowing what the model actually produces.

The reason this happens is not laziness. Engineers scoping an AI build are genuinely busy with the hard parts: retrieval quality, chunking, tool calling, cost per request, the deploy. The interface states feel like the part that happens at the end, after the real work. But each of the five below needs a backend contract, which means it needs to be decided in week one or two, not week nine. By the time someone notices, the API shape is already wrong for it, and now you are paying for a change that would have been free. I wrote about the seven layers a full build actually contains in [a previous piece on build scope](/en/blog/full-ai-feature-build-scope-cost); this is a closer look at the one that gets folded into a single week.

## Mistake one: treating streaming as a presentation choice

The quote says "chat UI with streaming responses" and everyone nods, because streaming looks like a rendering detail. It is not. Streaming is a commitment about what happens to a half-finished answer.

![AI Feature UI Scope: The Line Your Vendor Quote Hides](/images/blog/ai-feature-build-ui-scope/1.jpg)

Decide these before the API is written. Does the stream render as plain text or as structured output that cannot be parsed until it closes? If the model streams markdown with a table or a citation block, the UI shows broken syntax for two seconds unless you buffer at the right boundary. What happens when the connection drops at token 400 of 900? Does the user keep a half-answer with no indication it is half, or does it clear? Can they stop generation, and if they stop, does the partial answer stay in the conversation history that gets sent back with the next turn? That last one is a correctness question, not a styling question, and I have seen it silently poison multi-turn conversations.

Then there is the case where nothing streams because nothing has started yet. Retrieval, reranking, and a tool call or two can run for several seconds before the first token exists. A spinner over all of it tells the user nothing and reads as a hang. Showing the actual steps ("searching 1,200 policy documents", "reading 4 sources") costs you a progress event channel from the backend, and that channel either exists in the architecture or it does not. Adding it later means touching the request handler, the transport, and the client. Streaming UI for AI output has three or four well-known production failure modes beyond this, and I went through them in [the piece on frozen chats](/en/blog/llm-streaming-response-failures-production).

**The fix:** scope streaming as a backend event contract plus a client state machine, with the partial-failure and cancel paths written down. In a six-to-twelve-week build that is a handful of days, not an afternoon.

## Mistake two: shipping a confidence number nobody designed

The second mistake is subtler and more damaging. Someone decides the feature should "show confidence", the backend exposes a number, and the UI renders it as a percentage or a coloured badge. Now you have shipped a claim you cannot defend.

A token-probability-derived score is not a probability that the answer is correct. Retrieval similarity is not confidence either. If you put "87%" next to an answer, users will calibrate against it within a week, and the first time an 87% answer is flatly wrong, they stop trusting the number and then the feature. In my experience the useful signal is almost never a number. It is provenance: which documents this came from, how recent they are, and whether the system found anything relevant at all. A user who can see that the answer rests on a policy PDF from 2021 makes a better judgment than one reading a badge.

So the design question comes first: what decision is this signal supposed to help the user make? Then the backend question: what can we actually produce that supports that decision? Citations with hover previews need chunk-level provenance carried through the whole pipeline. A "low relevance, answer with care" state needs a retrieval score threshold that somebody tuned against real queries. A hard refusal when nothing relevant was found needs a route that bypasses generation entirely. Each of those is a different backend shape, which is why this belongs in the [architecture decisions you make first](/en/blog/ai-feature-architecture-decisions) rather than in the frontend week.

**The fix:** pick the weakest honest signal you can support, show it as provenance rather than a score, and make "I don't have a good source for this" a first-class state in both the API and the UI.

## Mistake three: planning to add feedback capture later

Every build plan includes "we'll gather user feedback and improve the prompts". Almost none of them include the interface that captures it, the schema that stores it, or the path from stored feedback into an eval set. So feedback arrives as Slack messages and support tickets, somebody screenshots a bad answer, and three weeks later nobody can reproduce it because the prompt version, the retrieved chunks, and the model snapshot were never attached to the output.

A thumbs-down button is worthless on its own. A useful one captures the trace ID, the prompt version, the retrieved context, the model and parameters, and a short reason the user picks from a list you wrote based on the failure modes you expect. That gives you something you can replay. In production builds I treat this as the pipeline that feeds the next eval round, because the gap between a green eval suite and actual user complaints is where most AI features rot. I have written about [that gap specifically](/en/blog/llm-eval-pass-rate-user-complaints-gap), and the honest version is that you cannot close it without capture built into the interface.

This is also the cheapest part of a human in the loop UI to get right early and the most annoying to retrofit, because retrofitting means adding trace correlation to code paths that were never instrumented.

**The fix:** one feedback component, a structured reason set, a storage schema with the full trace, and a documented path from flagged outputs into the eval set. Build it in the same sprint as the first working answer, not in the last one.

## Mistake four: one error state for five different failures

"Something went wrong, please try again" is what you get when the interface treats every failure as the same event. In production they are not the same at all, and the right user-facing behaviour differs for each.

- **Rate limited or capacity exhausted.** Retryable, often within seconds. The UI should retry with backoff and say it is retrying, not fail.
- **Provider outage.** Not retryable on the same route. If you have a fallback model, the user should get a working answer, possibly with a quality note. If you do not, say so plainly and give them the non-AI path.
- **The model returned unusable structure.** Your parser failed. One silent repair attempt, then a clear failure. Never render a half-parsed object.
- **Guardrail or refusal.** The system declined on purpose. Telling the user "an error occurred" here is a lie that generates a support ticket.
- **No relevant source found.** Not an error at all. It is a legitimate answer that most interfaces have no state for.

Each of these needs its own copy, its own retry policy, and a decision about whether it escalates to a human. If your feature has a handoff path, the moment of failure is exactly where it matters, and getting it wrong is the difference between a recovered interaction and a lost one. I covered the mechanics of that in [the chatbot escalation piece](/en/blog/ai-chatbot-escalation-human-handoff).

**The fix:** a failure taxonomy agreed with the client, mapped to concrete UI states and retry behaviour, written during scoping. It takes an hour in a meeting and saves a week of post-launch patching.

## Mistake five: optimizing the seconds you cannot remove

Teams spend weeks shaving p95 latency and zero hours on how the wait feels. Both matter, and only one of them is cheap.

Some latency is structural. A RAG answer over a decent corpus with a reranker and a frontier model is not going to return in 300 milliseconds, and no amount of caching changes that for a cold query. What you can change is when the user sees the first sign of life. Time to first token is the number that governs perceived speed, and it is usually improvable independently of total duration: start streaming the acknowledgement before retrieval completes, render retrieved sources as they arrive, show the tool call in progress. Optimistic rendering of the user's own input, immediately, costs nothing and removes the worst dead moment in the interaction.

The other half is placement. A four-second wait inside a flow the user initiated deliberately reads very differently from a four-second wait blocking a page they expected to load. Sometimes the fix is to move the AI work off the critical path entirely and deliver it asynchronously, which is an architecture decision disguised as a UX one. Before you optimize anything, find out where the time actually goes; [a proper latency audit](/en/blog/llm-latency-audit-production) usually relocates the problem.

## Where this lands in a six-to-twelve-week scope

Added up, the five states are roughly one to two weeks of real work in a full build, spread across the timeline rather than parked at the end. The streaming contract and the confidence decision land in the first two weeks because they shape the API. Feedback capture lands alongside the first working output. Error taxonomy lands before the first real user touches it. Perceived latency lands once you have measurements worth acting on.

Skipped, it costs more than that, and not in a straight line. You pay for it in a retrofit that touches the request handler and the client, in an eval set you cannot build because nothing was captured, in support tickets generated by one honest refusal dressed as an error, and in adoption numbers that look like a model problem and are not. That last one is the expensive failure, because teams respond to it by swapping models, which does nothing.

When you compare your three quotes, the question is not who priced the model work cheapest. It is which of them wrote down what the user sees when the model is slow, unsure, or wrong. If none did, ask all three to price it, and watch how the gap between the quotes changes. The scoping piece on [getting a pilot to actually ship](/en/blog/ai-pilot-to-production-scoping) and the [agency versus freelancer comparison](/en/blog/ai-feature-mvp-netherlands-build-options) both come at the same problem from the commercial side.

A Full Build is six to twelve weeks with one senior engineer owning the AI feature and the product around it end-to-end, which includes every state above rather than a generic frontend line. If you are holding quotes and want to know what the silence in them will cost, the [services page](/en/services) has the scope and you can reach me on the [contact page](/en/contact).
