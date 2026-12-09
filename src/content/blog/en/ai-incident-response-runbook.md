---
title: "Why You Need an AI Incident Runbook Before the Next Alert"
description: "Most teams lack an ai incident runbook, costing them 30+ minutes of confusion per incident. Here's the four-page version: severity, authority, triage, postmortem."
published: "2026-12-09"
tags: ["AI incident runbook", "AI operations", "LLM reliability", "incident response", "production AI"]
ogImage: "/images/blog/ai-incident-response-runbook/cover.jpg"
primaryService: "hardening"
---
Who is allowed to roll back your AI feature without asking anyone first? If the answer takes more than a few seconds, you do not have an AI incident runbook yet. You have a group chat and some good intentions.

I have sat on that call. The engineering lead wants product sign-off because the feature is customer-facing. Product wants to know how bad it is before approving anything. The person who wrote the prompt change that morning is typing in the thread, has a solid hunch, and has no authority to act on it. Thirty-five minutes go by before anyone touches a flag. None of that delay was technical.

What follows is the minimum runbook I write with teams during hardening work, in the order you actually use it under pressure: severity, authority, triage, postmortem. Four pages at most, and the value is almost entirely in having agreed on it before the alert fires rather than after.

## Your severity ladder assumes a bug has one cause

Classic incident ladders were built for deterministic systems. Sev1 means the service is down, Sev2 means a major function is broken, and rollback means deploying the previous container image. Two assumptions sit underneath that: the defect has one cause, and reverting the last deploy undoes it.

AI features break both. The same symptom, say support replies that confidently cite a policy that no longer exists, can come from a prompt edit, a retrieval index rebuilt against stale source documents, a provider quietly rotating the model behind an alias, or ordinary sampling variance that was always there and that you only noticed because a customer screenshotted it. Four causes, four fixes, one identical user-visible symptom. I have written about the diagnosis side of this in the [first-hour field guide to hallucinations in production](/en/blog/llm-hallucination-in-production). The runbook layer sits above it and decides who does the diagnosing and what they are allowed to change while they do.

Rollback is ambiguous too. For an LLM feature, "roll it back" could mean reverting to the previous prompt version, pinning the model to a specific snapshot instead of the floating alias, restoring yesterday's retrieval index, turning the feature off for everyone, or dropping to a degraded path that skips the model entirely. Those have wildly different blast radii. Pinning a model version affects output quality for everyone and costs nothing in availability. Flipping the feature flag off affects availability and costs nothing in quality. If your runbook says "roll back" without naming which of these, the on-call engineer will pick the biggest hammer, because at 02:00 that feels safest.

## Three tiers for a system that is sometimes wrong on purpose

The useful reframe for ai incident severity levels is to tier on consequence and reversibility, not on how wrong the model was. A model being wrong is a normal operating condition. A model being wrong in a place where the wrongness causes an irreversible side effect is the incident.

![Why You Need an AI Incident Runbook Before the Next Alert](/images/blog/ai-incident-response-runbook/1.jpg)

**Sev1, pages a human immediately, including at 03:00.** Three triggers only: the feature took an action it cannot take back (sent, charged, wrote, deleted, filed), data crossed a tenant or user boundary, or the feature is hard down for everyone and there is no degraded path. Notice that bad text, on its own, is never Sev1. Bad text that was emailed to a customer is.

**Sev2, acknowledged within the hour during working hours, no night page.** Quality degraded past a threshold you measured in advance. Cost per request doubled. P95 latency breached the number in your contract. The feature is broken for one segment, one language, one document type, or one tenant. This tier is where most real AI incidents live, and it is also the tier that teams most often have no alert for, because the signal needs an online eval rather than an HTTP status code.

**Sev3, a ticket, reviewed in a weekly batch.** Individual bad outputs. One user complaint. A suspicion of drift with no measurement behind it yet. Sev3 exists so that people stop escalating single screenshots into incidents, which is the failure mode that burns out an on-call AI feature rotation faster than any real outage.

The trigger for each tier has to be a number you can read off a dashboard, not an adjective. "Quality dropped" is unactionable. "Structured output parse failure rate above 4% over a fifteen minute window" fires a page and tells you where to look. If you cannot express your Sev2 triggers as thresholds on signals you already collect, the gap is your instrumentation, and [LLM observability](/en/blog/llm-observability-production-monitoring) is the prerequisite to the rest of this document.

## One name next to rollback, decided this month

Here is the part teams resist and the part that saves the most time: llm rollback authority belongs to one named person per shift, with standing permission to execute a pre-approved list of actions without consulting anyone.

Write the list explicitly. Mine usually looks close to this:

- Revert the prompt to the last version that passed the eval suite. No approval needed.
- Pin the model to the last known-good snapshot ID. No approval needed.
- Restore the previous retrieval index snapshot. No approval needed.
- Disable the write-capable tools while leaving read paths live. No approval needed.
- Turn the whole feature off, or route to the degraded path. No approval needed for Sev1, notify the escalation owner within fifteen minutes.

Anything not on that list, for example changing a retrieval threshold, swapping to a different provider, or editing a prompt forward rather than reverting it, waits for the escalation owner. The point of the boundary is that pre-approved actions are all reversible and all narrow the blast radius rather than widening it. Reverting a prompt version takes you back to a state you have eval numbers for. Hand-editing a prompt during an incident takes you somewhere nobody has ever measured, which is how a Sev2 becomes a Sev1 at 03:40.

Two practical requirements make this real. The rollback actions have to be executable by one person in under five minutes, which in practice means prompts are versioned artifacts rather than strings in a code file, models are pinned by snapshot rather than alias, and the feature flag exists before launch. And the named person needs a named backup, with hours written down. If your [prompt versioning](/en/blog/prompt-versioning-regression-testing) is not in place, "revert the prompt" is not a runbook step, it is a research project.

## The first ten minutes: model, data, prompt, infra

The triage checklist asks four questions in descending order of likelihood. It exists so that the on-call engineer does not start by reading the model's output and theorising about it.

**Did we change something?** Check the deploy log, the prompt version log, and the index build log for the last 24 hours. Most incidents correlate with a change made by your own team within a day. If a change lands in the window, revert first and investigate after.

**Did the provider change something?** Compare the model version string in your logged responses against last week. If you resolve a floating alias, you may have been migrated without notice; [silent model updates](/en/blog/silent-model-updates-ai-feature) produce exactly this shape of incident. Check the status page too, though for quality degradation it will almost always be green.

**Did the input distribution change?** A new tenant onboarded, a bulk import of a document type nobody tested, traffic from a locale the prompt was never written for, or a seasonal shift in what users ask. This is the cause people reach for last and should reach for third.

**Is it infrastructure?** Rate limit rejections, timeouts, queue depth, a cache that started serving a stale shape. If the symptom is latency or partial failure rather than wrongness, start here instead, and if your answer to a provider failure is still a retry loop, fix [the failover path](/en/blog/llm-provider-outage-failover-strategy) separately from this runbook.

Then one concrete step that is worth more than the rest combined: collect twenty real failing inputs and replay them against current production, against the previous prompt version, and against the pinned previous model. The pattern across those three result sets tells you which lever to pull. If all three fail identically, you are not looking at a regression at all, and you have probably been living with this behaviour since launch.

## The postmortem field other templates don't have

A standard template asks for timeline, impact, root cause, and action items. An ai production postmortem needs one more field, placed before root cause, with four allowed values:

- **Deterministic defect.** Reproducible with a fixed input. A parsing bug, a broken filter, a truncated context.
- **Distribution shift.** The system behaves as designed, but the inputs moved.
- **Vendor change.** The model or API underneath you changed.
- **Within known variance.** The output was inside the behaviour your evals already documented. Nothing broke. A user noticed something that was always true.

That last value is the uncomfortable one, and it is the reason the field matters. Without it, every bad output gets a root cause invented for it, action items get written against noise, and the team spends a sprint fixing something that was never a defect. With it, you occasionally close an incident with "expected variance, no code change, we are tightening the customer-facing wording about what this feature guarantees", which is a legitimate outcome and often the honest one.

You can only use the field if you have a documented variance band from an eval suite: on this dataset, this prompt, this model, we see this pass rate with this spread. Without that baseline, every answer is a guess. "We cannot determine whether this was a defect or normal variance" is itself a finding, and it belongs in the action items. The related conversation with customers, about what you are willing to promise for a probabilistic system, is covered in [why 95% accuracy clauses are unsignable](/en/blog/ai-feature-sla-clause).

## One incident, start to finish

A hypothetical but representative run, to show how the pieces fit. Suppose a support copilot drafts replies and can issue refunds under €50 through a tool call.

09:20, an alert fires: refund tool invocations over the last 30 minutes are running at roughly three times the trailing weekly rate. The feature performs an irreversible action, so it classifies as Sev1 and pages the on-call engineer directly.

09:23, triage. Deploy log shows nothing in 24 hours. Prompt version unchanged for nine days. The model version string in logged responses is different from last Thursday's. The index was rebuilt overnight, as it is every night.

09:26, the pre-approved action that caps the damage: disable the write-capable refund tool, leave drafting live. Customers now get a reply suggesting a refund and an agent clicks the button. Degraded, not down. No approval call needed, because it was on the list.

09:40, replay. Twenty real conversations from the morning, run against the pinned previous model snapshot, produce two refund calls. Against the current model, eleven. Same prompt, same retrieved context.

09:55, pin to the previous snapshot, re-enable the tool behind a 10% flag, watch for an hour, then widen.

The postmortem writes itself: vendor change, not a deterministic defect. Root cause is a provider update that shifted how the model weighed a soft instruction about refund eligibility. Action items: pin snapshots everywhere instead of aliases, add refund-eligibility cases to the eval suite, add a hard code-level check on refund amount and eligibility so the model proposes and the code decides. Total hands-on time, under two hours, almost entirely because nobody had to negotiate permission to act.

## The AI incident runbook you can write this week

One page, before the next alert. Severity definitions with numeric triggers for each tier, and an explicit statement that bad output alone is not Sev1. The named person holding rollback authority this month, their backup, and the hours. The pre-approved action list, with each action's blast radius in a few words. The four triage questions in order. A link to the replay script, which should be committed and runnable by anyone on call. And the postmortem template with the variance field in it.

Then test it once, deliberately, on a quiet afternoon. Revert a prompt version in production and time it. If the person on call cannot execute every pre-approved action alone inside five minutes, the runbook is fiction, and the fix is engineering work rather than documentation work. Most teams discover at this point that pinning, versioning, and flagging are half-built, which is the same punchlist that [an AI feature rollout plan](/en/blog/ai-feature-rollout-plan) produces from the other direction.

A written runbook with severity tiers, named authority, and a tested rollback path is one of the concrete artifacts a Production Hardening engagement leaves behind, alongside evals, monitoring, prompt versioning, and the cost and latency controls that make the thresholds measurable in the first place. That work runs three to six weeks depending on how much of the plumbing already exists, and the scope is on the [services page](/en/services). If your postmortem just surfaced that nobody knew who could say "roll it back", [get in touch](/en/contact) and we can look at what it takes to close that before the next one.
