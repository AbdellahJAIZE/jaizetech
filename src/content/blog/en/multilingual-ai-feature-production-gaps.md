---
title: "Multilingual AI Feature Production: Why Dutch Breaks First"
description: "Your evals pass in English and support flags odd Dutch. Multilingual AI feature production needs per-locale eval slices and monitoring split by language."
published: "2026-12-17"
tags: ["LLM evaluatie", "productie AI", "meertaligheid", "prompt versioning"]
ogImage: "/images/blog/multilingual-ai-feature-production-gaps/cover.jpg"
primaryService: "hardening"
---
---
title: "Multilingual AI Feature Production: Why Dutch Breaks First"
description: "Your evals pass in English and support flags odd Dutch. Multilingual AI feature production needs per-locale eval slices and monitoring split by language."
published: 2026-12-17
tags: ["LLM evaluation", "production AI", "multilingual", "prompt versioning"]
ogImage: "/images/blog/multilingual-ai-feature-production-gaps/cover.jpg"
primaryService: "hardening"
slug: "multilingual-ai-feature-production-gaps"
---

The feature was a billing assistant for a Dutch SaaS company. In English it answered a procurement manager at an insurer with: "I've checked your contract. The invoice can be amended under Billing settings until the 15th." In Dutch, same customer, same question, it produced: "Hoi! Geen zorgen hoor, je kunt je factuur gewoon zelf nog even aanpassen." Factually close enough. Tonally, it had just addressed a 40-year-old procurement lead at an insurance company like a friend helping with a Netflix password, and the hedge "gewoon nog even" quietly dropped the deadline. The eval suite was green, because every case in it was written in English. That gap is what multilingual AI feature production actually means in practice, and almost nobody budgets for it.

I see this at the same moment in the lifecycle every time. The feature works, it has been live for a few weeks or months, and the first non-English market goes live as a rollout item rather than a build item. Support starts flagging things that are hard to write up: the answer was not wrong, it just felt off. Someone asks whether it is a prompt problem or a model limit. Nobody can answer, because there is no measurement split by language.

Below are the five mistakes I keep finding when I open up a stack at that point, and what the fix looks like in each case. None of them require a rebuild. All of them require admitting that your quality data covers one language.

## Multilingual AI feature production is a hardening job, not a build job

The pilot ran in English because your team runs in English. Not your customers. Product writes specs in English, engineers write prompts in English, the eval golden set was authored by whoever built the feature, and code review happens in English. So the language your quality signal covers is the language of your internal documentation, not the language of your traffic. In a Dutch company shipping to NL, DE and BE, that can mean 60 to 80 percent of real conversations happen in a language nobody has ever formally tested.

The distinction matters mostly for how you fund the work. The architecture is fine. Retrieval works. Tool calls fire. What is missing is a per-locale view of quality, which is exactly the sort of thing that never makes it into the original scope, because at build time there was only one locale and the eval set that shipped with it looked complete.

## Mistake 1: treating register as a styling preference

The je/u problem is the one Dutch teams notice first, and it is usually mishandled as a tone setting. Someone adds "use formal Dutch" to the system prompt, the next three test messages come back with "u", and the ticket is closed. Then it drifts. Around turn ten the model starts mixing: "u kunt je account" in one sentence, or the formal "u" in the greeting and informal verb forms in the body. The failure is not that it chose wrong, it is that it chose repeatedly, per sentence, with nothing enforcing consistency across a session.

![Multilingual AI Feature Production: Why Dutch Breaks First](/images/blog/multilingual-ai-feature-production-gaps/1.jpg)

German is worse, because Sie/du carries more social consequence and the agreement errors are more visible. French drops the vous/tu line in an equally sharp place. And the deeper problem is that register is not a binary. Dutch business writing has a flat, slightly blunt directness that reads as professional in Amsterdam and as rude when the same prompt is translated into French. A model optimised on English politeness conventions will reach for softeners ("Ik hoop dat dit helpt!", "Laat gerust weten of…") that no Dutch support agent writes.

The fix is to stop treating je vs u AI chatbot tone as prompt wording and start treating it as a tested property. Pick the register per locale deliberately, write it as a rule your evaluator can check (formal second person throughout, no exclamation marks, no softening closers), then test it at conversation length rather than on single turns. Register breaks the same way [tone drifts in long conversations](/en/blog/ai-chatbot-tone-drift-long-conversations): it holds beautifully at turn three and quietly falls apart at turn eighteen, which is precisely where single-turn evals never look.

## Mistake 2: your eval set inherits the pilot's blind spot

When teams accept that they have a language problem, the first instinct is to grow the eval set. More cases, broader coverage, maybe a thousand instead of two hundred. That mostly adds cost without adding information, because a bigger English set is still an English set.

What you need instead is a slice. Take the cases you already have, and for each language you serve, build a native version. Native, not translated. If you machine-translate your golden set into Dutch, you get Dutch-shaped English, and your model will answer it better than it answers real Dutch traffic, because real users write short, elliptical, regionally flavoured messages with typos and mixed-language product names. Pull your slice from actual logs instead: sample a few hundred real conversations per language, have a native speaker label them, and keep the ugly ones.

Then run your existing metrics per slice. If you already have [retrieval, faithfulness and groundedness gates](/en/blog/rag-evaluation-metrics-production), you do not need new metrics for LLM multilingual evaluation. You need the same metrics reported per language, with a separate pass threshold per language. The number that matters is not the overall score, it is the spread between your best and worst locale. I have seen that spread be the single most useful chart in a hardening engagement, because it converts "Dutch feels worse" into a figure someone can own.

One thing to watch in the slice: retrieval. If your corpus is English and your users ask in Dutch, you have a cross-lingual retrieval problem on top of a generation problem, and the two look identical from the outside. A bad Dutch answer grounded in correctly retrieved English documents needs a prompt fix. A fluent Dutch answer grounded in nothing needs a retrieval fix. Log the retrieved chunk language alongside the query language and the distinction becomes obvious in an afternoon.

## Mistake 3: assuming failure rates are flat across languages

They are not, and this is where the real risk lives. In the stacks I have measured, the same model with the same prompt produces more unsupported claims in Dutch and French than in English on identical questions, and it produces them with the same confident surface. Fluency is not evidence of grounding. A model can write perfectly idiomatic Dutch about a refund policy that does not exist.

Refusals skew too, in both directions. I have seen a feature refuse a benign Dutch request it happily answered in English, and I have seen it answer a borderline request in Dutch that it correctly declined in English. Safety behaviour and instruction-following are trained unevenly across languages, and the gap widens on the smaller, cheaper model tiers that cost pressure pushes you toward. If you route traffic by tier, your Dutch users may be sitting behind a weaker model than your English users and nobody decided that on purpose.

Practically: add language as a dimension to whatever you already do for [hallucination triage](/en/blog/llm-hallucination-in-production) and [over-refusal tracking](/en/blog/llm-over-refusal-production). Not a separate system. A column.

## Mistake 4: a translation layer in a multilingual costume

The architecture I argue with most often is translate in, process in English, translate out. It is appealing because it concentrates all your quality work in the language you can review. The problem is that the translation layer vs native multilingual prompting choice is not a neutral implementation detail, it changes what the feature can do.

Translating in strips the signal you need. Formality level, regional phrasing, the politeness distinction, whether the customer is angry, the exact product name they typed: all of that flattens into generic English. Translating out then has to reconstruct register it was never told about, which is how you get the "Hoi! Geen zorgen hoor" opening. You have also added two more failure points and two more latency hops to every request, and translation errors compound invisibly because nobody logs the intermediate English.

There are cases where a translation layer is the right call. If your domain corpus genuinely exists only in English and your volume in other languages is low, round-tripping the retrieval query while generating natively can be a reasonable compromise. What is not reasonable is round-tripping the user's message and the final answer and then calling the result multilingual support. Generate in the target language, give the model native few-shot examples written by someone who actually works in that language, and keep the user's original text in context.

## Mistake 5: one confidence number covering every locale

If your feature gates on a confidence score, a similarity threshold, or a judge model's rating, check whether that threshold was calibrated on English data. It almost certainly was. A 0.82 groundedness score does not mean the same thing in Dutch as in English if your judge is itself stronger in English, and an LLM judge grading Dutch output is a second evaluation problem hiding behind the first one.

Two things help. Calibrate thresholds per language against human labels from your native slice, and validate the judge by having a native speaker grade a sample of its verdicts before you trust it to grade anything. If the judge and the human disagree more in Dutch than in English, your Dutch dashboards are decoration. This interacts with [non-determinism](/en/blog/llm-non-determinism-production) in an unpleasant way, because run-to-run variance plus an uncalibrated judge means you cannot tell a regression from noise in the locale where you most need to.

## What to ask before a vendor says "it supports multiple languages"

Four questions, and the answers are usually revealing:

- **Show me your eval results broken down per language, with the threshold you use for each.** If the answer is one aggregate number, there is no per-language quality control.
- **Was your evaluation set translated or authored natively?** Translated sets inflate scores.
- **Does generation happen in the target language, or do you translate in and out?** Ask them to show the prompt.
- **How do you version and test prompt changes per locale?** A prompt edit that improves English can regress Dutch, which is why [prompt versioning with regression tests](/en/blog/prompt-versioning-regression-testing) has to run per language or it is not protecting you.

For your own team, the first week of work is smaller than it sounds. Tag every request with a detected language, split your existing dashboards by that tag, and sample fifty real conversations per locale for a native speaker to read. You will know within days whether your AI feature Dutch language quality problem is a prompt problem, a retrieval problem, or a model tier problem.

That diagnostic plus the repair work is a Production Hardening engagement: three to six weeks to build the per-locale eval slices, split your monitoring by language, calibrate the thresholds, and version prompts so a change in one language cannot silently break another. The [services page](/en/services) covers what that includes, and if Dutch or German traffic is already in production while your evals are still English-only, [get in touch](/en/contact) and we will start with the slice that worries you most.
