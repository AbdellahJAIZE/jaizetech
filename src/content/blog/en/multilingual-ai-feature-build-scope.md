---
title: "Why a Multilingual AI Feature Build Needs Five Scopes"
description: "A multilingual AI feature build isn't a translation task. See the five line items that get mispriced and what belongs in the SOW before you sign."
published: "2026-12-26"
tags: ["multilingual AI", "AI feature development", "software scoping", "LLM evals", "Dutch SaaS"]
ogImage: "/images/blog/multilingual-ai-feature-build-scope/cover.jpg"
primaryService: "ai-features"
---
"Add Dutch and English" is the cheapest-sounding line in an AI feature SOW and one of the most expensive to actually deliver. Buyers read it as a translation task: the system prompt gets a second version, the UI strings get a locale file, done. Two days of work bolted onto a ten-week build.

That read is wrong in a specific way. A **multilingual AI feature build** does not duplicate a translation layer, it duplicates a judgment layer. The prompt is one artefact among five that need per-language work, and three of those five cannot be done by the engineer who wrote the English version. They need someone who can tell the difference between Dutch that is grammatically correct and Dutch that a Dutch customer would accept from a company they pay money to.

What follows is a scope walk-through for a hypothetical but entirely ordinary case: a Dutch SaaS company with roughly 3,000 business customers, commissioning a support-ticket feature that drafts replies in the customer's own language. Dutch and English, nothing exotic. I want to show where the extra weeks land, which ones are negotiable, and what belongs in the SOW before anyone signs it.

## Why "one extra language" is not one extra line item

The instinct to price language as a thin layer comes from regular software, where it mostly is. In a normal web app, adding Dutch means extracting strings into a resource bundle, handing the bundle to a translator, and wiring up a locale switch. The logic is language-agnostic. The tests are language-agnostic. A date format might bite you, and that is roughly the end of it.

LLM features break that model because the output *is* the product. There is no string table holding the answer. The answer is generated per request, and its quality in Dutch is not inherited from its quality in English. You can have a feature that writes excellent English replies and stilted, oddly formal, faintly machine-translated Dutch replies, and nothing in your test suite will tell you, because your test suite was written by people reading English.

I have written about [what this looks like after launch](/en/blog/multilingual-ai-feature-production-gaps), when a Dutch-language feature degrades in ways the English metrics never surface. This piece is the other end of the lifecycle: pricing that work before it exists, so it arrives as week-one scope rather than a week-six change request with a renegotiation attached.

## What a multilingual AI feature build actually prices, in five parts

When I scope bilingual work, I break it into five line items, because they have different costs, different owners, and different risk profiles. Collapsing them into "multilingual support" is how the estimate goes wrong.

![Why a Multilingual AI Feature Build Needs Five Scopes](/images/blog/multilingual-ai-feature-build-scope/1.jpg)

**1. Prompt and persona, per language.** Not translated. Drafted. More on this below.

**2. Language detection and routing.** Deciding which language a given request is in, and what happens when that decision is wrong or ambiguous. A ticket in Dutch with an English error message pasted into it. A customer who writes Dutch but has `en-GB` in their account profile. A two-line ticket that is genuinely undetectable. This is small engineering work, maybe two or three days, but it needs an explicit fallback rule and that rule is a product decision, not a technical one.

**3. Retrieval content coverage.** If the feature retrieves from a knowledge base, you need to know what language that knowledge base is in. A Dutch question answered from English-only documentation produces a reply that is correct in substance and wrong in register, because the model is translating source material on the fly while also trying to answer. Either you accept that, or you budget for translating the corpus, which is a content project with its own timeline that is not the engineer's.

**4. The eval set, per language.** The item buyers consistently under-price. Also below.

**5. Native QA before launch.** A reviewer who speaks the language natively, reading real generated output, for both languages, before anything goes live. Budget actual hours for this and name who does it.

Five items, and only the second is pure engineering. That ratio is the whole point. A **bilingual AI feature scope** is mostly linguistic and editorial work wearing a technical label, which is exactly why a vendor who only staffs engineers will quote it low and deliver it badly.

## Tone and persona cannot be translated into place

Take the support-ticket case. The English persona for the reply drafts is straightforward: warm, direct, first name, contractions, short sentences, apologise once and then fix the problem. Anyone who has written B2B support copy knows that register.

Now write the Dutch one. Do you use *je* or *u*? That is not a stylistic preference, it is a positioning decision about the brand, and for a SaaS company selling to Dutch SMEs it genuinely goes either way. If you pick *u*, the warm-and-contractions instruction from the English prompt starts fighting the formality, and the model resolves that fight by producing Dutch that sounds like a letter from a municipality. If you pick *je*, you need to decide whether that holds when the ticket is from a customer's finance department about an invoice dispute.

Then the smaller things, which are not small in aggregate. Dutch apology conventions are flatter than English ones, so a literal translation of "I'm so sorry to hear you've been experiencing this issue" lands as insincere padding. English support writing leans on hedges ("it looks like", "you may want to try") that in Dutch read as evasive rather than polite. Product terms are a per-term decision: your Dutch customers say "dashboard" and "login", they do not say "bedieningspaneel", and a translator working without product context will sometimes helpfully localise the terms your users recognise.

None of this is solvable by passing the English system prompt through a translation step. It is a drafting task with a native speaker who understands the product, followed by iteration against real output. In my experience that is three to five days per additional language for a feature of this size, and it recurs in smaller form every time the persona changes.

## The eval set doubles, and the pass bars do not match

Here is the part that reliably surprises people. If your English eval set has 120 cases, your bilingual eval set does not have 120 cases with a language flag. It has roughly 240, because translating the English cases gives you Dutch tests of English problems.

Dutch support tickets fail differently. Compound words break naive keyword matching and sometimes retrieval. Dutch customers tend to write shorter, blunter tickets, which means less context for the model to work with. You get code-switching inside a single sentence, which English-language tickets almost never contain. Regional spelling and informal abbreviations that no English test case anticipates. A real **multilingual eval set** needs cases sourced from actual Dutch tickets, not derived from English ones.

And the pass bars genuinely differ. Suppose your English draft-quality gate is "85% of drafts need no edit before sending", measured by support agents. The honest Dutch bar at launch is lower, maybe 75%, for reasons that have nothing to do with effort: less Dutch-language training data in the underlying model, a smaller internal corpus, fewer reference examples to iterate against. Pretending the bars are equal produces one of two bad outcomes. Either you block launch on an English-equivalent Dutch number you cannot hit yet, or you quietly average the two languages into one metric and ship a feature that is good in English, mediocre in Dutch, and green on the dashboard. The [gap between passing evals and actual complaints](/en/blog/llm-eval-pass-rate-user-complaints-gap) widens fast when the metric hides a language split.

Write the two bars separately into the acceptance criteria. Write down why they differ. Write down what the Dutch bar should be at month three, and whose job it is to get it there.

## The worked scope: where the weeks land

For the support-ticket feature, assume the single-language English build is ten weeks: ingest, retrieval over the help centre, draft generation, an agent review UI, evals, deploy, monitoring. Adding Dutch properly adds somewhere in the region of two and a half to three weeks of build time, distributed roughly like this:

- Persona and prompt drafting in Dutch, with iteration against output: **4 days**
- Detection, routing, and the ambiguous-input fallback rule: **3 days**
- Dutch eval cases sourced from real tickets, plus per-language scoring and reporting: **5 days**
- Native Dutch QA pass on generated output, with a fix cycle afterwards: **3 days**
- Monitoring split by language, so Dutch quality is visible separately from day one: **1 day**

That is sixteen days, call it three weeks, and it assumes your help centre already exists in Dutch. If it does not, the content translation runs in parallel on your side and becomes the critical path, not the engineering.

Two things about that list matter more than the numbers. First, the eval work is the largest single item, and it is the one most likely to get cut when the timeline tightens, which is precisely backwards. Second, the Dutch work cannot all run in parallel with the English build. The persona drafting needs a working English version to react to, and the QA pass needs generated output to read, so a meaningful chunk of it lands late and compresses the end of the project if nobody planned for it. The [layered view of a full build](/en/blog/full-ai-feature-build-scope-cost) applies here: language cuts across every layer rather than sitting in one.

## What stays single-language on purpose

Not everything has to be bilingual, and saying so explicitly is a legitimate scope line rather than a corner cut. For this feature I would argue for keeping several things in one language and writing that into the SOW:

**The agent-facing review UI.** Your support team is internal, they read English, and translating the admin interface buys nothing a customer ever sees.

**The system's internal reasoning and logs.** Keep them in English. You want one searchable log format, and engineers debugging at 23:00 should not be reading Dutch trace output.

**Low-volume edge flows.** If 2% of tickets hit a particular niche path, serving that path in English with a clearly worded handoff to a human is a defensible launch decision, and far better than a half-tuned Dutch draft nobody evaluated.

Making these explicit protects you twice. It stops the vendor charging for bilingual coverage you do not need, and it stops a stakeholder in week eight discovering an English-only screen and treating it as a defect.

## What to put in the SOW before you sign

Three questions, and vague answers to any of them mean the language work is not actually priced.

**Who writes the non-English persona, and is that person named?** If the answer is "the model handles it" or "we'll use a translation service", nobody has budgeted the drafting. Naming the person is how you find out. The same logic applies to [the named-engineer clause](/en/blog/ai-build-named-engineer-clause): unnamed work is unowned work.

**How many eval cases per language, and are the pass bars separate?** You want numbers and two distinct thresholds. One blended quality number across languages is a metric designed to hide a problem.

**Who does native QA, for how many hours, before launch?** A real answer sounds like "a native Dutch speaker, twelve hours, reading 150 generated drafts across the main ticket categories, in week nine, with a fix cycle in week ten". Anything less specific than that means it will be done by whoever is free, at the end, under time pressure. If you are still assembling the requirements, [a structured spec](/en/blog/ai-feature-spec-template-vendor-quotes) makes these answers comparable across quotes instead of a matter of trust.

A Full Build runs six to twelve weeks and covers the AI feature plus the product around it, end to end. For a bilingual feature that means the per-language persona work, the split eval set and the native QA pass are line items in week one with hours attached, not discoveries in week six. If you are scoping one now, the [services page](/en/services) sets out what that includes, and [contact](/en/contact) is the place to send the requirements you already have.
