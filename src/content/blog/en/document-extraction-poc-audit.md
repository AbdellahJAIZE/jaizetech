---
title: "Document Extraction POC Audit: Why 98% Accuracy Lies"
description: "A document extraction POC audit checks your pipeline against real documents, not demo sets. Here's what it measures and why it matters."
published: "2026-12-09"
tags: ["document extraction", "POC audit", "AI compliance", "accounts payable", "GDPR Netherlands"]
ogImage: "/images/blog/document-extraction-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
No. A 98% accuracy figure on a test batch you assembled yourself is evidence that your pipeline works on documents you already understood. It says almost nothing about what happens when the same pipeline meets a scanned credit note from a supplier who prints the VAT number in the footer, a two-page invoice where page two has the line items, or a PDF that is really a photo of a screen. That gap between accuracy-on-paper and accuracy-on-your-documents is the entire reason a document extraction POC audit exists as a distinct thing from "the model is fine, ship it".

I have seen this specific pilot shape more than any other in Dutch finance and operations teams: OCR in front, an LLM doing the field extraction, a nice JSON schema out the back, a demo that lands well in a steering committee. Then someone asks what it costs to run on 10,000 documents a month and whether the AP team needs to check the output, and the room goes quiet.

What follows are the questions a buyer should be asking before they hire an auditor, sign a vendor contract, or commit another quarter of budget. Each one is answerable. Several you can answer yourselves this week.

## Is 98% accuracy on your test set evidence of anything?

It is evidence of something narrow: the pipeline handles the document types in that set. The problem is almost never the number itself, it is that nobody wrote down what was measured.

Three questions break most reported invoice extraction accuracy figures:

- **Accuracy of what?** Field-level accuracy across twelve fields where eight are easy (invoice number, date, total) averages away the ones that matter. If the IBAN is right 99% of the time and the line-item breakdown is right 71% of the time, a blended 94% hides the only error that moves money.
- **Measured against what ground truth?** If the same person who tuned the prompt also typed the expected values, you have measured agreement with one reader, not correctness. Double-key a sample. Disagreements between two humans on your own documents are the honest ceiling for any model.
- **Which documents were excluded?** Nearly every demo set I have reviewed quietly dropped the handwritten annotations, the fax-quality scans, the one supplier who sends Excel printed to PDF. Those are not edge cases. In accounts payable they are a predictable share of monthly volume.

The useful version of the number is a per-field, per-document-type accuracy with a count of how many documents fell into each type. That table is usually the first deliverable I build in an audit week, and it routinely moves "98%" to something like "97% on the four cleanest types, which are 60% of volume, and unmeasured on the rest".

## What breaks between twenty clean PDFs and ten thousand real ones?

Volume does not degrade the model. Volume reveals the document population you never sampled, and it exposes everything around the model that was never built.

![Document Extraction POC Audit: Why 98% Accuracy Lies](/images/blog/document-extraction-poc-audit/1.jpg)

The failures I find repeat enough to list:

**The long tail of layouts.** A pilot built on your top five suppliers inherits five layouts. Real AP inboxes have hundreds, with a power-law distribution: the top twenty suppliers are most of the volume, and the remaining tail is where the manual work concentrates. Extraction quality on the tail is usually 15 to 25 points worse, and nobody measured it because the tail was not in the sample.

**Multi-page and multi-document files.** One PDF containing an invoice plus a packing slip plus a signed delivery note. The demo assumed one document per file. Production inboxes do not. Document splitting and classification before extraction is a separate stage with its own error rate, and when it is missing, the LLM cheerfully extracts the delivery note's reference number as the invoice number.

**OCR quality variance.** This is the part that gets skipped because the OCR step "works". Rotated scans, 150 DPI faxes, pages where the table borders are missing so column alignment collapses. If your pipeline does not record a per-page OCR confidence and a character-count sanity check, you cannot distinguish "the model got it wrong" from "the model never saw the text". I have had pipelines where a third of real failures were upstream of the LLM entirely.

**Cost and latency at a volume nobody modelled.** Sending full-page images to a vision model for every page of every document is a very different monthly bill than extracting from clean text. If you have not read [what a production LLM feature actually costs](/en/blog/cost-of-production-llm-2026), do that before the budget conversation, because document pipelines are the one workload where per-document cost is easy to compute and easy to get wrong by 5x.

**Idempotency on reprocessing.** Documents get resubmitted. Suppliers resend. If reprocessing creates a second extraction record that can enter an approval flow, you have built a duplicate-payment path. That is a data model question, not a model question.

## Who reviews the extractions the model flags as uncertain, and on what schedule?

This is the question that kills more extraction pilots than accuracy does, and it is almost never in the vendor deck.

Any honest pipeline produces three buckets: auto-accepted, needs review, rejected. The design work is deciding the thresholds and then staffing the middle bucket. Extraction review queue design means answering things like:

- What confidence signal are you actually thresholding on? Token log-probabilities from an LLM are not calibrated confidence for a field value. More defensible signals: cross-field validation (do line items sum to the stated total?), lookup against master data (does this IBAN match the supplier record?), and agreement between two extraction methods on the same field.
- What percentage of volume lands in review at your chosen threshold, and how long does one review take? If 12% of 10,000 monthly documents need a human look at 90 seconds each, that is 30 hours a month. Someone has to own those hours. Naming that person before launch is cheaper than discovering them in week three.
- What happens to a document sitting in the queue when a payment run starts Friday? Review queues need an SLA and an escalation, or they become a backlog that teams eventually bypass by approving in bulk. I have watched a well-built pipeline get neutralised in a month that way.
- Does the correction go anywhere? If a reviewer fixes a field and that correction never reaches an eval set or a supplier-specific rule, you are paying for the same error forever.

A pipeline with 93% accuracy and a functioning, staffed, monitored review queue ships. A pipeline with 97% accuracy and no answer to "who checks the rest" does not, and should not.

## What a document extraction POC audit actually measures

The honest short answer: the things above, in that order, against your documents rather than the demo set. A week of [POC audit](/en/blog/what-is-a-poc-audit) work on an extraction pipeline looks roughly like this.

**A real document mix, pulled by you.** I ask for a stratified sample from actual production volume, including the ugly ones. Typically 200 to 500 documents, sampled to reflect the type distribution rather than the convenient one. This is the single highest-value input, and it is the one buyers underestimate.

**A measured re-run, not a code read.** The existing pipeline runs over that sample. Output goes against double-keyed ground truth for a subset. The result is per-field accuracy by document type, with the failure cases grouped by cause: OCR failure, splitting failure, schema failure, genuine extraction error, ambiguous source document.

**Cost and latency per document at target volume.** Measured, with the page-count and image-token distribution from the real sample, not an average-case estimate. Average cost per document lies in the same way [average cost per request lies](/en/blog/llm-cost-attribution-per-customer): the tail of 40-page documents is where the bill lives.

**The review queue arithmetic.** Threshold options, volume into review at each, estimated minutes per review, FTE implication. This is often the finding that changes the business case, in either direction.

**The data handling review.** Where documents go, who processes them, what the retention is. More on that next.

**A 90-day plan with the fixes in priority order.** Not a list of everything imperfect. A punchlist ordered by what blocks launch versus what can wait until month three.

What it does not do: build the fixes. A week is a measurement and a plan, which is exactly what you need before committing to a build or a vendor.

## What compliance questions has nobody asked about these documents yet?

Invoices and contracts are not neutral test data. They contain supplier bank details, employee names, sometimes BSN numbers in HR documents, sometimes health information in insurance claims. Document AI compliance in the Netherlands turns on a few specifics that rarely appear in a pilot plan.

Ask where the documents are processed and under what agreement. If the pilot used a US-hosted model API on a personal account, there is no data processing agreement covering it, and the pilot has been running outside your own GDPR posture for months. The practical read on this is in [whether you can legally send company data to a model provider](/en/blog/company-data-openai-gdpr-netherlands), and for document pipelines the answer usually depends less on the model vendor than on retention: does the provider store the document, for how long, and is training on it contractually excluded.

Then the questions that are specifically about documents rather than about LLMs generally:

- **Retention of the intermediate artefacts.** OCR text, page images, prompt payloads, model responses. These are copies of the source document and they often end up in logs, object storage and an observability tool with three different retention policies, none of them chosen deliberately.
- **Who can see a document in the review queue.** A reviewer correcting an invoice total can usually see the whole page. If your document mix includes anything sensitive, the queue is an access-control surface.
- **Audit trail for financial records.** Dutch bookkeeping obligations mean the extracted values that feed your ledger need a traceable lineage back to the source document and to whoever approved a corrected value. Retrofitting that lineage after six months of processing is painful.
- **Whether the use case is high-risk under the EU AI Act.** Most invoice extraction is not. Document extraction in a hiring or creditworthiness flow can be. It is a ten-minute classification question with a very different answer depending on what the document decides.

## What goes in week one, and what waits

The priority order I keep arriving at for extraction pipelines, and it is rarely what the team expected:

**Week one gets the measurement harness.** A fixed evaluation set from your real document mix, per-field scoring, and a way to re-run it on every prompt or model change. Without this, every later fix is a guess. This is also the thing teams skip, then rebuild in month four after a silent regression.

**Week one gets the OCR and splitting layer stabilised**, if the failure analysis points there. Fixing the extraction prompt while a third of pages arrive as garbage text is wasted effort.

**Week two or three gets the review queue and its thresholds**, because the queue depends on having confidence signals, which depends on having validation rules, which depends on knowing the failure modes.

**What waits:** fine-tuning, supplier-specific templates for the long tail, and anything that optimises cost before accuracy is measured. Fine-tuning a document model is a reasonable month-three move once you have a labelled corpus from the review queue. Doing it in week one means labelling by hand what reviewers would have labelled for free.

## What your team can check before paying anyone to look

Four things, and all four are doable in a few days with people you already employ.

Pull 300 documents at random from last quarter's real volume, not a curated set, and run the existing pipeline over them. Count the failures by type yourself. This single exercise answers more than most vendor evaluations.

Double-key ten documents. Two people, independently, into the schema. Measure their disagreement. That is your realistic accuracy ceiling.

Compute the review load at two thresholds and ask the ops lead whether they have those hours. If the answer is no, you have a staffing decision, not a technology decision.

List every place a copy of a document currently lives: inbox, object storage, OCR cache, prompt logs, monitoring tool, review UI. Write the retention next to each one. The gaps will be obvious.

[The 15-check self-audit list](/en/blog/ai-poc-self-audit-checklist) covers the general version of this, and the build patterns behind OCR plus LLM extraction are in [my document intelligence write-up](/en/blog/document-intelligence-ocr-llm-extraction) if you want the architecture side rather than the audit side.

If you have done those four checks and the picture is still unclear, or the numbers argue with what a vendor is telling you, that is the point where a one-week POC Audit pays for itself: your real document mix measured end to end, the review queue priced, the data handling gaps named, and a 90-day plan that says what to fix first. The scope is on the [services page](/en/services), and if you want to talk through whether your pilot is at that stage, [get in touch](/en/contact).
