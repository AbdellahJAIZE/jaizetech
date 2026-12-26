---
title: "Insurance Underwriting POC Audit: What AUC Never Tells You"
description: "An insurance underwriting POC audit checks what AUC misses: proxy bias, decision logs, and reason codes before a real applicant is declined."
published: "2026-12-26"
tags: ["insurance underwriting", "POC audit", "EU AI Act", "bias in AI", "explainability"]
ogImage: "/images/blog/insurance-underwriting-ai-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
What does your model actually say to the person it declines? Not the score, not the SHAP waterfall, not the feature importance chart in the notebook. The sentence. A pilot underwriting model holding a 0.84 AUC can be genuinely good at ranking risk and still have no mechanism at all for telling a 34-year-old applicant in Rotterdam why she was quoted 41% above base rate, or why the loan she was pre-approved for on Tuesday got refused on Thursday.

Most of an **insurance underwriting POC audit** week goes to that gap, not to the metric. The metric is usually fine. Teams that get as far as a pilot are competent: they split properly, they check for leakage, they report Gini against the incumbent rules engine and they can tell you the lift in the top decile. What they generally cannot tell you is which of their 180 features is a stand-in for ethnicity, where the decision record lives, or who is allowed to overturn the model before the quote reaches the customer.

So here is a hypothetical I will use throughout, because it compresses the pattern I keep running into. A mid-size Dutch insurer has a gradient-boosted model that prices motor and home policies, trained on eight years of claims history, validated by two data scientists, and signed off internally in a slide that reports AUC and calibration curves. They want to go live in Q1 on a 5% traffic slice. Everything below is what a week of measurement does to that plan.

## The pilot priced well. Nobody timed the decline letter.

The first thing worth measuring is not statistical. It is procedural: take twenty real-shaped applications, run them through the pilot, and try to produce, for each one, a written explanation that a non-technical service agent could read to the applicant within the two weeks a complaint response normally allows. Then record how long each one took and how many required a data scientist.

In the hypothetical, the answer is that fifteen of them take under a minute (the model agreed with the old rules engine, so the existing letter template still works), three take about half an hour each, and two cannot be produced at all without re-running the notebook. Those last two are the whole problem. They are the cases where the model disagreed with the rules engine, which is precisely the value the model was supposed to add. The pilot is best exactly where it is least explainable.

That asymmetry does not show in any goodness-of-fit number. AUC measures ranking quality across a population. A complaint is a single row, pulled months later, with a specific applicant attached and a specific regulator-shaped question behind it. The same mismatch between aggregate metric and single-case reality shows up in fraud work, where [a confusion matrix hides the cases that actually generate escalations](/en/blog/ai-fraud-detection-poc-audit). Underwriting just has a shorter fuse, because the subject of the decision is a named customer who paid for an answer.

## What an insurance underwriting POC audit checks that AUC never shows

The audit is a blast-radius exercise, not a modelling exercise. I am not trying to beat the team's model or re-derive their validation. I am trying to establish what happens on the worst realistic day, which in this domain is a formal complaint from a declined or heavily surcharged applicant, forwarded by a Geschillencommissie or arriving through the AFM, with a demand to explain the decision and demonstrate it was not discriminatory.

![Insurance Underwriting POC Audit: What AUC Never Tells You](/images/blog/insurance-underwriting-ai-poc-audit/1.jpg)

Concretely, the week covers six things. Whether every decision produces an immutable record containing the model version, the exact input vector, the score, the band, and the policy version in force at that moment. Whether reason codes are generated at inference time or reconstructed afterwards (reconstruction is not evidence, because the model has usually moved). Whether a proxy analysis exists for protected characteristics, and what the measured disparity actually is. Whether a human review gate exists before the price goes out, and what it is authorised to change. Whether anyone has written down the thresholds at which the model is considered to have failed. And whether the technical documentation required for an Annex III system exists as something other than a slide deck.

Two of those are usually present in a pilot. The other four almost never are, because they are not part of getting a model to score well, and the pilot was correctly optimised for scoring well. That is also why a [POC audit](/en/blog/what-is-a-poc-audit) is a diagnostic week rather than a build: the output is a ranked punchlist against a ship date, not working code.

## Postcode, device type, and the name field you thought you dropped

The team in the hypothetical did the obvious thing. No gender field, no nationality, no ethnicity, no health data beyond what the product legitimately requires. Direct identifiers stripped before training. This is where most teams believe the discrimination question has been answered, and it is where a credit scoring AI audit or an underwriting one tends to find the real exposure.

Four features survived anonymisation and carry protected information anyway:

- **Postcode at PC4 or PC6 level.** CBS publishes income and household composition per postcode. So does every data vendor. A six-digit postcode in the Netherlands often resolves to a single street segment, and in the four big cities that correlates strongly with migration background. The model does not need an ethnicity column when it has a map.
- **Device and channel.** User agent, whether the application came in on mobile at 23:00, whether the applicant used iDEAL or a credit card. These correlate with income and age, and in an insurance context they correlate with claim behaviour for reasons that are partly about risk and partly about who has a credit card.
- **The name field, dropped from features but not from the pipeline.** I have seen first names persist in a derived feature (name length, a title-derived gender flag, or a vectorised text field someone forgot was concatenated) and I have seen them persist because the training table was joined on a key that carried them along. Check the feature vector that actually reaches the model, not the feature list in the documentation.
- **Employment contract type and years at current address.** Both are legitimate risk signals. Both also track migration status and age closely enough that the resulting disparity needs to be measured rather than assumed away.

The measurement itself is uncomfortable and necessary: you need proxy or self-declared sensitive attributes for a test set purely to compute group-level outcomes, which means a documented lawful basis for processing them for bias testing and a hard wall between that dataset and anything production-facing. The thing nobody tells you is that EU law gives you no bright-line number here. There is no four-fifths rule to hide behind. Indirect discrimination under the Algemene wet gelijke behandeling turns on whether a neutral criterion disadvantages a protected group and whether the insurer can objectively justify it. So you pick your own thresholds for an acceptable disparate impact AI model outcome, write down why, and be ready to defend the reasoning. A pilot with no documented threshold has not made a choice, it has deferred one onto whoever is in the room when the complaint lands. The same dynamic plays out in [recruitment screening pilots, where high agreement with human reviewers masks who gets filtered out](/en/blog/ai-recruitment-screening-poc-audit).

## Annex III status arrives the moment a real applicant gets a different price

Creditworthiness assessment and risk pricing for life and health insurance sit explicitly in Annex III of the EU AI Act. Motor and property pricing may not, depending on how the system is built and what it touches, and that distinction is worth getting a lawyer to confirm rather than guessing at. But in the hypothetical above, the same platform is intended to price multiple lines, and an insurer running one model family across products should assume EU AI Act high-risk insurance obligations apply to the whole thing rather than litigate the boundary internally.

What that means technically, whatever the final shape of the implementation timeline arguments, is a set of requirements that have not changed: a risk management system, data governance with documented representativeness and bias examination, technical documentation, automatic logging over the system's lifetime, transparency sufficient for the deployer to interpret output, effective human oversight, and demonstrated accuracy and robustness. On top of that, GDPR Article 22 already restricts solely automated decisions with legal or similarly significant effects, and an insurance price is comfortably in that territory.

None of those are model work. They are engineering and process work, and they take weeks, which is why they have to be costed before the launch date is announced rather than after. I have written a longer walkthrough of [what the Act asks of Dutch software teams](/en/blog/eu-ai-act-checklist-dutch-software-teams), and the short version for underwriting is that logging and human oversight are the two that pilots fail hardest.

## Regulator-grade explanation versus data-scientist explanation

A data scientist explains a decision with feature attributions: postcode contributed +0.08, vehicle age contributed +0.03, prior claims contributed +0.21. This is true, useful for debugging, and close to worthless as a customer-facing explanation. It describes the model's internal arithmetic, not the reasoning the insurer is accountable for.

The explanation that holds up names the factors in the applicant's own circumstances, states them in business language, is reproducible from stored data months later, and is consistent with the insurer's published acceptance policy. Something like: the surcharge reflects two claims in the past three years, the vehicle's theft classification, and an address in a higher-claim-frequency area, with the relevant weighting set out in the acceptance framework version 4.2.

Getting there requires explainability AI underwriting work at inference time, not analysis time. Reason codes have to be generated and stored with the decision, mapped to a maintained catalogue of business-language statements, and versioned alongside the model. The minimum record I push teams toward looks like this:
decision_id
applicant_ref (pseudonymised, re-linkable under access control)
model_id + model_version + training_data_snapshot_id
feature_vector (stored, not recomputed)
score, band, price_impact
reason_codes[]  -> mapped to explanation_catalogue_version
policy_version
human_review: {required: bool, reviewer_id, action, rationale}
timestamp, retention_class

If the feature vector is recomputed at complaint time rather than stored, the explanation is an approximation of a decision you can no longer reproduce. Retraining, a changed upstream data source, or a silently updated third-party enrichment feed all break it. That is a [logging problem rather than a model problem](/en/blog/ai-audit-trail-production-logging), and it is cheap to fix in week one and expensive to retrofit after six months of live decisions.

## Where the reviewer has to sit

Human oversight is where most pilots quietly cheat. The design on paper says a human reviews the model's output. The implementation says a human can look at a queue of decisions after they have been sent, which is monitoring, not oversight. The applicant already has the price.

The useful question is narrow: which decisions must a human see before the quote leaves the building, and what is that person actually empowered to do? A workable gate for the hypothetical insurer puts a mandatory pre-issue review on declines, on surcharges above a defined percentage of base rate, on any case where the model disagrees with the rules engine beyond a set margin, and on any applicant flagged by the model's own uncertainty estimate. That is perhaps 3 to 6% of volume in a typical book, which is a staffing conversation with a real number attached rather than a governance abstraction.

The reviewer also needs authority to override, a required free-text rationale when they do, and no performance metric that punishes overriding. An oversight function measured on throughput becomes a rubber stamp within a quarter. And the override data is the most valuable monitoring signal you will get: a reviewer overturning the same pattern repeatedly is telling you something about the model that no offline eval will.

If your underwriting or credit-scoring pilot is heading toward a real applicant in the next quarter, a one-week POC Audit is the engagement that answers these questions before the first policy prices: proxy analysis, decision logging, explanation pipeline, review gate, and a 90-day plan with the fixes ranked against your ship date. The [services page](/en/services) sets out what the week covers, and you can bring me the pilot and the launch date through [contact](/en/contact).
