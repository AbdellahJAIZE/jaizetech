---
title: "Internal AI Assistant Audit: What Rollout Hides From Pilots"
description: "An internal AI assistant audit catches permission leaks, stale policies, and ownership gaps that a department pilot's accuracy score never reveals."
published: "2026-12-10"
tags: ["interne AI-assistent", "RAG-beveiliging", "AI-audit", "toegangsbeheer", "AI-rollout"]
ogImage: "/images/blog/internal-ai-assistant-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
The number that usually arrives before a company-wide rollout is an accuracy figure. A pilot group in Legal or Operations used an assistant in Slack for six weeks, marked roughly four out of five answers useful, and leadership reads that as a green light. An internal AI assistant audit at that moment spends almost no time on accuracy. The pilot already proved the model can answer questions about documents it was handed. It proved nothing about whether the company can hand the same tool to 800 people whose document access differs from each other in ways nobody has written down.

That gap is structural, not sloppy. Pilot groups get picked because they are enthusiastic and because they work on the same things, which means they already share a Confluence space, a SharePoint site, a Drive folder. Retrieval over that corpus cannot leak between them, because there is nothing to leak. The day HR, Sales, a works council document and a contractor on a guest account land in the same index, every assumption the pilot validated quietly expires, and nothing in the pilot's metrics will tell you it happened.

So the useful audit before rollout hunts for the failures a single-department pilot is incapable of producing. In my experience three of them show up over and over.

## Ten users in one department proved the demo works, not that the company can use it

A department pilot answers one question well: do people get more value from asking questions in natural language than from searching. That is worth knowing, and it is the cheapest thing to find out. It is also close to the only thing a narrow pilot can establish with any confidence.

What stays untested is everything that only exists at company scale. Identity mapping between your IdP and the document stores. Permission changes that happen after ingestion. Documents that two teams maintain separately without knowing it. Questions phrased by someone outside the domain, who does not know the internal term for the thing they want and will accept whatever comes back because they have no way to judge it. The pilot group could spot a wrong answer instantly, because they wrote the source document. A sales rep asking about parental leave cannot.

This is the same failure shape I see in customer-facing tools, where [a support copilot pilot hides the launch risks](/en/blog/ai-support-copilot-poc-audit) rather than revealing them. Internal deployments make it worse, because internal readers trust internal systems by default and there is no paying customer whose security review would have forced the question.

## What an internal AI assistant audit checks that a department pilot never tests

The audit inverts the pilot's question. Instead of "does it answer well", it asks "under what conditions does it answer something it should have refused, and how would anyone find out". That turns into concrete work: tracing how a user's identity reaches the retrieval filter, reading the ingestion job's permission handling, building a denial test set, and sampling the corpus for duplicate and undated sources.

![Internal AI Assistant Audit: What Rollout Hides From Pilots](/images/blog/internal-ai-assistant-poc-audit/1.jpg)

None of that requires the rollout to happen first. All of it requires someone to read the code paths rather than the pilot report. A week is usually enough, because the findings are rarely exotic. They are the same half-dozen gaps in a different stack, which is why [the recurring POC audit findings](/en/blog/ai-poc-audit-recurring-findings) are worth reading before you book anything at all.

## Permissions did not break in the pilot because there was nothing to break

RAG permission leakage has two common causes, and both look perfectly healthy inside an internal AI copilot pilot.

The first is a service account with broad read access. Somebody needed the ingestion job to work across SharePoint, so it runs as an account that can read everything, and the index now holds the salary band spreadsheet next to the onboarding guide. The pilot never noticed, because the pilot group was allowed to see their own documents anyway. The mitigation that gets proposed on the whiteboard is usually a line in the system prompt telling the model not to reveal HR content. That is not access control. Prompt-level instructions are advisory, and [system prompts cannot hold a boundary](/en/blog/prompt-injection-production-guardrails) against a user who rephrases the question twice.

The second is an ACL snapshot taken at index time. Permissions get copied into vector store metadata during ingestion and then drift. Someone leaves a project, their group membership changes in Entra ID, the document store honours it within seconds, and the index keeps serving them chunks until the next full re-crawl days later. The assistant becomes the one system in the company where offboarding does not apply.

What I want to see instead is a filter built from the asking user's live identity and applied inside the retrieval query, before the model sees anything, not as a post-hoc check on the answer. Then I want it tested properly, which means a denial set: 15 to 20 user and document pairs where access must be refused, each probed several ways, including indirect questions that never name the document ("what is the bonus structure for the commercial team this year"). Pass rate on that set is the number I would take to a rollout meeting instead of the accuracy score. The mechanics of where this breaks are nearly identical to [multi-tenant isolation in customer-facing RAG](/en/blog/multi-tenant-ai-feature-data-leaks), and the fix lives in the same layer.

Conversation history and any memory feature deserve their own pass. If the assistant summarises past threads into a shared store, you have built a second retrieval path with no permission model attached to it. [Memory leaks differently from documents](/en/blog/ai-memory-professional-services-firms), and it leaks quietly.

## Two versions of the expense policy, two confident answers

Pick your travel or expense policy and count how many authoritative copies exist. In most companies I have looked at, the answer is at least two: a PDF in the finance folder, a wiki page someone rewrote for readability, often a Slack canvas left over from a reorganisation. Humans resolve this by asking a colleague who knows which one counts. The assistant resolves it by embedding similarity, which has no opinion about currency.

What comes out is worse than a wrong answer. It is a confident answer with a citation, which is exactly the shape of output people stop checking. Two employees ask the same question in the same week and get different reimbursement thresholds, both correctly sourced.

Fixing this is mostly not a model problem. It needs effective dates and an owner in the document metadata, a precedence rule when sources disagree (the HR system of record beats the wiki, always), de-duplication at ingestion, and a behaviour where the assistant surfaces the conflict rather than picking a winner. "Two documents disagree on this, here are both with their dates" is a genuinely useful answer. Silent selection is the one that costs you later. That behaviour has to be specified and tested before rollout, because conflicting internal policy is not an edge case at company scale. It is the normal state of a corpus nobody has curated in ten years.

## Who owns "this answer was wrong" once the tool leaves one team

During the pilot, ownership is obvious. It is the person who built it, sitting in the same channel, who fixes the chunking on Thursday afternoon when someone complains. That arrangement does not survive an employee AI assistant rollout to the whole company, and almost nobody replaces it before flipping the switch.

So ask the unglamorous questions early. Where does a wrong answer get reported, and does that route reach anyone whose job description mentions it? Who can pull a document out of the index today, without a ticket queue? When Finance updates the policy, what makes the assistant reflect it, and what lag is acceptable? Who reviews a sample of answers each month and signs off that nothing has drifted? This is the governance half of why [pilots stall on the way to production](/en/blog/ai-pilot-purgatory-why-pocs-stall), and it is a great deal cheaper to settle in a meeting than to discover after the first leak.

## The rollout gate

Demand is not readiness. Before a company-wide AI assistant rollout, I want these to be true and written down:

- Retrieval filters derive from the requesting user's live group membership, evaluated per query.
- A denial test set exists, runs in CI, and passes at 100%. Not 95%.
- Permission revocation reaches the index within a stated window, and that window has been measured rather than assumed.
- Conflicting sources produce a disclosed conflict, and the 50 most-asked-about policies each have one owner and an effective date.
- Wrong answers have a reporting path and a named owner with time allocated to it.
- Answer samples get reviewed on a schedule, with retrieval quality and faithfulness tracked over time.

Anything unchecked there is a finding, and findings read better in a report than in an incident write-up.

A one-week POC Audit is built for exactly this moment: I trace the permission path, build and run the denial set, sample the corpus for stale and conflicting sources, and hand over a written report with a prioritised 90-day fix plan plus a 60-minute readout with the people who own the rollout. If that is the week you are in, the [services page](/en/services) covers the scope, and you can [get in touch](/en/contact) with what you have running today.
