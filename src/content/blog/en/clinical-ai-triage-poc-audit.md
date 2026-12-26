---
title: "AI Triage POC Audit: Why 91% Accuracy Hides the Real Risk"
description: "A clinical AI triage POC audit exposes what pilot accuracy scores never show: red-flag sensitivity, Annex III exposure, and untested escalation paths."
published: "2026-12-26"
tags: ["AI triage POC audit", "clinical AI", "EU AI Act", "medical device regulation", "healthtech"]
ogImage: "/images/blog/clinical-ai-triage-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
A 54-year-old man types into a symptom checker at 22:40: chest tightness for two hours, worse on the stairs, slightly short of breath, no arm pain. He mentions a stressful week. The assistant latches onto "stress", asks two questions about sleep, and returns a calm, well-written answer: rest, avoid caffeine, call the huisarts in the morning if it persists. That transcript is invented. The failure mode is not, and it is the first thing I go looking for in an **AI triage POC audit**, because it is the case a pilot report structurally cannot show you.

The conversation above is coherent, empathetic and correctly spelled. It is also the single worst output that system could have produced that evening. A symptom checker that handled 400 internal test conversations and "agreed with the clinician in 91% of them" can contain that exact miss and still print a green number, since the 9% it got wrong is reported as one undifferentiated bucket rather than split by what happens to the patient when the system errs in that direction.

So here is the case-style walkthrough: a hypothetical but typical clinical pilot, what its own metrics claimed, and what a week of measurement would actually have found.

## The pilot that looked ready: 400 conversations, 91% agreement, zero red flags

Treat the setup as a scoping document rather than a story. A Dutch healthtech company has built a patient-facing triage assistant for a group of huisartsenposten. It takes free-text symptoms, asks follow-up questions, and returns an urgency recommendation roughly mapped onto NTS urgency classes, plus a suggested next step: self-care, call the huisartsenpost, or call 112. The pilot ran for six weeks with internal testers and a panel of volunteer clinicians writing vignettes. Headline result: 91% agreement with the reference clinician on urgency class, 4.6/5 on perceived helpfulness, median response time 3.2 seconds.

Three decisions are now on the table for January: open it to a real patient cohort behind a disclaimer, raise a Series A round partly on the pilot number, or spend a month hardening first. The founder wants to know which one is defensible.

The 91% is not a lie. It is an aggregate over a test set whose composition nobody chose deliberately. Vignette panels write what they can imagine quickly, which means a lot of common presentations and very few of the rare, time-critical ones. If the set contains 280 low-urgency cases and 11 genuinely emergent ones, the aggregate is a measure of how well the system handles sore throats. The emergent cases are a rounding error inside it.

## What a clinical AI triage POC audit checks that a pilot accuracy score never shows

The audit question is not "how often is it right". It is "what is the distribution of its errors across severity, and what happens downstream of each error class". Those are different measurements, and the second one is not a model question at all.

![AI Triage POC Audit: Why 91% Accuracy Hides the Real Risk](/images/blog/clinical-ai-triage-poc-audit/1.jpg)

Concretely, a week of measurement on this pilot would produce five things the pilot report does not contain. First, a severity-stratified test set: red-flag presentations separated out by category (cardiac, stroke, sepsis, ectopic pregnancy, meningitis in children, suicidal ideation) with enough cases per category to say something statistically. Second, per-category sensitivity with a confidence interval, not a global accuracy. Third, a tested escalation path, including out of hours. Fourth, an honest read on whether the thing is a medical device under MDR and a high-risk AI system under the AI Act, which in a triage product it almost certainly is. Fifth, the gap list between what exists and what a technical file needs, which on a first pilot is usually most of it.

This is the same shape of audit I run on other decision-support pilots. The vertical changes the stakes and the regulator, not the method: in an [insurance underwriting pilot](/en/blog/insurance-underwriting-ai-poc-audit) the headline metric is AUC and the hidden failure is subgroup performance; in [legal research](/en/blog/legal-research-ai-poc-audit) it is fluent prose over a fabricated citation. In clinical triage the hidden failure is false reassurance on a rare presentation, and the asymmetry is brutal. Over-triage sends someone to a huisartsenpost who did not need to go. Under-triage on a STEMI is a different category of event entirely, and no amount of good performance elsewhere offsets it.

## Sensitivity on red flags, and why the demo reported the wrong number

Split the hypothetical test set and the picture changes. Suppose the 400 conversations contain 7 cardiac presentations, and the system got all 7 right. The founder reads that as 100% sensitivity. The rule of three says that with zero observed failures in 7 trials, the 95% upper bound on the miss rate is about 3/7, roughly 43%. The honest statement from that evidence is "sensitivity on cardiac presentations is somewhere above 57%", which is useless for a go-live decision.

To claim a sensitivity of 90% or better on a red-flag category with no observed misses, you need on the order of 30 cases in that category. For a stronger claim, more. Multiply that across six or seven red-flag categories and the test set you actually need is several hundred clinically reviewed cases, each with a reference urgency agreed by someone qualified to set it. Building that set is real work, and it is the work that pilots skip because vignette writing is slow and the demo deadline was last month.

Two further things fall out of the stratified view. One is phrasing sensitivity: the same clinical picture written by a 54-year-old man in calm Dutch, by an anxious caregiver in English, and by someone with limited health literacy should not produce three different urgency classes. In my experience that is where clinical pilots lose the most ground, and it echoes what I have written about [why Dutch breaks first in multilingual AI features](/en/blog/multilingual-ai-feature-production-gaps). The other is conversational drift: red flags disclosed at turn 9, after the model has already committed to a low-urgency hypothesis, are weighted far less than the same red flag at turn 2. A pilot with short scripted conversations never tests that.

## Annex III does not wait for scale

The regulatory read is the part founders most often postpone to "after the pilot", and it is the part with the shortest fuse. Two regimes apply at once.

Under the Medical Device Regulation, software intended to provide information used to take decisions for diagnostic or therapeutic purposes is a medical device, and Rule 11 of Annex VIII puts it at class IIa at minimum, higher when a wrong decision could cause death or irreversible deterioration. A triage assistant whose output influences whether someone calls 112 sits squarely in that reasoning. Class IIa means a notified body, a technical file, clinical evaluation, and post-market surveillance.

Under the EU AI Act, Annex III point 5 lists emergency healthcare patient triage systems explicitly among the high-risk use cases, alongside the classification of emergency calls and the dispatching of first response services. Separately, Article 6(1) makes an AI system high-risk when it is a safety component of a product that already requires third-party conformity assessment under Union harmonisation law, which MDR class IIa does. Both routes land in the same place.

Neither of those thresholds is a volume threshold. There is no patient count below which an emergency triage system stops being Annex III. The classification attaches to intended purpose, which means it attached the day the product was specified. What changes when you put it in front of real patients is not the legal status but the exposure. I have written more on what that classification does to a build in [why a high-risk AI feature costs more than your vendor quoted](/en/blog/high-risk-ai-feature-build-scope); for a pilot, the practical consequence is that "we will do the regulatory work once we have traction" is a plan to rebuild the evidence base later from logs that were never designed to be evidence.

## The escalation path nobody exercised

Ask the pilot team to describe what happens when the assistant is unsure. You will usually get an answer about the model: a confidence threshold, a fallback message, a line in the system prompt saying to advise contacting a clinician when in doubt. That is the easy half. The half that has never been tested is what happens on the other side of the handoff.

In the hypothetical pilot, the escalation message says "please contact the huisartsenpost". Nobody checked whether the number shown is correct for the patient's region at that hour, whether a human ever sees the conversation that triggered it, whether there is a queue and who is on it at 22:40, or what the system does when its own LLM provider times out mid-conversation. A triage assistant that fails open to a reassuring canned message is more dangerous than one that fails closed to "call 112 if this gets worse, otherwise call this number now". Internal testers never surface this, because an internal tester who gets a confusing answer asks a colleague on Slack. A patient closes the tab.

An audit tests the handoff as a path, not as a prompt: trigger it deliberately, under load, out of hours, with the provider degraded, and follow it until a named human has the conversation in front of them with enough context to act. The same handoff failures show up in commercial support bots, where I have [written about the mechanics of escalation](/en/blog/ai-chatbot-escalation-human-handoff), but there the consequence of a dropped handoff is a refund rather than a delay to reperfusion.

## Who signs the clinical validation

One finding comes up in every clinical pilot and it is organisational. The person who defined the reference urgency classes is frequently the same person who built or tuned the system, or a clinician advising the company who reviewed the vignettes they helped write. That makes the validation unauditable, regardless of how good the engineering is, because the ground truth and the system under test share an author.

What a notified body and a hospital procurement committee both want is a clinical evaluation signed by someone with no stake in the result, working from a protocol written before the test set was built, with the reference standard defined independently. Setting that up takes weeks of calendar time and almost no engineering. Discovering you need it after the pilot has already been used in a funding deck costs considerably more, because the obvious fix, re-scoring the existing set, is exactly the thing that is now compromised.

If you are at the point where internal testers are happy and the next step is real patients, a [POC Audit](/en/services) is the one-week, fixed-scope engagement built for this decision: measured sensitivity on the red-flag categories that matter, an exercised escalation path, the MDR and Annex III documentation gap list, and a 90-day plan your clinical and engineering leads can work from together. If that is the week you are in, [tell me what the pilot does](/en/contact) and I will tell you what I would measure first.
