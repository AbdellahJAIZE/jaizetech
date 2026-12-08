---
title: "AI Feature Acceptance Criteria That Survive a Milestone Fight"
description: "Most AI feature acceptance criteria are unsignable. Here's the clause language that turns vague specs into testable, enforceable milestone gates."
published: "2026-12-08"
tags: ["AI contracts", "acceptance criteria", "SOW", "AI product development", "contract drafting"]
ogImage: "/images/blog/ai-feature-acceptance-criteria-contract/cover.jpg"
primaryService: "ai-features"
---
The acceptance criteria clause in most AI build SOWs I get sent says one of two things: "per the attached specification" or "to the Client's reasonable satisfaction." Both are fine until a milestone payment is held back, and then neither one settles anything. The spec says the assistant should "answer questions accurately from the knowledge base." Accurately on which questions? Measured how, by whom, against what baseline? AI feature acceptance criteria written at that altitude are not criteria. They are a promise to argue later.

I write these clauses for every Full Build I take on, before week one, and I have had the argument often enough from both sides to know what survives it. The pattern is always the same: the disagreement is never about whether the feature works. It is about whether it works well enough, and nobody wrote down what enough meant while everyone was still friendly.

What follows is the drafting mistakes I see most in AI build contracts, and the clause language that fixes each one. I am an engineer, not a lawyer, so treat this as the technical substance your lawyer needs rather than legal advice.

## "Per spec" is not testable, and both sides know it

A specification describes intent. Acceptance criteria describe a measurement. They are different documents doing different jobs, and collapsing them is the root mistake.

Here is the test I apply to any acceptance line: could a competent third party, handed the repo and the clause and nothing else, run the check and reach the same verdict as me? If the answer requires a conversation, the clause fails. "Handles customer queries correctly" fails. "Returns a structured response matching the documented schema for 100% of the 240 inputs in `eval-set-v1.jsonl`, with zero unhandled exceptions" passes, because the only way to disagree with it is to disagree about arithmetic.

"To the Client's reasonable satisfaction" is worse than vague, because it transfers the entire definition of done to whoever is in the room at handover. On a good project that costs a week of rework. On a bad one it means the final 30% of the fee hinges on a stakeholder who joined in month two and expected something nobody specced. If your [spec document](/en/blog/ai-feature-spec-template-vendor-quotes) is solid, the acceptance clause should be short, because it only has to name what gets measured and the number it has to beat.

## AI feature acceptance criteria are a drafting problem, not a handover problem

The reason this has to happen before signature is not legal tidiness. It is that writing testable criteria forces the technical conversation that would otherwise surface in week five, when the eval set has to be built out of whatever data happens to exist and both parties have already committed to a date.

![AI Feature Acceptance Criteria That Survive a Milestone Fight](/images/blog/ai-feature-acceptance-criteria-contract/1.jpg)

Drafting the clause makes you answer uncomfortable questions early. Which 200 real inputs are we grading against, and do they exist today in a form we can use? Who on the client side knows what the right answer is for each one? What latency does the actual user flow tolerate, as opposed to what sounds good? What is the cost ceiling per request before the business case stops working? Every one of those is cheap to settle in a contract negotiation and expensive to settle in a milestone review. Twice now, drafting the clause surfaced that the client's "knowledge base" was four SharePoint sites with conflicting versions of the same policy, which changed the scope before anyone had written code. That is the clause doing its job.

There is a second effect worth naming. A vendor who resists per-criterion thresholds is telling you something. Either they do not know how to measure the thing they are selling, or they would rather keep the definition of done negotiable. Both are useful to learn before you sign.

## Five criteria types, five different kinds of threshold

Teams tend to write all acceptance criteria as if they were functional checks. They are not, and each type needs a different shape of number.

- **Functional.** Binary and absolute. The endpoint exists, the schema validates, the webhook fires, the audit log records every call. These are the only criteria that should be 100%. If structured output has to parse, it has to parse every time, which usually means a validate-and-repair path rather than hope. I have written about [why structured output failures hide so well](/en/blog/llm-structured-output-failures-production).
- **Performance.** Percentile, concurrency, and payload size, or it means nothing. "Fast" is not a criterion. "p95 under 4 seconds end to end at 10 concurrent sessions with a 30-page document" is.
- **Cost.** Unit economics at a named model and a named price date. Cost per resolved conversation, or per processed document, measured as a median and a p95. Pin the model version in the clause so a mid-build migration is a change request rather than a silent breach.
- **Quality and accuracy.** Statistical, bounded to a named frozen eval set, with the grading method written down. Never a bare percentage on open-ended traffic, for the reasons in the [SLA accuracy clause piece](/en/blog/ai-feature-sla-clause).
- **Security and isolation.** Absolute, like functional, and tested adversarially. Zero cross-tenant retrievals on the isolation test suite. Prompt injection cases from a named list produce a refusal and a logged event, not a tool call.

Mixing these up produces clauses that are impossible on one axis and meaningless on another. A contract that demands 100% answer accuracy and says nothing about cost per request has it exactly backwards.

## The mistake: binary pass/fail on a probabilistic system

The single most common bad clause in an AI feature contract is a hard accuracy number applied to unbounded input. "The assistant shall answer user questions with at least 95% accuracy." Nobody can sign that honestly. The population of future questions is undefined, so the measurement has no denominator, and the same model with the same prompt will not return identical output twice anyway. That is [not purely a temperature setting](/en/blog/llm-non-determinism-production).

The fix has three parts. First, bind the number to a frozen artefact: a named eval set, with a fixed count, committed to the repo, hashed, and agreed by both parties. Second, write the measurement procedure, not just the metric, so faithfulness and recall have a defined grading rubric and a defined judge. Third, add a stability condition instead of pretending determinism exists: the threshold must hold across three consecutive runs, and no single run may fall more than a stated margin below it. That turns an unsignable promise into a bounded, repeatable test. The metrics worth naming for retrieval systems are in [RAG evaluation metrics](/en/blog/rag-evaluation-metrics-production).

## The mistake: one acceptance gate at the end

If the SOW has a single acceptance event at final handover, every disagreement arrives at the worst possible moment, with the whole remaining fee and the launch date attached to it. I have watched a two-point disagreement on retrieval quality freeze a build for three weeks because it was entangled with final payment.

Per-milestone acceptance, with payment attached to each, keeps disputes small and local. Milestone 2 acceptance covers the ingestion pipeline and the isolation tests. Milestone 3 covers retrieval quality against the eval set. Milestone 4 covers latency and cost under load. Each one has its own conditions and its own sign-off, and a failed condition blocks one payment rather than the project. The milestone shape that works is covered in [why milestone SOWs beat calendar-based ones](/en/blog/ai-feature-build-milestones-payment).

One clause to add here: non-regression. A criterion accepted at milestone 3 must still hold at final acceptance, verified by re-running the same eval. Otherwise early gates become theatre.

## The mistake: nobody named who signs, or against what

Two blanks sink more milestone sign-offs than any threshold dispute. The clause does not name a person, and it does not name the eval set.

Name a human being and a role, not "the Client." Name a deputy. Give a review window in working days, with a deemed-acceptance rule: if no written rejection citing a specific failed condition arrives in the window, the milestone is accepted. Without that, silence becomes an indefinite hold on your invoice, and the vendor starts building reserve into the price of the next phase.

The eval set needs the same treatment. Who builds it, who approves it, where it lives, and what happens when the client wants to add thirty new cases in week four. My default: the client supplies real inputs and the correct answers, I turn them into the harness, both parties sign the frozen version before the milestone it governs, and additions after freezing are a change request. That last part sounds bureaucratic until the first time a sign-off stalls because someone added questions the system was never scoped to answer.

## Rewriting "client satisfaction" into something enforceable

Here is the before, copied in shape from clauses I have actually been sent:

> *Acceptance: The Supplier shall deliver the AI assistant in accordance with the attached specification. Acceptance shall occur upon the Client's confirmation that the deliverable performs to the Client's reasonable satisfaction.*

And the after, for one milestone of a document-answering build. The numbers are illustrative, not a benchmark; yours come from your own flow and business case.
Milestone 3 acceptance: retrieval and answer quality

Eval set: eval-set-v2.jsonl, 180 question/answer pairs supplied by
Client from its own support history, frozen and approved in writing
by both parties on <date>, stored at <repo path> (sha256 <hash>).
Post-freeze changes require written agreement and are handled as a
change request.

Measurement: `make eval` on the staging deployment at the commit
tagged for this milestone, run three consecutive times. Grading
rubric at /docs/eval-rubric.md.

Pass conditions (all must hold on each of the three runs):
  - Answer faithfulness >= 0.90, no single run below 0.87
  - Retrieval recall@5 >= 0.85
  - Zero answers citing a document outside the requesting tenant
  - Zero unparseable responses across all 180 cases
  - p95 end-to-end latency <= 4.0s at 10 concurrent sessions
  - Median cost <= EUR 0.04 per answered question, at model
    <model-id> and list pricing in effect on <date>

Sign-off: <name>, <role>. Deputy: <name>.
Review window: 5 working days from Supplier's written notice that
the build is on staging and the eval report is attached. Absent a
written rejection citing a specific failed condition within the
window, the milestone is accepted.

Remediation: 10 working days per failed condition, then re-run.
Conditions already passed are not re-opened unless the remediation
touched the code path they cover.

Model change: if <model-id> is deprecated or materially changed by
the provider during the build, thresholds are re-baselined by
written agreement before the next milestone.

That is longer than the original, and the length is the point. Every line removes one argument. The engineering work does not change because of this clause, but the final two weeks of the project change completely, because handover becomes a report rather than a negotiation. What that handover should contain is in [the definition of done checklist](/en/blog/ai-feature-definition-of-done).

## Questions I get asked about this clause

**What do acceptance criteria actually mean in an AI build contract?**
They are the specific, measurable conditions a deliverable must meet before it is contractually accepted and the associated payment is due. In a conventional software SOW they are mostly functional checks. In an AI build they also have to cover statistical quality, latency, cost per unit of work, and isolation, because those are the dimensions where a working demo and a shippable feature differ.

**Can you put an accuracy percentage in the contract at all?**
Yes, but only bound to a frozen, named eval set with a written grading method and a stability margin across repeated runs. A bare percentage over unbounded production traffic is unmeasurable and unsignable. The percentage is meaningful exactly to the extent the denominator is fixed.

**Who should own the eval set, the client or the vendor?**
The client owns the inputs and the ground truth, because only they know what a correct answer looks like in their domain. The vendor owns the harness that runs it. If the vendor supplies both the questions and the answers, the acceptance test measures the vendor's assumptions rather than the business requirement.

**What happens if the model provider changes the model during the build?**
That is why the clause names a model version and a pricing date, with a re-baselining mechanism. Provider-side changes are real and they move your numbers, so the contract should treat them as a trigger for renegotiating thresholds rather than as a breach by either party.

**Do these criteria apply after launch too?**
Not automatically. Acceptance criteria govern handover. Ongoing behaviour belongs in a separate service clause with its own measurement window and its own remedies, which is a different drafting exercise with different numbers.

A Full Build runs six to twelve weeks, milestone by milestone, and the acceptance clause for each milestone gets written with its own thresholds, its own named eval set and its own named signer before the contract is signed rather than improvised in the handover meeting. If you are holding a draft SOW with "to the client's reasonable satisfaction" in it, that line is worth fixing this week: see what a [full build engagement](/en/services) covers, or send me the clause through the [contact page](/en/contact) and I will tell you which parts of it are measurable.
