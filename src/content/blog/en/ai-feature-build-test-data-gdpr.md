---
title: "AI Feature Build Test Data: Why Raw Exports Fail the AVG"
description: "Choosing AI feature build test data means picking between synthetic, redacted, or sandboxed real records, not defaulting to a dev export under the AVG."
published: "2026-12-10"
tags: ["AVG", "testdata", "AI-ontwikkeling", "dataprivacy", "softwarebouw"]
ogImage: "/images/blog/ai-feature-build-test-data-gdpr/cover.jpg"
primaryService: "ai-features"
---
Which part of your production data does your AI feature build test data actually have to reproduce: the shape of the records, or the mess inside them? That question decides whether a contractor needs a slice of your live database at all, and almost nobody asks it before the kickoff checklist goes out.

The checklist usually says "representative data". The team reads that as "a dump of the customer table with the obvious columns stripped", someone drops a CSV in a shared dev bucket, and three weeks later the DPO finds out. Sometimes that export was genuinely necessary. More often it was the fastest thing to do on a Tuesday, and it was also the wrong tool, because a sanitized-looking sample loses exactly the pathologies the build needed to survive.

My default on a full build is synthetic data for everything that can be validated on structure, format-preserving redaction for the artefacts where the mess is the point, and a narrow sandbox with real records only where neither of those answers the question. Three different tools, three different costs, and the comparison is worth making before anyone gets a login.

## Copying a production slice into dev feels harmless. The AVG reads it differently

Personal data you collected to deliver a service to customers was collected for that purpose. Using it to test a development build is a new purpose, which under the AVG means either a compatibility assessment under Article 6(4) or a separate basis. That is the part teams skip, because moving data between two systems you already own does not feel like processing in a new way.

The practical gap is bigger than the legal one. A dev environment typically has no processor agreement covering the contractor (Article 28), no access logging, no retention clock, no breach detection, and no entry in your Article 30 register saying "development". It also leaks in ways production does not: dev databases get cloned to laptops, frozen into test fixtures, committed as seed files, and pasted into a model API during a debugging session at 23:00. That last one turns an internal exposure into a transfer to a third party, which is a separate question I worked through in [whether you can legally send company data to OpenAI](/en/blog/company-data-openai-gdpr-netherlands).

None of this means real data is forbidden. It means a raw export into a shared dev environment is the least defensible version of a decision that has defensible versions.

## What an "anonymized" export still leaves reconstructable

The usual sanitization pass drops names, emails and phone numbers, hashes the customer ID, and declares the file anonymous. The EDPB's framing (inherited from Opinion 05/2014) is stricter and more useful: data is anonymous only if you cannot single out an individual, cannot link records belonging to the same person, and cannot infer attributes about them. A hashed customer ID fails the second test immediately. It is a pseudonym, consistent across rows, and still in scope.

![AI Feature Build Test Data: Why Raw Exports Fail the AVG](/images/blog/ai-feature-build-test-data-gdpr/1.jpg)

What survives a naive pass, in roughly the order I find it:

- **Free text.** The support ticket body, the `notes` column, the internal comment thread. These contain names, street addresses, IBANs, medical details and the occasional password. Column-level redaction never touches them.
- **Timestamps plus amounts.** An order of €1,847.20 placed at 02:14 on 3 April is close to a primary key. Join it against anything else and the pseudonym resolves.
- **Rare combinations.** Latanya Sweeney's much-cited US work found that ZIP code, birth date and gender uniquely identify most of the population. Dutch six-character postcodes are narrower than US ZIPs, not wider.
- **Attachments and their metadata.** PDFs carry author fields, scanner model, and sometimes the full original in an earlier revision.
- **The one-row category.** A single customer in "Energy, 500+ FTE, Groningen" is identified by the row itself.

If any of those survive, you are handing anonymized data to an AI vendor in name only, and the obligations that come with personal data still apply.

## Synthetic test data: strong on shape, blind to what breaks builds

Synthetic test data for AI work is genuinely good at a specific set of jobs, and I reach for it first. It validates schema and pipeline plumbing, the happy path of an extraction prompt, tenant isolation (the failure mode I covered in [where multi-tenant RAG actually leaks](/en/blog/multi-tenant-ai-feature-data-leaks)), throughput and latency shape, and it can live in CI forever because there is nothing to delete.

What it quietly cannot do is reproduce the tail. Synthetic documents generated from a prompt are too clean: well-formed, consistently phrased, correctly encoded, one document per file. Real corpora contain a scan rotated three degrees with a staple shadow across the total, two unrelated invoices in one PDF, a paragraph that switches from Dutch to English mid-sentence, `03-04-2026` written by a supplier who uses US ordering, OCR that reads `B` as `8` in exactly the field you parse as a number, and a customer who typed their IBAN into the name field. A pipeline that scores well on synthetic documents and then falls over in week one of real traffic is the single most common cause of a build that looked finished and was not.

There is a sharper version of the problem. Synthetic data generated from your own description of the domain inherits your assumptions, so your eval set tests the world you imagined. The cases that cost you a milestone are the ones nobody thought to describe.

## Format-preserving redaction, the option most teams skip past

Between "raw export" and "all synthetic" sits the option that solves most of this: keep the real artefact, replace the identifiers with values of the same format and the same cardinality. You preserve layout, scan quality, encoding errors, field ordering and length distributions. You replace the parts that identify someone.

yaml
policy: sanitization   (applied per sample, reviewed by a named owner)

preserve:              (do NOT normalise these, they are the test)
  - scan_artifacts     (rotation, noise, staple shadows)
  - encoding_errors    (mojibake, mixed line endings)
  - whitespace         (ragged indentation in OCR output)
  - multi_doc_pdfs     (two documents in one file)

replace:
  person_name:  consistent_fake            (same input -> same pseudonym)
  iban:         valid_checksum_fake
  bsn:          format_valid_unissued
  birth_date:   shift(per_record_offset)   (keeps intervals, breaks the join)
  free_text:    manual_review              (NER alone misses too much)
  postcode:     truncate_to_pc4

Two things make this work. First, consistency inside the sample: if the same person maps to the same pseudonym, your joins, dedupe logic and retrieval behaviour still mean something. Second, human review of free text. Automated NER over 50,000 records will miss names and leave you with a false sense of sanitization. Reviewing 300 well-chosen records by hand is slower per record and far safer overall, and small samples are usually enough. For document extraction, the long tail matters more than volume, which is a point I make at length in the [document extraction audit piece](/en/blog/document-extraction-poc-audit).

## The sandbox that makes real data defensible

Some builds need the real thing: a scoring model whose whole job is the actual distribution, or a RAG corpus whose retrieval quality depends on genuine near-duplicates and outdated versions. For those, a data sandbox for an AI contractor needs to look like this before access is granted.

- Processor agreement in place, with a sub-processor list that names the model vendor, the region, and whether zero-retention terms apply.
- A separate project or account, not your dev VPC. No network path back to anything else.
- No local copies. Access through a jump host or a browser-based workspace, with downloads blocked.
- Egress allowlist for model endpoints. This is the control that keeps a quick debugging call from becoming a transfer.
- Access logging, and named individuals rather than a company. "Abdellah Jaize" and not "the contractor".
- An end date tied to the milestone, not to the contract, plus deletion evidence when it closes.
- The smallest sample that answers the question. Volume is rarely the constraint on an AI build; coverage of edge cases is.

If the feature itself is likely to be high-risk, you are doing a DPIA anyway, and the sandbox design drops neatly into it. The [EU AI Act checklist for Dutch software teams](/en/blog/eu-ai-act-checklist-dutch-software-teams) covers how those two assessments overlap.

## AI feature build test data, mapped to what is being built

The right answer depends entirely on the feature. What I ask for in week one, by build type:

**RAG assistant over internal documents.** Real documents, because retrieval quality is a property of the corpus and synthetic corpora have no redundancy problem. Often you can sidestep personal data completely: policies, manuals, product documentation and process descriptions are usually not personal data at all. Add 100 to 200 real questions pulled from support or sales, lightly scrubbed.

**Document extraction.** Real scans, format-preserving redacted, 200 to 400 files chosen to span the tail rather than the average. Labels for each one, produced by whoever currently does the work.

**Agent with write paths into CRM or ERP.** Synthetic tenant, real schema, real API behaviour including rate limits. The risk here is side effects and race conditions, not data realism.

**Classification or scoring on customer records.** Real distributions, which means the sandbox. This is the case where the controls above actually earn their cost.

**Computer vision.** Real images. Blurring faces and plates changes the input the model sees, so keep a small unblurred validation set inside the sandbox and train on the processed set.

The one thing I want in week one regardless is the answer to "who signs off that a sample is releasable", and it has to be a person. The [data readiness checklist](/en/blog/ai-feature-data-readiness-checklist) covers the access and schema side of the same week.

## The access clause that should exist before the contractor gets a login

Most build contracts handle IP and payment carefully and leave data access to an email thread. Four lines fix it: purpose limited to this build and nothing else, no training or fine-tuning on your data without written approval, sub-processors and regions listed by name, deletion plus written confirmation at milestone close. Add a breach notification window measured in hours, pointing at your team rather than at a generic inbox.

One clause people forget: the synthetic set, the redaction scripts and the labelled eval data are assets, and you want them at handover. They are what lets your team catch a regression in month five. That belongs in the same place as the rest of the [IP ownership terms](/en/blog/ai-feature-build-ip-ownership).

## Settle the data plan before kickoff

A Full Build runs six to twelve weeks, and week one is where this call gets made: what the engineer actually gets access to, in what form, under which agreement, with what deleted at the end. Scoping a synthetic-plus-sandbox plan instead of defaulting to an export is part of what a senior engineer owns before the first prompt is written, and it changes the [timeline and cost picture](/en/blog/full-ai-feature-build-time-cost) less than most people expect. If you are at that point, the [services page](/en/services) has the scope and you can reach me via [contact](/en/contact).
