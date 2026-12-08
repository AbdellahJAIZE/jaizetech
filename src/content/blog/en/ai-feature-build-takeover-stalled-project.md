---
title: "AI Build Takeover: Why It Reprices From Zero, Not Half"
description: "An AI build takeover isn't half a project finished at half the cost. Here's the audit and pricing logic that actually holds up."
published: "2026-12-08"
tags: ["AI build takeover", "RAG", "AI engineering", "technical due diligence", "software handover"]
ogImage: "/images/blog/ai-feature-build-takeover-stalled-project/cover.jpg"
primaryService: "ai-features"
---
A takeover usually arrives as three artefacts: a GitHub invite, a Notion page whose last edit is four months old, and a deploy running from a branch nobody can name. Say the original pitch was a support assistant over 40,000 internal documents, the invoiced total has already passed the quote, and the last three weeks produced no commits. The founder forwarding me that repo wants one answer: finish this, or bin it? An AI build takeover is the only kind of full build where the first two weeks produce no new features at all, and pricing it as a shorter greenfield project is how the second attempt fails the same way the first one did.

The reason is not that inherited code is always bad. Sometimes it is genuinely good. The reason is that a greenfield build starts with zero unknowns about itself, while a takeover starts with several dozen, and each one costs real hours to resolve. You cannot resolve them by reading faster.

What follows is the sequence I run on a half-built AI feature, written as the mistakes buyers make at each step, because the mistakes are far more consistent than the codebases.

## The repo you inherit is not the repo you were pitched

The common mistake is treating the demo video as evidence of what exists. It is evidence that one path through the system worked on one machine on one day. In a stalled build, that path is usually narrower than anyone realised: retrieval over a few hundred hand-picked documents instead of the full corpus, a prompt pasted into a string literal with three commented-out variants above it, and the document set loaded from a local folder that exists in no deployed environment.

Before forming an opinion, I measure the shape of the project. Commit history tells you whether this was continuous work or four weekend sprints with two-month gaps. The ratio of application code to test code tells you what the previous builder considered done. A search for the model name across the repo tells you how many places make LLM calls, which is almost never one. Whether an eval set exists anywhere, in any format, including a spreadsheet, tells you whether quality was ever a measured property or just a feeling.

The fix is to turn the first week into an inventory rather than a diagnosis. Walk the [seven layers a full AI feature build actually contains](/en/blog/full-ai-feature-build-scope-cost) and mark each one present, partial or absent, with the evidence you used. That document, not the previous vendor's status report, becomes the baseline for everything that follows.

## "40% done" is a number nobody can defend

Every abandoned AI project I have been asked to look at came with a completion percentage, and in every case the number described features demonstrated, not layers shipped. The founder heard 40% and reasonably assumed 60% of the money and time remained. What 40% actually meant was that retrieval and the chat UI were close to finished and nothing else had started.

![AI Build Takeover: Why It Reprices From Zero, Not Half](/images/blog/ai-feature-build-takeover-stalled-project/1.jpg)

The distribution is remarkably stable. Happy-path retrieval, the prompt, and the front end usually sit between 70% and 90%. Per-tenant access scoping, cost controls, structured error handling, retries against provider failures, observability, a repeatable deploy, and the refresh job that keeps the index from going stale usually sit at zero. None of those were hidden from the buyer. They were simply never in the conversation, because demos do not show them and milestone calls were organised around visible features.

So replace the percentage with a capability list and force binary answers. Can a second tenant use it without seeing the first tenant's documents? Can you tell what yesterday cost? Does the index update when a source document changes? If the answer involves the word "mostly", write zero. This is the same arithmetic that makes a stalled pilot look like a model problem when it is [a governance gap instead](/en/blog/ai-pilot-purgatory-why-pocs-stall), except here somebody has already been paid.

## Do the access and credentials audit before you read a line of code

The mistake here is sequencing. Technical review feels urgent, so it starts while access is still half-granted, and three weeks later you discover that the thing you have been improving runs on infrastructure you do not control. Switching AI vendors mid-project is primarily an ownership problem, and ownership problems get harder the longer the old vendor has moved on.

The inventory I want completed on day one, in writing:

- **Cloud and hosting**: which accounts, which billing owner, whose credit card. Is the project inside the client's organisation or the builder's personal account?
- **Model provider**: whose OpenAI or Anthropic organisation makes the calls, which rate limit tier it sits on, and who can see usage. If the vendor's account is in the path, your customer data flowed through a contract you never signed, which matters for [the GDPR read on sending company data to a model provider](/en/blog/company-data-openai-gdpr-netherlands).
- **Data stores**: database, object storage, vector index. Managed by whom, backed up where, restorable by you today.
- **Code and CI**: repo ownership, who holds admin, where deploy secrets live, whether CI can run without a token tied to one person's account.
- **Integrations**: OAuth apps and webhooks registered under a personal developer account are the single most common landmine. The feature keeps working until that account is deleted.
- **DNS and domains**: registrar access, and who can change a record at 2am.

Rotate every credential you inherit, and do it while the previous builder still answers email. A friendly handover call where you ask them to transfer an OAuth app takes twenty minutes. The same task after the relationship has cooled can take a month, or require rebuilding the integration from scratch.

## Three inherited decisions you now own

A takeover is not a blank page, and pretending otherwise produces a build that fights itself. Three decisions were made before you arrived, and whoever takes over owns them whether or not they agree.

**The retrieval and chunking design.** Chunk size, chunk boundaries, metadata attached at ingest, and the embedding model are one decision, not four. Changing the embedding model means re-embedding the whole corpus and rebuilding the index, which is cheap for 2,000 documents and a scheduled project for 400,000. Changing chunk boundaries invalidates any quality measurement taken before the change. Decide in week one, because it gets more expensive every week you build on top of it.

**The orchestration framework.** If the previous builder wrapped everything in an agent framework, you inherit its control flow, its retry semantics and its debugging ergonomics. Migrating is a real project, as anyone who has moved a working agent between frameworks knows. Keeping it is often correct. Keeping it by accident, because nobody asked, is how you end up unable to explain a production incident.

**The tenancy and data boundary.** Whether isolation was designed into the schema and the retrieval filter, or added later as a WHERE clause somebody has to remember, determines how much of the remaining work is safe to touch. Retrofitting isolation hits ingest, retrieval, caching and logging at once, and it is [where RAG systems actually leak](/en/blog/multi-tenant-ai-feature-data-leaks).

## Why an AI build takeover reprices from zero instead of halving

Buyers expect the remaining 60% to cost 60% of the original quote. It rarely does, for reasons that have nothing to do with opportunism.

Discovery is new work. Nobody paid for it the first time because there was nothing to discover. Undoing is work too: deleting a half-finished caching layer takes longer than never writing one, because you have to understand it before you can safely remove it. Untested code sits on the liability side of the balance sheet rather than the asset side, since every line you keep is a line you will be asked to defend when it misbehaves. And the most valuable thing the previous builder produced was context, which left with them and is not in the repo.

The honest framing is that a takeover is a full build with a different first fortnight: six to twelve weeks total, the first one to two spent on inventory, credentials and the three decisions above. There is a real upside, though, and it deserves saying out loud. The product requirements are no longer guesses. Someone has seen the feature, used it, and complained about specific things. That feedback is expensive to buy and you got it free, which is also why any new requests arriving alongside the takeover should be priced [as change rather than as inclusion](/en/blog/ai-feature-build-scope-creep).

## The test that decides continue or rebuild

Most continue-or-rebuild calls get made on code aesthetics, which is a terrible signal. Tidy code can be unshippable and ugly code can be perfectly serviceable. What actually decides it is reproducibility without the author.

Three gates, in order:

1. **Clean clone to running locally inside one working day**, documented by you as you go. If it takes longer than that, the cost repeats for every future engineer.
2. **A fixed input set, run twice, scored.** Fifty real questions with expected answers is enough to start. This gate fails in two distinct ways: the quality is unacceptable, or the code has no seam that lets you call the pipeline without the UI.
3. **Change one thing and see what breaks.** Swap the model or edit the prompt, rerun the set, and check whether you can tell the difference.

That seam is the whole game, and it is usually a fifty-line addition:

python
def answer(question: str, tenant_id: str) -> Answer:
    """The only interface an eval harness needs."""
    docs = retrieve(question, tenant_id)
    return generate(question, docs)

for case in load_golden_set("eval/cases.jsonl"):
    result = answer(case.question, case.tenant_id)
    record(case.id, result, score(result, case.expected))

If you cannot write that function against the inherited code because retrieval and generation only exist inside a request handler, you have found the real finding of the AI feature handover audit. My rule: if the system runs and can be instrumented within a week, continue. If it cannot run without the original author, the code is not an asset, and you rebuild the parts you cannot reproduce while keeping the schema, the prompts, the eval cases and the hard-won integration knowledge. Those are usually the expensive artefacts anyway.

## Leave a handover the next owner could use

The last mistake is finishing the build the way the previous person did. A clean close means accounts in the client's name from day one rather than transferred at the end, an eval suite running in CI, a runbook written by someone who was not there when it was built, decisions recorded with dates and reasons, visible per-feature cost, and a named human who owns it by month four. That last point is the one teams skip, and it is why [the maintenance question deserves an answer before launch](/en/blog/ai-feature-maintenance-after-handover) rather than after the first incident.

If you are holding a stalled build and deciding between finishing and restarting, the Full Build engagement is exactly this: six to twelve weeks with one senior engineer owning the whole thing end to end, starting with the inventory instead of with new features. The scope and the way we work are on the [services page](/en/services), and if you want a straight read on whether yours is worth continuing, [send it over](/en/contact).
