---
title: "Predictive Maintenance POC Audit: Why One Catch Isn't a Rollout Case"
description: "A predictive maintenance POC audit checks lead time distribution, censored failures, and alert volume before you fund fleet-wide sensor rollout."
published: "2026-12-26"
tags: ["predictive maintenance", "POC audit", "industrial IoT", "asset management", "maintenance planning"]
ogImage: "/images/blog/predictive-maintenance-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
The pilot deck arrives with one slide that everyone remembers: the vibration model flagged a bearing on conveyor line 3, maintenance opened it eleven days later, and the inner race was already spalling. Eleven days of warning. Leadership reads that as proof and asks what it costs to put sensors on the other 240 assets.

That slide is real evidence of something. It is just not evidence of the thing it gets used for. A **predictive maintenance POC audit** exists because a single confirmed catch tells you the model can separate one signal from one noise floor on one asset class, and says almost nothing about what the same model does across a fleet with mixed duty cycles, a maintenance calendar that keeps interrupting failures, and a planning team that can absorb maybe four extra work orders a week.

What follows is the order I work through a predictive maintenance pilot when a client has a demo and a rollout budget request sitting in the same email thread. It is a sequence rather than a checklist, because each step changes what the next one means.

## The slide says eleven days. Start by asking what else the sensor saw

First question, before any metric: how many assets were instrumented, for how long, and how many actual failures occurred in that window? Industrial pilots are almost always short on the denominator. A six-month pilot on 15 pumps in a plant where a pump fails roughly once every four years gives you a handful of failure events if you are lucky, and quite possibly two. A model evaluated on two positive examples has a precision and recall that are arithmetically correct and practically meaningless.

So I pull the raw event list rather than the summary. For each flagged event I want the work order it maps to, the technician's finding, and the time between alert and intervention. For each failure recorded in the CMMS during the pilot window I want to know whether the model flagged it, stayed silent, or flagged it so far in advance that nobody acted. That third category is where the interesting findings live, and pilot reports rarely separate it from a clean hit.

The eleven-day catch usually survives this reconciliation. What tends not to survive is the implied claim that eleven days is typical. Lead time on a single event is a sample of one from a distribution nobody has characterised.

## What a predictive maintenance POC audit measures that pilot precision never shows

A pilot report gives you precision, recall, sometimes an F1 score, occasionally a nice ROC curve. All of those collapse a time-series problem into a classification problem, and in doing so they discard the two dimensions that decide whether the rollout works: when the alert fired relative to the failure, and what the operation could have done with that timing.

![Predictive Maintenance POC Audit: Why One Catch Isn't a Rollout Case](/images/blog/predictive-maintenance-poc-audit/1.jpg)

The audit replaces the single-number view with a lead time distribution. For every true positive, plot the interval between first alert and the failure, or the intervention that pre-empted it. You usually get something wide and ugly: a cluster around two to four days, a long tail out past three weeks, and a handful of alerts that fired six hours before a stoppage. The mean of that distribution is not a useful planning input. The tenth percentile is, because that is the lead time you will actually get on a bad week. Reporting lead time precision recall per horizon bucket, instead of one global pair of numbers, is most of the analytical work.

The same restructuring applies to the negatives. "False positive" is one bucket in a pilot report and at least three in reality: the model saw genuine degradation that self-corrected, the model saw a process change (new product, different feed rate, a cleaning cycle) and read it as damage, or the model saw sensor noise. Those have different fixes, different owners and different costs. Lumping them means the fix list is a guess, which is the same failure mode I keep running into when auditing [demand forecasting pilots](/en/blog/demand-forecasting-poc-audit), where one headline metric hides the structure underneath.

## Lead time economics: the gap between detected and actionable

A detection is worth whatever the operation can do with the time it buys. The next step maps lead time against the real constraints on acting, and three of the numbers come from planning rather than from data science.

- **Parts lead time.** If the replacement bearing is a stocked item, hours. If it is a gearbox with a twelve-week order time from a German supplier, the model needs to see degradation a quarter in advance to change anything, and no vibration model does that reliably.
- **Crew availability.** Can the work be scheduled inside the next planned shutdown, or does acting on the alert mean an unplanned stop? If the asset only opens during the August shutdown, a detection in March and a detection in July are worth exactly the same.
- **Minimum intervention window.** Time from deciding to act to the asset being back in service, including permits, lockout and any production rescheduling.

Put those together and you get an actionable floor: the lead time below which an alert produces no operational change at all. I have seen cases where that floor sits above most of the model's distribution, which means the model is technically sound and commercially irrelevant for that asset class. That finding alone justifies the audit, because it redirects the rollout toward assets where the economics work rather than assets where the sensors happened to be easiest to install.

It also reframes the model objective. If the actionable floor is ten days, you do not want the model that maximises overall recall. You want the model that maximises recall at ten-plus days of lead time and accepts worse performance on short-horizon detections nobody can use. Different training target, different threshold, often a different feature set.

## Censored data: the failures your pilot never saw

Here is the structural problem that makes industrial maintenance models behave unlike the classification work in [fraud detection](/en/blog/ai-fraud-detection-poc-audit). Your historical data does not contain the failures. It contains the maintenance.

Preventive maintenance programmes exist precisely to stop components reaching failure. Train on five years of sensor history and CMMS records and most degradation trajectories end in a scheduled replacement, not a breakdown. The component was probably going to fail at some point in the following nine months. It was replaced at month four. There is no label for what would have happened.

That right-censoring does two things to a pilot. It shrinks the positive class down to the failures that escaped the maintenance net, which are by definition the unusual ones: early-life failures, failures caused by a process upset, failures on assets that slipped the schedule. A model trained mostly on those learns the signature of anomalous failure rather than normal wear. It also inflates the apparent false positive rate, because an alert on a component replaced before it failed gets scored as wrong when it may have been early and correct.

The work here is unglamorous and mostly reconciliation. Join the alert log to the work order history and classify each replacement: did the technician record actual degradation, or was the part changed because the interval came up? Technicians' notes are the ground truth, and they are free text of wildly varying quality. Where the notes support it, relabel pre-empted failures as censored positives and re-run the metrics. The precision number almost always moves, and occasionally it moves far enough to change the business case in either direction.

## Alarm fatigue is a staffing problem before it is a model problem

Take the pilot's alert rate per asset per month and multiply it by the fleet. That multiplication is the most predictive single calculation in the audit, and almost nobody runs it before the rollout meeting.

One alert per asset per month across 15 assets produces 15 alerts a month, which one reliability engineer reads with genuine interest. The same rate across 240 assets is roughly eight alerts per working day. Each needs triage: pull the trend, check the process context, decide whether to raise a work order. Call it fifteen minutes when the answer is obvious and an hour when it is not. Somewhere between half and a full FTE of triage work, sitting in no rollout budget I have reviewed.

What happens next is predictable. Nobody staffs it, alerts queue, the queue gets ignored, and within a few months the team is ignoring the alert that mattered. The model did not degrade. The response capacity was never sized.

So the audit asks the maintenance manager a direct question: how many extra work orders per week can your planning process absorb without pushing something else out? That number sets the alert budget, and the alert budget sets the threshold. Working backwards from staffing to threshold inverts how pilots are normally tuned, and it is the right direction.

## Sensor drift and the recalibration schedule nobody put in the SOW

Pilot sensors are new, installed carefully, often by the vendor, and sometimes checked weekly by someone who cares about the outcome. None of that holds at fleet scale.

Accelerometers loosen. Thermocouples drift. Current clamps get knocked during other maintenance and reinstalled on the wrong phase. Where pilots lean on existing SCADA tags, the tags get renamed during a control system upgrade and the feature pipeline keeps producing numbers that are no longer the thing they claim to be. Sensor data drift of that kind never announces itself as a data problem; it shows up as a gradual rise in false positives that gets blamed on the model.

Two things belong in the rollout plan and are missing from most of them. First, a data quality layer that runs before inference: range checks, stuck-signal detection, cross-sensor consistency, and a rule that an asset with failing data quality reports "no coverage" rather than "no alert". The gap between those two states matters enormously to anyone relying on the system to decide whether a machine is safe to run. Second, a recalibration interval with a named owner, plus a mechanism for the model to know when a sensor or component was touched. A bearing replacement resets the baseline. Carry the old baseline forward and the weeks after every intervention produce noise.

## What a predictive maintenance audit calls ready for fleet-wide rollout

The gate I would set before funding the full installation has five parts, and the pilot as delivered usually clears one of them:

1. A lead time distribution per asset class, with at least the tenth percentile reported, not a single headline number.
2. A documented actionable floor derived from parts, crew and shutdown constraints, and a model threshold tuned against it.
3. A censoring reconciliation: what fraction of training trajectories ended in preventive replacement, and corrected metrics after relabelling where technician notes allow.
4. A projected fleet alert volume set against the maintenance team's stated weekly capacity, with triage named as a role and an owner.
5. A data quality and recalibration plan with intervals, owners and an explicit "no coverage" state.

None of that requires rebuilding the model. Most of it is measurement and reconciliation against records the company already holds, which is why it fits inside a week and why it belongs before the capital request rather than after. If you want to cover the generic ground yourself first, the [POC self-audit checklist](/en/blog/ai-poc-self-audit-checklist) gets you part of the way, and the [fix priority framework](/en/blog/ai-poc-audit-priority-framework) helps rank whatever you turn up.

A one-week POC Audit is built for exactly this decision point: I measure the pilot's lead time distribution, its censored-failure rate and the projected fleet alert volume against your maintenance capacity, then hand back a prioritised punchlist and a 90-day plan to ship. The scope sits on the [services page](/en/services), and if you have a pilot deck and a rollout number that need reconciling, [get in touch](/en/contact).
