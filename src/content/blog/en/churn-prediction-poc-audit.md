---
title: "Churn Prediction POC Audit: Why 3.2x Lift Misleads Teams"
description: "A churn prediction POC audit shows lift and AUC rarely reveal whether a retention campaign can actually change outcomes. Here's what to check first."
published: "2026-12-26"
tags: ["churn prediction", "POC audit", "causal inference", "retentiemarketing", "data science"]
ogImage: "/images/blog/churn-prediction-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
A churn model pilot lands on the desk with one number attached: 3.2x lift in the top decile. Ten percent of the customer base, three times the churn rate of the average account, AUC somewhere around 0.81. The backtest holds up across two quarters of held-out data. The deck recommends routing the retention budget to the top decile starting next month.

That number is usually real. It is also, in most pilots I look at, beside the point. The most common finding in a **churn prediction POC audit** has nothing to do with overstated accuracy: nobody checked whether an intervention triggered on that score changes anything, and the pilot was never built in a way that could tell you.

What follows is the pattern as I keep running into it in classic-ML pilots at Dutch SaaS and subscription businesses, and the handful of checks that separate a score worth funding from a score worth parking.

## A lift of 3.2x, and a save rate nobody measured

Lift answers one question: if I rank customers by this score, how concentrated is churn at the top? That is a ranking metric over a fixed outcome, and it carries no information about whether the outcome can be moved. The retention budget, meanwhile, is being committed entirely on the assumption that it can.

The uplift-modelling literature has carved the customer base into four groups for twenty years, and the names are unglamorous but exact. Persuadables stay if you intervene and leave if you don't. Sure things stay either way. Lost causes leave either way. Sleeping dogs stay if you leave them alone and leave if you remind them that cancelling is an option. A churn classifier ranks by probability of leaving, which drops lost causes and persuadables into the same decile and quietly rewards you for finding the lost causes, because they are the easiest group to predict. Their behaviour is unambiguous. They stopped logging in six weeks ago.

So the honest translation of 3.2x lift reads: this model is good at identifying people who are leaving. Whether it is good at identifying people you can keep is a separate question with a separate metric, and in most pilots I see, that metric does not exist anywhere in the repository.

## Two labels wearing one score

The label in the training data is usually something like `churned_within_90d`. The decision the business wants to make is "who should receive a retention offer." Those are different targets, and conflating them is the structural error underneath nearly every disappointing retention campaign AI rollout.

![Churn Prediction POC Audit: Why 3.2x Lift Misleads Teams](/images/blog/churn-prediction-poc-audit/1.jpg)

To model the second target properly you need a treatment indicator alongside the outcome, not the outcome alone. The estimand is a conditional average treatment effect: for this customer, what is the difference in churn probability between being contacted and not being contacted? A causal inference churn model estimates that difference directly, usually with a two-model or T-learner setup, evaluated on a Qini curve rather than an ROC. It needs data where some at-risk customers were treated and some comparable ones were not, ideally by randomisation rather than by a CSM's judgment.

Most pilots have none of that. The data science team was handed an export of customer features and a churn flag, and built the best classifier the data supported. Building the best available classifier was a reasonable response to that brief. The retention team, though, believes it bought something else. A similar gap shows up in other prediction pilots for different reasons, and I have written about [how a demand forecasting POC audit goes past the MAPE score](/en/blog/demand-forecasting-poc-audit). Churn is the one case where the gap sits in the label itself rather than in the metric.

## Last quarter's campaign is already inside this quarter's label

Here is the part that surprises people. Nature did not generate your historical churn label on its own. Your retention policy helped, and that policy was never random.

If your customer success team has been calling accounts whose usage drops, and offering a discount to accounts that open a billing ticket, then every account in your training window was treated according to a policy correlated with your features. Accounts with the strongest churn signals got the most attention. Some of them were saved. Those appear in the data as `churned = 0` with alarming features, which teaches the model that alarming features predict retention. Accounts nobody got around to calling appear as `churned = 1`. The model partially learns your staffing capacity.

This cuts both ways, and the direction depends on how effective the old policy was. An effective policy attenuates the signal, the model looks weaker than the underlying risk, and lift is understated. An ineffective policy applied to the worst accounts inflates the apparent predictiveness of distress features, because the treatment did nothing and the churn happened anyway. Either way, the backtest replays the same policy that generated the labels, so the number holds. The moment you change the policy, which is the entire point of deploying the model, the relationship you fitted stops describing the world you are acting in.

The practical check is cheap and almost nobody runs it. You join the retention touch log to the label window and look at how much of the label was shaped by a touch:

sql
-- for each account in the training window
--   was there any retention touch (call, offer, discount, CSM escalation)
--   between feature_cutoff and label_horizon?
-- then compare model behaviour on touched vs untouched cohorts
SELECT touched, COUNT(*), AVG(churned), AVG(score)
FROM pilot_scores s
LEFT JOIN retention_touches t
  ON t.account_id = s.account_id
 AND t.touched_at BETWEEN s.feature_cutoff AND s.label_horizon
GROUP BY touched;

If the two cohorts show meaningfully different score-to-outcome relationships, part of what the model has learned is your CSM team's calendar. If the join returns nothing because retention touches were never logged with timestamps, that is a finding in itself, and a common one. Nothing causal can be built or validated on top of a CRM that records that a discount exists but not when it was offered, to whom, or whether it was declined.

## Most of your top-decile signals describe a decision already taken

Look at the feature importances in a typical customer churn POC and you will find the top of the list populated by things like: days since last login, seats deprovisioned, support tickets in the last 30 days, a visit to the pricing page, a data export request, a ticket containing the word "cancel."

Several of those describe consequences rather than risk, because the decision was already taken in a meeting you were not in. An account requesting a full data export has stopped weighing options and started packing. A ticket asking how to downgrade mid-term sits downstream of a budget conversation that concluded three weeks ago. The model scores these accounts confidently and correctly, which is exactly why lift looks good, and also why a campaign aimed at them converts close to nothing.

Formally, none of this is leakage: the signals genuinely occur before the label. What leaks is agency. The predictive power comes from observing a state that has already settled, so the prediction arrives with no decision attached to it. I keep a similar lens on scoring pilots generally, close to what I argued about [recommendation engine pilots and the gap between offline ranking and rollout behaviour](/en/blog/recommendation-engine-poc-audit).

## The save window closes before the score does

Ask when the score crosses threshold relative to when the customer could still have been persuaded. In B2B subscriptions the decision usually lands in a budget review, six to ten weeks before the renewal date, and usage decay follows the decision rather than preceding it. In consumer subscriptions the window can be days.

A churn model that fires two weeks before cancellation is ranking well and arriving late. If the useful intervention point sits at week minus eight, the model has to be scored on features available at week minus eight, which usually means dropping the distress features that were carrying the lift. Teams rarely want to run that experiment, because retraining with a longer lead time and no late-stage signals typically takes the top-decile lift from something like 3.2x down to something considerably less impressive. That lower number is the one you can act on.

## What a churn prediction POC audit checks that a backtest cannot

Five days is enough for this, because the questions are structural rather than algorithmic. In a week I want to see the label definition and its exact time boundaries, the feature timestamps relative to those boundaries, the retention touch log joined against both, and the economics of acting on the score at all.

That last one tends to decide the project. Take a base of 40,000 subscribers, a top decile of 4,000, a top-decile quarterly churn rate of 19%, and a campaign you hope moves it to 16%. Detecting a 3 percentage point absolute difference at conventional power needs roughly 2,500 accounts per arm. You have 4,000 in the decile. The experiment that would prove the model works consumes essentially the entire addressable population for a quarter, and anything smaller cannot distinguish a working campaign from noise. Knowing that before launch changes what you build: you either target a narrower, higher-base-rate segment where the effect size is larger, or you accept that the first campaign is the experiment and design it as one, with a genuine untreated holdout instead of a dashboard.

## Three questions before you wire budget to the score

Ask the team that built the pilot: what fraction of the training labels fall in accounts that received a retention touch during the label window, and does the score behave the same in both cohorts? Second, which features in the top ten describe a state the customer can still reverse, and what does lift look like with the irreversible ones removed? Third, what is the untreated holdout in the first campaign, how large is it, and what effect size can it actually detect?

If the answers come back as "we don't log touches," "we haven't checked," and "we weren't planning a holdout," you don't have a wrong model. You have an unfalsifiable one, which for budget purposes is the worse position of the two.

A one-week [POC Audit](/en/services) is where I pull these threads apart: label contamination, feature timing, treatment logs, and whether the lift survives a holdout designed to detect a real save rate, before a renewal budget is committed to the score. If you want the longer view on what that week covers, [the POC audit explainer](/en/blog/what-is-a-poc-audit) walks through the format, and the fastest way to start is [a short conversation about your pilot](/en/contact) and what the backtest did and did not test.
