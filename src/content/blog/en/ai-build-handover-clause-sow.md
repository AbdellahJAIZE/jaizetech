---
title: "Why Your AI Build Handover Clause Can't Say \"Reasonable\""
description: "An AI build handover clause fails when it says \"reasonable.\" Here's what to name instead: deliverables, dates, people, and response times."
published: "2026-12-26"
tags: ["AI build handover clause", "knowledge transfer", "SOW contracts", "AI vendor management", "IP ownership"]
ogImage: "/images/blog/ai-build-handover-clause-sow/cover.jpg"
primaryService: "ai-features"
---
"Vendor shall provide reasonable knowledge transfer to Client upon completion of the Services." I have read that sentence, or something close to it, in a lot of statements of work. In most of them it is the entire handover provision. A six-to-twelve-week AI build ends, the invoice clears, and the only thing your contract says about getting the thing into your team's hands is a word that no two people define the same way.

An AI build handover clause has to do more work than a handover clause for a normal web app, because more of what matters is not in the repository. The prompts that survived six rewrites. The reason the chunk size is 480 tokens and not 1,000. Which eval cases were failing in week three and why that changed the retrieval strategy. The decision to route the long-document path to a different model because the cheap one silently truncated. None of that is legible from `git clone`, and none of it is covered by "reasonable".

So negotiate it before you sign. The leverage you have the week before signature is enormous and it evaporates the day the final milestone is accepted. What follows is clause by clause: what to name, what to define, and the questions that tell you quickly whether a vendor will commit to any of it in writing.

## "Reasonable knowledge transfer" is the sentence that costs you later

The trouble with "reasonable" runs deeper than it being a weak word. It cannot be resolved at all without a dispute. If the vendor runs a two-hour screen-share walkthrough and sends a README, they have an entirely defensible claim to having been reasonable. If your team then spends five weeks reverse-engineering the ingestion pipeline, you have no clause to point at. You are arguing about an adjective after the money is gone.

The same applies to its cousins: "appropriate documentation", "commercially reasonable efforts to support transition", "knowledge transfer sessions as mutually agreed". Every one of those defers the actual negotiation to the moment when one party has no incentive left to negotiate. I have watched a client lose six weeks because "mutually agreed" turned out to mean the vendor's lead engineer had already rolled onto another project and could offer Thursday afternoons.

A clause becomes enforceable at the point where it names artefacts, dates, people and response times. Everything below is that list, written out.

## Five deliverables an AI build handover clause has to name, not imply

List these as explicit deliverables, not as a description of a handover session. If something is not on the list, assume you will not get it.

![Why Your AI Build Handover Clause Can't Say "Reasonable"](/images/blog/ai-build-handover-clause-sow/1.jpg)

**1. The repository, with history.** A zip file or a squashed initial commit does not count. You want the full git history in your organisation's account, because the commit messages and the branch names are part of the documentation. I have reconstructed more design reasoning from a six-month commit log than from any handover deck.

**2. The eval suite and its data.** Every AI build that is actually finished has a set of cases it is measured against. Name it: the test cases, the expected outputs, the scoring logic, the current pass rate at the moment of handover, and the command to run it. Without this your team cannot change a prompt without flying blind. If the vendor says the eval suite is internal tooling, that is the whole negotiation right there. [Eval suites that go green while users complain](/en/blog/llm-eval-pass-rate-user-complaints-gap) are a separate problem, but you cannot even get to that problem without the suite in hand.

**3. Prompt and model configuration, versioned.** The production prompts, the model IDs and the parameters, in the repo and tied to a version, rather than pasted into a dashboard only the vendor can see. If the prompts live in a third-party tool, the clause needs to say who holds the account after handover.

**4. Architecture and decision documentation.** Specifically the decisions, not just the diagram. Why this vector store. Why the reranker was dropped. What the retrieval strategy assumes about document structure. Three to ten pages of honest reasoning beats forty pages of generated API docs.

**5. A runbook for the top failure modes.** What the alerts mean, what to do at 02:00 when latency triples, how to roll back a prompt change, who to call at the model provider. This is the deliverable vendors skip most often, and it maps directly onto [the incident runbook you want before the first alert](/en/blog/ai-incident-response-runbook).

Attach that list as a schedule to the SOW and tie final payment to it. Milestone-based payment makes this trivially enforceable, which is one reason [milestones beat calendar-based SOWs](/en/blog/ai-feature-build-milestones-payment).

## The knowledge-transfer period needs a length and a definition of done

A knowledge transfer period for an AI build only works when it is a window in which your engineers do the work while the vendor's engineer is still reachable. Booked as a meeting, or a series of meetings, it produces attendance and very little else.

Specify three things. A length: for a six-to-twelve-week build, two to four weeks after final acceptance is realistic. A format: a defined number of working sessions, each one with your engineer driving and the vendor's engineer answering, plus asynchronous availability between them. And an end-state that is observable.

That last one is what most clauses miss entirely. Write the end-state as tasks your team completes unaided, witnessed by the vendor:

- Your engineer deploys a change to production, start to finish, using your pipeline.
- Your engineer adds a new eval case, runs the suite, and interprets a regression.
- Your engineer modifies a production prompt, ships it behind the versioning scheme, and rolls it back.
- Your engineer resolves one simulated incident using the runbook, with the vendor watching and not intervening.

When those four are done, knowledge transfer is complete and you can say so in writing. When they are not, the period is not over. That beats a session count as a definition, and it gives both sides a clear target. It is also the natural hinge into [the 90-day plan that turns a handover into an actual transition](/en/blog/ai-build-handover-90-day-plan).

## Source code and credentials: what "ownership" must say in writing

IP assignment and operational control are different clauses, and SOWs routinely cover the first while leaving the second dangling. You can own the copyright in every line and still be locked out of the system that runs it.

Name, in writing:

- **Assignment on payment, with a carve-out list.** Work product assigns to you when the invoice is paid. Any pre-existing vendor libraries used in the build must be listed by name with a perpetual, irrevocable, transferable licence. "Vendor retains rights in its general know-how" is fine. "Vendor retains rights in the orchestration layer" is not, and the detail of [who owns what at handover](/en/blog/ai-feature-build-ip-ownership) deserves its own read.
- **Accounts in your name, held from day one rather than transferred at the end.** The OpenAI or Anthropic account, the cloud project, the vector database, the monitoring tool: your organisation's billing, your organisation as owner, vendor added as a member. Migrating a production system between accounts after handover is an avoidable project.
- **Credential inventory and rotation.** A list of every secret, where it lives, and a clause requiring rotation of everything the vendor touched within a defined number of days after handover, with written confirmation.
- **Fine-tuned artefacts and training data.** If anything was fine-tuned, say explicitly who owns the weights, the training set, and the right to retrain. This is where contracts go quiet most often.

Source code escrow comes up in AI SOWs mostly out of habit from the enterprise-software world. For a build where you receive the repository and the accounts on completion, escrow adds process without adding protection. It earns its place when the vendor also hosts the thing, or when a genuinely proprietary component stays with them. Otherwise, direct possession beats a third-party agent holding a snapshot you have never tried to build.

## The named-contact clause, and what happens when it goes silent

"Vendor will remain available for questions" is unenforceable in exactly the same way as "reasonable". Three elements make it real.

A **named individual**, by name and role, with a substitute named too. The person who built it, not an account manager. If the vendor will not name anyone, you now know the engineer is already allocated elsewhere.

A **window and a response time**. Something like: 30 days after acceptance, email responses within two business days, a 60-minute call within five business days on request, up to a stated number of hours total. Hours matter, because an unbounded commitment is one a vendor will quietly ration.

A **remedy**. This is the part almost nobody writes. Hold back a slice of the final payment, five to ten percent, released at the end of the contact window. Framed as a holdback rather than a penalty it rarely draws much pushback, and it is the thing that makes the window real. Where the vendor is a one-person shop, add an incident clause: if something fails in production during the window and is traceable to a defect in the delivered work, define the response time and whether it is billable.

## A worked clause you could paste into your SOW

Adapt it, have your counsel check it, and keep the structure:
HANDOVER AND KNOWLEDGE TRANSFER

1. Handover Deliverables. On or before the Final Acceptance Date,
   Vendor shall deliver the items listed in Schedule C (Handover
   Deliverables), comprising at minimum: (a) the complete source
   repository including full version control history, transferred to
   an account owned by Client; (b) the evaluation suite, test data,
   scoring logic and the pass rate recorded at Final Acceptance;
   (c) all production prompts and model configuration, versioned in
   the repository; (d) architecture and decision documentation; and
   (e) an operational runbook covering the failure modes listed in
   Schedule C.

2. Knowledge Transfer Period. For twenty (20) business days
   following Final Acceptance, Vendor shall make [NAMED ENGINEER]
   (or, if unavailable, [NAMED SUBSTITUTE]) available for up to
   [N] hours of working sessions in which Client personnel perform
   the tasks and Vendor personnel advise. The Knowledge Transfer
   Period is complete when Client personnel have, unaided and
   observed by Vendor: deployed a change to production; added an
   evaluation case and interpreted its result; modified and rolled
   back a production prompt; and resolved a simulated incident
   using the runbook. Completion shall be confirmed in writing by
   both parties.

3. Ownership and Access. All work product assigns to Client on
   payment of the final invoice. Third-party and Vendor
   pre-existing components are listed in Schedule D, each licensed
   to Client on a perpetual, irrevocable, worldwide, transferable
   basis. All service accounts shall be held in Client's name for
   the duration of the engagement. Within ten (10) business days
   of Final Acceptance, Vendor shall confirm in writing that all
   credentials disclosed to Vendor have been rotated and Vendor
   access revoked.

4. Post-Handover Contact. For thirty (30) calendar days following
   completion of the Knowledge Transfer Period, Vendor shall
   respond to Client's written questions within two (2) business
   days and provide up to [N] hours of call time on five (5)
   business days' notice. [5-10]% of the final invoice is held
   back and payable on expiry of this period.

Schedule C is where the specifics go, which is also where this overlaps with [acceptance criteria that survive a milestone fight](/en/blog/ai-feature-acceptance-criteria-contract). Write both schedules in the same week, because they reference each other.

## What to ask a vendor who won't put this in writing

Three questions, and the answers tell you more than a portfolio does.

**"Which named engineer is available for the knowledge transfer period, and what else are they on during those weeks?"** A vendor planning a clean handover answers this immediately. A vendor who answers with a team name is telling you the individual who holds the context is going somewhere else.

**"Can we run your eval suite ourselves, on our infrastructure, before final acceptance?"** This separates builds that are genuinely measured from builds that were demoed. If the suite only runs on the vendor's laptop, you are inheriting something you cannot verify.

**"What does your last client's engineering team maintain today without calling you?"** The useful follow-up is who is paying for the maintenance now, which is the thing most buyers discover too late and the reason to think through [who owns this feature by month four](/en/blog/ai-feature-maintenance-after-handover) before signing anything.

A vendor who resists all three may still build perfectly good software. What they are telling you is that their commercial model assumes you stay dependent, so price that in now instead of arguing about it in month five.

A Full Build runs six to twelve weeks and ends in the handover this clause describes: clean code, documentation, and a walkthrough where your engineers drive. If you want that written into the SOW before you sign it, the scope is on the [services page](/en/services) and you can reach me through [contact](/en/contact).
