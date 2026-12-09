---
title: "AI Feature IP Ownership: Who Owns the Model at Handover?"
description: "AI feature IP ownership splits across five assets: code, fine-tune, prompts, eval set and vector store. The SOW clause that transfers all five."
published: "2026-12-09"
tags: ["AI contracten", "IP eigendom", "full build", "productie AI"]
ogImage: "/images/blog/ai-feature-build-ip-ownership/cover.jpg"
primaryService: "ai-features"
---
---
title: "AI Feature IP Ownership: Who Owns the Model When It Ships?"
description: "AI feature IP ownership splits across five assets: code, fine-tune, prompts, eval set and vector store. The SOW clause that transfers all five."
published: 2026-12-09
tags: ["AI contracts", "full build", "IP ownership", "production AI"]
ogImage: "/images/blog/ai-feature-build-ip-ownership/cover.jpg"
primaryService: "ai-features"
slug: "ai-feature-build-ip-ownership"
---

A buyer signs a twelve-week AI feature build. The thing ships, runs fine for a year, and then the company hires its own ML engineer and asks the vendor to hand over the work. Back comes a Git repository, a README, and a thinner answer on everything else: the fine-tune lives in the vendor's OpenAI account, the prompts sit in the vendor's prompt management tool on the vendor's seat, and the eval set was a spreadsheet one of their engineers kept. None of that was a breach. The contract spoke about code, and only about code. AI feature IP ownership for the rest was never written down, so it defaulted to whoever happened to be holding it.

I get called into these situations as the engineer taking over, and the first week is almost never about architecture. It is about reconstructing assets that already exist somewhere else. The code is usually the easy part. What costs the new team a month is that nobody can say which prompt version was live when the accuracy numbers in the acceptance report were measured.

Below is the checklist I now walk through with founders and CTOs before they sign a build SOW, asset by asset: what the build produces, who owns it if the contract says nothing, and the specific sentence that closes the gap. It takes about twenty minutes to go through with a vendor, and a vendor who gets uncomfortable during it is telling you something useful.

## AI feature IP ownership splits across five assets, not one

A full build does not produce "the software." It produces at least five separable things, and they live in different places under different rules:

1. **Application code**: the API, the UI, the retrieval and orchestration logic, the infrastructure as code.
2. **The fine-tuned model**, if there is one: training data, training config, and either weights or a provider-side artefact.
3. **Prompts and system instructions**: including the version history and the reasoning behind each change.
4. **The eval set**: labelled examples, scoring rubrics, judge prompts, and the scores themselves.
5. **The vector store**: chunking strategy, embedding model and version, the index, and the ingestion pipeline that keeps it current.

Standard work-for-hire language transfers the first one cleanly and the other four either partially or not at all. Worth knowing if you are contracting in the Netherlands: under the Auteurswet, copyright in commissioned software vests in the contractor who wrote it, and an actual assignment needs a written deed. A clause saying the client receives "a perpetual, worldwide licence to use the deliverables" is not an assignment. It reads like ownership to a non-lawyer and functions as permission to use something somebody else still owns. I am an engineer rather than a lawyer, but I have read enough of these SOWs to know which sentence the vendor's template reaches for.

## The fine-tune is less about copyright than about whose account holds it

Here is the part buyers get wrong most often. If your fine-tune runs on a closed provider, there are no weights to own. A fine-tuned model on OpenAI is an artefact inside one organisation account; you cannot download it, export it, or move it to another vendor's account. So a beautifully drafted fine-tuned model ownership clause assigning you "all intellectual property in the trained model" can be fully honoured and still leave you with nothing you can run.

![AI Feature IP Ownership: Who Owns the Model at Handover?](/images/blog/ai-feature-build-ip-ownership/1.jpg)

Which makes the practical controls different from the legal ones. Insist the fine-tuning job runs in **your** provider organisation, billed to your payment method, with the vendor added as a member. Then the model object is yours by position, not by argument. Second, require delivery of the training and validation data in a documented format plus the exact hyperparameters, base model snapshot, and the script that produced the job. That is the reproduction kit. With it, a new engineer can rebuild an equivalent model in a day. Without it, they are guessing at epochs and learning rates against a model they cannot inspect.

If the base model is open weight (a Llama, Mistral or Qwen variant), the fine-tune is usually a LoRA adapter of a few hundred megabytes, and you can genuinely hold the file. Ask where the adapter is stored and get it into your own object storage from the first training run, not at handover. Most builds should not be fine-tuning at all, which is a separate conversation I have laid out in [the 20-minute RAG versus fine-tuning decision](/en/blog/rag-vs-fine-tuning-decision-flowchart), but if yours does, these two controls are the whole game.

## Prompts carry the tuning, and almost nobody schedules their delivery

The prompts are where months of iteration actually accumulate. Not the current text, which anyone can copy out of a log, but the history: the edit that fixed the refusal loop, the few-shot example added after a customer complaint, the constraint that looks arbitrary and exists because the model kept inventing a field name.

Three things to require. The prompts live in your repository or your own prompt registry, not the vendor's tooling subscription. The version history comes with them, with each version traceable to the eval run that justified it. And the vendor documents the non-obvious constraints in the file itself rather than in their head. If you have [prompt versioning and regression testing](/en/blog/prompt-versioning-regression-testing) set up properly, this requirement costs the vendor nothing because the artefacts already exist. If they have to assemble it at handover, it was never really being versioned.

One more clause worth adding, and expect friction: a vendor who built your prompts may reasonably want to reuse general patterns on other clients. That is fine. What should not be fine is reusing your domain-specific examples, your labelled edge cases, or your taxonomy. Carve the line at your data and your business logic, not at generic technique.

## The eval set is the asset I would fight hardest for

If I could keep only one of the five, it would be this one. The eval set is the only artefact that lets a different engineer change anything safely. Lose the code and you rewrite it. Lose the eval set and you have no idea whether your rewrite is better or worse than what shipped, which means every subsequent change is a coin flip dressed up as a release.

It is also the asset with the strongest default claim against you. The labels were often produced by the vendor's people, sometimes with an LLM judge the vendor wrote, stored in the vendor's eval platform. Under EU law a curated dataset can attract database rights of its own, separate from any copyright in the code. So name it explicitly: the labelled examples, the rubric, the judge prompts, the historical scores, and the harness that runs them are client property and get delivered in a portable format. I have written about what that harness looks like when it is doing real work in [the continuous eval loop nobody runs](/en/blog/llm-evaluation-production-continuous-eval). For contracting purposes the important thing is that it has a name in your SOW.

## Re-embedding is cheap, rebuilding the pipeline is not

Buyers worry about the vector index and should not, much. Embeddings are derived data. If you hold the source documents and the ingestion code, you can regenerate the index, and for most corpora the embedding cost is modest.

The expensive part sits around it: the chunking logic that took four iterations to stop splitting tables in half, the metadata schema that makes filtering work, the deduplication rules, the incremental update job, and the recorded embedding model version. Change the embedding model and your retrieval quality moves, so "which model and which version produced this index" belongs in the handover document. The real AI vendor lock-in risk here is a managed index inside a vendor-controlled account with no reproducible pipeline next to it. Then you are not switching vendors, you are re-running a discovery project.

## "All deliverables" is the clause that only sounds like ownership

Two sentences to compare. The one in most templates: *"Upon final payment, Client receives all rights to the deliverables."* The one that does the job:

> Client owns all Work Product, defined to include application source code, infrastructure definitions, prompts and their version history, training and validation datasets, fine-tuned model artefacts and adapter weights, training configurations, evaluation datasets, rubrics, judge prompts and scores, embedding and chunking configurations, and ingestion pipelines. Contractor assigns all intellectual property rights in the Work Product to Client by written instrument upon creation. Where an asset cannot be assigned, Contractor will deliver it and grant Client an unrestricted transferable licence. All assets are created in, or exported to, Client-controlled accounts and repositories.

The difference is the enumeration. "Deliverables" means whatever your acceptance criteria listed, and if those criteria never mentioned an eval set, the eval set is not a deliverable. This is the same failure mode as vague acceptance language, which I have covered in [acceptance criteria that survive a milestone fight](/en/blog/ai-feature-acceptance-criteria-contract). Attach your asset list to the SOW and tie the final milestone payment to its delivery, not to the feature being live. Milestone structure matters here, and [milestone-based SOWs beat calendar-based ones](/en/blog/ai-feature-build-milestones-payment) partly for this reason.

## Five questions, asked before signature

- Which provider account will the fine-tuning job and the model artefact live in, and whose card pays for it?
- Where do prompts and their version history live on day one, and does that location survive the contract ending?
- Is the eval set named in the SOW as client property, including the judge prompts and historical scores?
- Can a new engineer rebuild the vector index from the source documents using code I hold, without calling you?
- Does the contract assign rights, or license them?

Add one more if you are evaluating multiple bidders: ask each to describe their last handover to a client who took the work in-house. The answers separate vendors fast, and it pairs well with the rest of [the technical questions worth asking before you sign](/en/blog/vet-ai-vendor-before-you-sign).

A Full Build with me runs six to twelve weeks and ends with the handover spelled out in advance: clean code, documentation, the eval set, prompt history, and a walkthrough with whoever will own it next. If you want that list written into the SOW before you commit, the scope is on the [services page](/en/services) and you can bring the draft contract to a [first conversation](/en/contact).
