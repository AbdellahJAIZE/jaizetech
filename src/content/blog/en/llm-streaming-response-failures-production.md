---
title: "LLM Streaming Production Failures: 3 Bugs Behind Every Frozen Chat"
description: "LLM streaming production failures hide behind 200 status codes. Learn to spot client disconnects, timeouts, and provider cutoffs before they become support tickets."
published: "2026-12-09"
tags: ["LLM streaming", "production engineering", "AI reliability", "observability", "tool calling"]
ogImage: "/images/blog/llm-streaming-response-failures-production/cover.jpg"
primaryService: "hardening"
---
A stream that delivered 87% of its tokens is not an 87% success. It is a failure, and your HTTP metrics almost certainly logged it as a 200. Most LLM streaming production failures look exactly like that on a dashboard: the status code is written when the response headers flush, which happens before the model has produced a single token, so every chart built on status codes insists the request was fine while the user stares at a sentence that stops after "the refund has been".

Streaming is its own class of bug, separate from whether the model's answer was any good. Correctness lives in the content. Streaming lives in the delivery: an SSE or WebSocket connection held open across a load balancer, a proxy, a mobile network and a browser tab, any one of which can end the conversation without telling the other side why. Demos never surface this, because a demo is one tab on one wifi network talking to localhost.

Below are the mistakes I keep finding when a chat feature "freezes" in production, and the fix for each. They are mechanical, which is the good news. Unlike hallucination, this is engineering you can actually finish.

## Three LLM streaming production failures wear the same blank screen

Before you fix anything you have to tell these apart, because the correct response differs for each and they look identical from the user's seat.

**Client disconnect.** The browser tab went to the background and the OS suspended the socket, the user walked from wifi onto 5G, or they navigated away. Your server is still happily pulling tokens from the provider and writing them into a socket nobody is reading. The user's phone shows the last token it managed to receive.

**Infrastructure timeout.** Idle timeouts measure the gap between bytes, not total duration, so a steadily flowing stream usually survives them. The dangerous window is before the first token: retrieval, a long system prompt, a reasoning phase. AWS ALB's idle timeout defaults to 60 seconds, nginx `proxy_read_timeout` defaults to 60 seconds, and Cloudflare's proxy gives up at 100 seconds with a 524. If time-to-first-token on a heavy RAG turn creeps past the lowest of those, the hop closest to the user kills the connection and your application logs show nothing wrong at all.

**Provider-side cutoff.** The stream ends cleanly as far as the transport is concerned, but `finish_reason` is `length` because you hit `max_tokens`, or a content filter fired, or the provider emitted an error object mid-stream after already returning a 200. This is the nastiest of the three, because the text arrives looking finished and nobody validates it.

The fix is the same for all three and it is boring: a stream-level outcome record, written at the end of every stream, independent of HTTP status. Tokens emitted, byte count, `finish_reason` as reported by the provider, whether your own terminal event was sent, whether the client acknowledged it, time to first token, total duration, and which side closed the connection. Until that exists you are guessing, and the guessing is why three bugs get filed as one ticket. This is the streaming-shaped version of the gap I describe in [LLM observability in production](/en/blog/llm-observability-production-monitoring): the metrics you inherited from your web stack measure requests, and a stream is not a request.

## The tool call that streams half its arguments as valid-looking JSON

Providers stream tool call arguments as token deltas, same as text. You accumulate them per tool-call index and parse when you think you have the whole thing. That "when you think" is where the bug lives.

![LLM Streaming Production Failures: 3 Bugs Behind Every Frozen Chat](/images/blog/llm-streaming-response-failures-production/1.jpg)

Suppose a refund tool is being called and the stream dies partway through the arguments. You might be holding this:

json
{"order_id": "A-4471", "refund_amount": 24

That fails to parse, you catch the error, and you are fine. Now consider the same cut two tokens earlier:

json
{"order_id": "A-4471"}

Valid JSON. Parses without complaint. If `refund_amount` is optional in your schema, or you default it somewhere downstream, you have just built a side effect out of a partial tool call JSON fragment. I have seen the same shape with a `filters` object that arrived empty, which turned a scoped query into a full-table read.

The rule: parse success is not a completion signal. Execute a tool call only when the stream reported a terminal `finish_reason` of `tool_calls` (or your WebSocket equivalent) and the accumulated arguments validate against the full schema with required fields present. Treat an unterminated stream as zero tool calls rather than as however many you managed to assemble. Schema validation on the accumulated buffer is the guard, which is the streaming case of the problem in [structured output failures](/en/blog/llm-structured-output-failures-production), and the execution-ordering half of it overlaps with the [tool calling failures](/en/blog/llm-tool-calling-failures-production) nobody dashboards.

## Retrying a cut stream is sometimes worse than leaving it broken

The instinct after a cut stream is to retry, and for a read-only answer that instinct is right. Re-prompt, re-stream, the user gets a fresh response, you pay for the tokens twice. Annoying, not dangerous.

On a write path it is a different situation. If the stream was cut after the model emitted a complete tool call, and your executor ran it before the connection died, a retry produces LLM retry duplicate side effects: two refunds, two calendar invites, two emails to the same customer. The user saw an incomplete response and clicked the button again, so from their side this looks like one action.

What makes it hard to reason about is that you often cannot tell from the client whether the side effect committed. The connection carrying that information is the one that broke.

So separate the two retry domains explicitly. Text generation is retryable by default. Tool execution is retryable only through an idempotency ledger. Before you execute, write a row keyed on something stable across retries, typically `(conversation_id, turn_id, tool_call_id)`, with a status of `pending`, then flip it to `committed` along with the result. On a retry, look the key up first: `committed` means replay the stored result into the new stream instead of calling the tool again, and `pending` means a human or a reconciliation job decides, because you genuinely do not know whether the external system applied it. The provider's `tool_call_id` is usually stable enough to anchor this. If your framework regenerates ids on retry, derive your own hash from the turn, the tool name and the canonicalised arguments.

## The client has to know that "done" was never sent

Most streaming clients I open treat the end of the byte stream as the end of the answer. The reader loop exits, the typing indicator stops, the message gets marked complete and saved to history. That logic cannot distinguish a finished answer from an SSE stream interruption, which is exactly how truncated text ends up stored as a legitimate assistant message and later fed back as context.

Send an explicit terminal event and make the client require it:
event: token
data: {"seq": 412, "text": " refunded"}

event: done
data: {"seq": 413, "finish_reason": "stop", "usage": {"output_tokens": 413}}

The client's rule becomes: a message is complete only if a `done` event arrived with an acceptable `finish_reason`. No `done`, or `finish_reason: "length"`, and the partial text stays on screen marked incomplete with a retry affordance, and it is not written to history as a finished turn. Sequence numbers cost almost nothing and let you detect gaps from a proxy that buffered and dropped. While you are in there, send a heartbeat (an SSE comment line is enough) every 15 to 20 seconds during the pre-token phase so idle timeouts stop firing, and set `X-Accel-Buffering: no` with compression off on the stream endpoint, because a buffering proxy will happily hold your tokens and then hand them over in one lump.

## Backpressure, and paying for tokens nobody reads

The quieter cost problem: when the client disconnects, does your server abort the upstream provider request? In a lot of codebases the answer is no. The handler keeps draining the provider stream to completion, writing into a dead socket, and you are billed for every output token of an answer no human will ever see. On a long-form feature with flaky mobile clients that is real money, and it hides inside the general noise I wrote about in [LLM cost spikes](/en/blog/llm-cost-spike-production).

Wire cancellation end to end. The framework's disconnect signal should cancel the provider call, which in most SDKs means passing an abort signal or cancellation token rather than relying on garbage collection. Then decide what a slow consumer does to you. If you buffer unbounded per connection so a slow renderer cannot stall your event loop, memory becomes the limit on concurrency. If you do not buffer, one slow client applies backpressure all the way up to the provider connection. Pick one deliberately, bound it, and load-test with artificially slow readers instead of only fast ones.

## Resume, restart, or fail visibly

When you reconnect an AI stream in production you have three honest options, and the choice belongs to the turn type, not to a global config flag.

- **Resume.** The server keeps the tokens produced so far in a buffer keyed by turn id with a short TTL, the client reconnects with the last `seq` it saw, and the server replays from there. Best experience, most work, and it only functions if generation continues server-side after the client vanishes.
- **Restart.** Re-run the turn from scratch. Acceptable for read-only answers, with the caveat that non-deterministic output means the user may watch a different answer appear, and you pay twice.
- **Fail visibly.** Keep the partial text, label it incomplete, offer retry. This is the correct default for any turn that touched a write path, and the one most teams skip because it feels like admitting defeat.

Write that decision down per turn type before you touch the reconnect code. A stream that recovers in a way the user can see and understand is a logged, recoverable event. One that silently re-fires a side effect becomes a support ticket you cannot reconstruct afterwards, which is the same trap I describe in [your failover strategy is probably a retry loop](/en/blog/llm-provider-outage-failover-strategy).

If your chat feature is live and the frozen-UI tickets have already started, this is the territory [Production Hardening](/en/services) covers: three to six weeks adding the stream-outcome logging, the idempotency ledger, the terminal-event contract and the deploy-level timeout and cancellation controls that let it survive real networks. Send me the symptom and the stack through [contact](/en/contact) and I will tell you which of the three failures you are actually looking at.
