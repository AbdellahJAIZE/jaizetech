---
title: "Voice AI POC Audit: Why Your Pilot Hides the Real Ceiling"
description: "A voice ai poc audit stress-tests concurrency, barge-in, cost per call and compliance before you scale a phone pilot into real call volume."
published: "2026-12-09"
tags: ["voice AI", "POC audit", "telephony", "AI compliance", "call center AI"]
ogImage: "/images/blog/voice-ai-agent-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
Can anyone on your team say, without guessing, what happens on call number twelve when the first eleven are still in progress? That is the first thing a voice ai poc audit has to settle, and a pilot almost never settles it on its own, because pilots are run by people who place calls one at a time and listen to how good the agent sounds.

A phone pilot handling thirty real calls a week is genuinely useful evidence. It proves the prompt works, the voice is tolerable, the happy path closes. It proves close to nothing about three hundred calls a week, or about twenty simultaneous calls on a Monday after a marketing email goes out. Same codebase, different system.

What follows is the checklist I work through on a live phone pilot before anyone commits budget to scaling call volume. Most of it you can run yourself in a week. The goal is not a score out of ten. The goal is to name the component that hits its ceiling first, because that component decides your rollout plan, and it is rarely the model.

## What a voice ai poc audit measures that a demo call cannot

A demo call is one media session, one human, one network path, one tester who knows the script. Production is a media pipeline with at least five hops: carrier or SIP trunk, telephony provider, media server, speech-to-text, the model, text-to-speech, then the return path. Each hop carries its own concurrency limit, rate limit, failure mode and latency distribution. Answer quality is one factor among those, and in my experience it is not the factor that kills phone pilots.

So the audit measures the stack under load and under adversarial conditions rather than grading transcripts. Four things get instrumented first:

- p95 end-of-speech to first-audio latency at one call, at five, at ten, and at your target concurrency.
- which provider in the chain returns a 429 or refuses a session first, and what the caller hears when it does.
- what plays during a slow tool call: silence, a filler phrase, or the agent talking over the caller.
- where the pipeline drops audio instead of degrading it, since dropped audio is invisible in most dashboards.

I wrote up the failures that recur once these systems carry real traffic in [5 voice AI production mistakes that break real calls](/en/blog/voice-ai-production-hardening). The audit's job is narrower than that post: find which of those your pilot already has, with numbers attached, and rank them. The general shape of such a week, day by day, is in [inside a POC audit week](/en/blog/poc-audit-week-day-by-day).

## Check 1: the concurrency ceiling, and the component that hits it first

Write down the number of simultaneous calls your pilot survives. If nobody knows it, that is already a finding. Then measure it instead of reading it off the architecture diagram, because the real limit lives in whichever layer was provisioned most casually.

![Voice AI POC Audit: Why Your Pilot Hides the Real Ceiling](/images/blog/voice-ai-agent-poc-audit/1.jpg)

The usual suspects, roughly in the order I find them:

- **SIP trunk channels.** Carriers sell concurrent channels. Trial accounts often cap in the low double digits, and calls past the cap do not degrade, they fail to connect. The caller gets a busy tone and never appears in any dashboard you built.
- **Realtime API session limits.** Speech-to-speech endpoints carry per-organisation concurrency caps well below the requests-per-minute numbers people check. Hitting them mid-ramp looks like random connection failures, which is also the shape of the capacity problem I describe in [LLM API rate limits](/en/blog/llm-api-rate-limits-production).
- **Media server CPU.** Self-hosted WebRTC or SIP bridges do real work mixing and resampling audio. Latency rises on every live call at once, so the symptom reads internally as "the model got slower".
- **Your own tool backends.** Twenty concurrent calls polling an availability endpoint produce load the CRM sandbox never saw.

Run the ramp with recorded audio played into real calls, from one up past your target. You need the per-call latency distribution at each hop, not an average. Averages hide the calls where someone waited three seconds for the agent to start speaking, and three seconds of phone silence is where callers say "hello, hello", the voice activity detector fires on that, and turn-taking unravels for the rest of the call. The method is the one I use for [LLM latency audits](/en/blog/llm-latency-audit-production): instrument every hop, then watch which hop moves when load moves.

## Check 2: barge-in, where demos quietly cheat

Barge-in is what separates a phone agent from a voice-enabled IVR, and most pilots have it half built without knowing. Test it deliberately, because testers are polite and real callers are not. Four cases, each on a real handset over a real cellular connection, with the expected behaviour written down before you dial.

1. **Interrupt mid-sentence with a correction.** "No, Thursday, not Tuesday." The agent should stop audio within a few hundred milliseconds and truncate its own message history at the point the caller stopped hearing it. The common bug: audio stops, but the full intended response still lands in conversation history, so the model believes it said things nobody heard and reasons from there.
2. **Background speech.** A TV, a colleague, an open-plan office. If the agent cuts itself off because the detector fired on noise that was not the caller, the agent feels broken even though every transcript looks clean.
3. **The caller who pauses mid-thought.** "My customer number is, hang on, 4471." Endpointing tuned for snappy demos jumps into that gap and asks a question the caller is already answering.
4. **Several seconds of both ends talking.** The system either converges or deadlocks with each side waiting for the other. Worth knowing which, before a caller finds out for you.

Fixes here are configuration and state machine work rather than model work: endpointing thresholds, filler words handled separately from real speech, history truncated at the true interruption point, and one explicit rule for what plays during tool latency. Cheap once found, expensive to discover through complaints.

## Check 3: the call-minute bill nobody modeled

Voice bills per minute, and per minute compounds in a way per request does not. Build the model with four lines before you scale: telephony per minute, speech-to-text per minute, text-to-speech per character or per second of generated audio, and model tokens per turn times turns per call. Then add the line nobody includes, the audio your agent synthesises and the caller interrupts before hearing. You pay for that speech either way.

Three numbers decide whether scaling makes sense:

- **Average handle time, with the tail.** Pilots run short calls because testers are efficient. Pull the real distribution out of your pilot, including the twelve-minute outliers. A 20% rise in average duration is a 20% rise in three of your four cost lines.
- **Containment rate.** The share of calls the agent finishes without a human. It is the only number that converts into money, and pilots report it optimistically by counting "the agent answered" as success instead of "the task got done".
- **Cost per contained call.** A cheaper per-minute stack that talks for twice as long is not cheaper. I made the same argument about request-level billing in [LLM cost attribution per customer](/en/blog/llm-cost-attribution-per-customer), and voice is the sharper version of it.

Concrete per-minute and latency figures for specific stacks are in the [LiveKit, OpenAI Realtime, AssemblyAI and Cartesia comparison](/en/blog/voice-ai-b2b-livekit-openai-realtime-benchmarks). What an ai phone pilot audit adds on top is your numbers against your own call distribution, which is the version a finance lead will actually argue with.

## Check 4: the handoff that demos never show

Every voice pilot I have audited had a transfer-to-human path in the prompt. Maybe a third had one that worked outside office hours, and fewer carried context across the transfer. Five things to try on your pilot this week:

- Transfer while the agent is mid-sentence and listen to what the caller gets: a clean handoff, or a cut line and a hold tone that never resolves.
- Transfer when the queue is full and nobody picks up. A call dropped during escalation is the worst outcome the system can produce, and it is almost always unmonitored.
- Check what the human receives. If the agent collected a customer number and the agent collected the reason for the call, and the human still opens with "can I have your customer number", the caller spent four minutes for nothing.
- Pin down who decides to escalate. A model escalating on vibes is not a policy. Explicit triggers (two failed tool calls, repeated misunderstanding, detected distress, out-of-scope intent) are testable, and testable triggers can go into an eval set.
- Walk the after-hours path end to end. Pilots run during the day, and the first weekend of real volume is a poor moment to learn that the fallback number rings into nothing.

## Check 5: recording, consent, and the gap between pilot and policy

Two separate obligations get conflated here. Under the GDPR you need a lawful basis to record and store call audio and transcripts, you need to inform callers, and you need a retention period someone actually enforces, including for the audio sitting in your telephony provider's storage and in your speech-to-text vendor's logs. Separately, the EU AI Act's transparency duty means callers have to be told they are dealing with an AI system, and a human-sounding voice with a colleague-sounding name does not satisfy that.

Gaps I keep finding on pilots: recordings retained indefinitely because retention was never configured, transcripts living in a vendor dashboard that no processing agreement covers, audio routed to a US-hosted inference endpoint while the privacy notice promises EU processing, and no deletion path for the caller who asks for one. The [GDPR read on sending company data to OpenAI](/en/blog/company-data-openai-gdpr-netherlands) goes deeper on the transfer question. Close this before volume grows, because the remediation cost scales with the number of recordings you are already holding.

## What you should have on paper before the volume goes up

Run the five checks and you come out with a voice ai scaling checklist specific to your own stack: a measured concurrency ceiling with the limiting component named, latency per hop under load, a barge-in test report, cost per contained call at target volume, and the escalation and compliance gaps in priority order. With that in hand the rollout becomes a sequence of steps with gates, rather than one switch and a hopeful Monday, which is the approach I argue for in [an AI feature rollout plan](/en/blog/ai-feature-rollout-plan).

That week of measurement is exactly what a [POC Audit](/en/services) is: one week on your working pilot, a written report, a prioritised punchlist and a 90-day plan to get it to production call volume. If your voice agent is already taking real calls and the next decision is how far to open the tap, [get in touch](/en/contact) and we will find the ceiling before your callers do.
