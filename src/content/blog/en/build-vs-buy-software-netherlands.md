---
title: "Build vs Buy Software: Why 'Buy' Quietly Becomes a Build"
description: "The build vs buy software decision isn't a price comparison. See the three integration costs vendors never price, before you sign a contract."
published: "2026-12-09"
tags: ["build vs buy software", "AI implementatie", "software integratie", "vendor selectie", "softwarearchitectuur"]
ogImage: "/images/blog/build-vs-buy-software-netherlands/cover.jpg"
primaryService: "ai-features"
---
Most build vs buy software decisions get made in a spreadsheet with two columns: three years of license fees on one side, engineer weeks times a day rate on the other. The spreadsheet usually says buy. Then the thing that actually damages the budget turns out to be in neither column, because the integration work lives in a backlog that nobody prices until after the contract is signed.

The pattern repeats with AI features specifically. A company signs an annual license believing it has bought a capability. Five weeks later two engineers are writing a sync service, an auth bridge, a reconciliation job and a custom review screen, because the vendor's workflow does not match how the business actually makes the decision. At that point the company has paid for a license and funded an unplanned build, and it owns neither the model layer nor the glue.

The useful decision is not buy versus build. It is: which one am I doing, and do I know that before I sign.

## Build vs buy software is an ownership question, not a price comparison

Buying means accepting someone else's data model and someone else's workflow in exchange for not maintaining them. That is a genuinely good trade when your workflow is close to generic. Payroll, email, error tracking, transactional mail. Nobody should build those.

AI features break the trade for a specific reason: the vendor sells the part that is now cheapest to assemble. A full AI feature has roughly seven layers (ingestion, storage and retrieval, model orchestration, evaluation, application surface, permissions, operations), and I have written about [how most quotes price only three of them](/en/blog/full-ai-feature-build-scope-cost). A vendor typically owns layers three and part of four. Everything that touches your data, your users and your decision rules stays yours. The license does not reduce that work, it just hides it behind a demo.

So the cost math is only the second question. The [build vs buy cost comparison for AI features](/en/blog/build-vs-buy-ai-features) is worth running, and I have run it with CTOs who concluded correctly that buying wins. But run it on the full cost, including the integration you have not scoped yet, or the answer is decorative.

## Three places "buy" quietly becomes build

Every one of these shows up before week three of the implementation, and none of them appears in the sales conversation. If you can predict all three for your own case, you know what you are signing.

![Build vs Buy Software: Why 'Buy' Quietly Becomes a Build](/images/blog/build-vs-buy-software-netherlands/1.jpg)

**The data pipeline.** The vendor needs your documents, tickets, orders or product data in their shape, in their tenant, continuously. Someone has to write the extraction, the field normalisation, the deduplication, the incremental sync, the backfill for history, and the redaction pass if personal data is involved. Vendors rarely refuse to help here. They also rarely own it, because they cannot: the weird part is always your side. If your records live in a twelve-year-old ERP with a stored-procedure interface, that is your engineering, and it looks a lot like [the legacy system integration work I keep finding on AI builds](/en/blog/ai-feature-legacy-system-integration).

**The auth model.** This one is the most reliably underestimated. Vendor products express permissions as workspaces, roles and seats. Real businesses express them as per-customer, per-depot, per-matter, per-contract rules, often with exceptions encoded in a table somebody maintains by hand. When those two models do not line up, you end up building a proxy service in front of the vendor API that re-checks every request against your own authorisation logic, plus a provisioning job to keep seats and groups in sync with your identity provider. That is weeks, and it is security-sensitive weeks.

**The workflow logic.** The vendor product produces an output. Your business needs a decision, with a human review queue for low-confidence cases, an escalation path, an audit trail, and a write-back into the system of record so the result actually changes something. Vendors stop at the output because the decision is where every customer differs. The gap between "the model extracted the invoice total" and "the invoice is approved and booked" is where most of the ten weeks go.

## Why the demo never shows the integration tail

The demo is not dishonest. It is accurate about the product and silent about the seam, which is a different thing. A good demo uses the vendor's sample dataset, a single-tenant sandbox, clean inputs, no rate limits, and no question about what happens on the third retry.

The tail is made of the boring items that only appear under your own data: error semantics when their API returns a partial result, idempotency when your sync job runs twice because a worker was restarted, what their sandbox does not share with production, how far back they will accept a backfill, and whether their output quality holds on your documents rather than their samples. On that last point, you still need your own evaluation harness. A vendor's accuracy claim is measured on a corpus you have never seen, which is why [98% accuracy on extraction usually lies](/en/blog/document-extraction-poc-audit) by the time it meets your real intake.

Before signing, the [technical questions to put to an AI vendor](/en/blog/vet-ai-vendor-before-you-sign) are worth more than another reference call. The short version: ask them to describe, in writing, every system their product must read from and write to in your environment, and who writes that code.

## A worked example: a license plus ten weeks

This is a constructed example, not a client. The numbers are invented to show the shape of the thing, and the shape is what I have seen repeatedly.

A Dutch logistics company with around forty planners wants to stop keying transport orders in by hand. Orders arrive as email attachments: PDFs, scanned bills of lading, the occasional photo of a paper document. A vendor sells document-to-order extraction with a convincing pilot on fifty sample files. Annual license, pilot in three weeks, no engineers needed. The business case is easy to approve.

What the implementation then turns out to need: a mail intake service, because the vendor ingests via API and not via a shared mailbox with twenty years of forwarding rules. A mapping layer, because the vendor returns its own order schema and the TMS wants reference numbers in a format the TMS validates strictly. Per-depot visibility, because a planner in Venlo may not see Rotterdam's customer rates, and the vendor product has one workspace. A review queue, because a wrong weight or incoterm costs real money and the planners want to approve anything below a confidence threshold. A reconciliation job, because the vendor occasionally re-processes a document and the TMS must not get a duplicate order.

That is two engineers for roughly ten weeks, on top of a license. Nothing went wrong. The vendor did exactly what it said. The company simply decided to build without ever deciding to build, and the part it now maintains forever is the part nobody designed.

## What a full build front-loads that buying defers

A full build is not automatically the right answer. It is the answer that makes the cost visible at the start instead of discovering it in sprint planning. When you commission the whole thing, you price the pipeline, the auth model and the decision workflow up front, because they are in the scope document. The vendor integration cost in the other path is real too, it just arrives as unplanned work charged against a team that already had a roadmap.

The other thing you front-load is ownership. One codebase instead of a seam between two. Your schema, your prompts, your evals, your logs, your deploy. When the model you use gets deprecated or repriced, you change a provider adapter rather than opening a contract renegotiation. And you can put acceptance criteria on the whole feature rather than on the vendor's slice of it.

The honest counterweight: a full build means you own maintenance from day one, which is a commitment many teams underestimate in the opposite direction. If your workflow really is generic, buy, and accept the small integration. The failure mode I am arguing against is the middle case where a company buys the easy 30% and silently builds the hard 70%. That is also the shape behind most [no-code AI stacks that eventually get rebuilt](/en/blog/no-code-ai-tool-rebuild).

## Three questions before you sign anything

Ask these of the vendor and of your own team, and write down the answers.

1. **Which systems must this read from and write to, and who writes that code?** Make it a list with names of systems and names of people. If your engineers appear more than twice, you are buying a component for a build.
2. **Which of our permission rules can your product express natively?** Take your three most awkward access rules, the exceptions, and ask the vendor to show them in their model. Not describe. Show.
3. **Where does the output stop and the decision start?** Everything between those two points is yours to build, forever. Estimate it before you sign, even roughly.

A decision flow that has held up for me:
Does the vendor own the data pipeline end to end?        no -> you are building
Can their permission model express our real rules?       no -> you are building
Does their output land in our system of record,
  with review and audit, without custom code?            no -> you are building

0 "building" answers -> buy, cleanly
1                    -> buy, and budget the integration explicitly
2 or 3               -> price a full build and compare honestly

## Questions buyers actually ask

**Is buying always cheaper for an AI feature?**
No, and the comparison is usually made on the wrong basis. License plus integration plus ongoing maintenance of your own glue is the number to compare against a build. If the integration is more than a few weeks of custom AI integration work, the gap closes fast, and you are left without ownership of the core.

**How do I estimate vendor integration cost before signing?**
List every system that must send data in or receive results back, then list your authorisation rules and your exception handling. Have an engineer put a week estimate on each line. It will be imperfect and still ten times better than assuming zero. This is also the moment a short technical review pays for itself, before the contract rather than after.

**Can we start with a vendor and build later?**
Sometimes, and it is a reasonable strategy if you keep your data pipeline and your evals on your side of the line from the start. What kills the migration is letting the vendor become the system of record. Keep your own copy of inputs and outputs from day one.

**Who should own the integration code, us or the vendor?**
You should, with your engineers or a contractor who hands it over. Vendor-written integrations tend to be undocumented, unversioned in your repo, and quietly dependent on an internal API that changes. If you pay for it, it belongs in your codebase with tests.

When the honest answer is "buy already means build," the engagement that fits is an **AI feature full build**: six to twelve weeks, backend, frontend, model integration, infrastructure and deploy owned end to end by one senior engineer, with a clean handover to your team. You can see how we scope that on the [services page](/en/services), and if you are holding an unsigned vendor contract and want a second read on the integration tail before you sign, [get in touch](/en/contact).
