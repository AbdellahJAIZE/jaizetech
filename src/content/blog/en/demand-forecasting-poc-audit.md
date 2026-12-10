---
title: "Why Your Demand Forecasting POC Audit Beats a MAPE Score"
description: "A demand forecasting POC audit exposes leakage, stockout bias and asymmetric errors a backtest MAPE score hides before go/no-go."
published: "2026-12-10"
tags: ["demand forecasting", "POC audit", "supply chain", "data leakage", "replenishment"]
ogImage: "/images/blog/demand-forecasting-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
A demand forecasting pilot that scores better than the planner's spreadsheet on last year's data has proven exactly one thing: it can fit last year's data. Whether it should be allowed to generate a purchase order is a separate question, and the backtest does not answer it. A demand forecasting POC audit exists to close that gap, and for a time-series pilot it looks nothing like the audit I run on an LLM demo.

The failure modes here are not hallucination or prompt injection. They are leakage in the validation split, demand that was never recorded because the shelf was empty, SKUs with no history at all, and an error metric that treats buying too little and buying too much as the same mistake. None of those make the reported accuracy look worse. Two of them make it look better.

Everything below runs through one hypothetical, because the pattern is more useful than any single engagement. Take a Dutch technical wholesaler: around 11,000 active SKUs, three distribution centres, four years of ERP sales history, a gradient-boosted model built by an external data team, weekly forecasts per SKU. Reported backtest MAPE: 19%, against 27% for the planner's spreadsheet. The ops lead has a steering committee next month and a question to answer: do we let this thing write replenishment orders?

## The pilot won on the SKUs it had already seen

Start with where the 19% came from. In this hypothetical the backtest covers the last twelve months, scored across all SKUs active in that window, with the model trained on everything before it. That sounds clean. It usually is not, for a boring reason: the SKU set is defined retrospectively.

Every article in that evaluation existed for the full year, had enough volume to be scored, and did not get discontinued halfway through. The SKUs that churned in and out, the ones introduced in March with eight weeks of history, the long tail that sells four units a quarter, either fell out of the sample or contributed almost nothing to a volume-weighted average. Meanwhile the planner's spreadsheet is being judged on the same convenient subset, which is where it happens to be strongest, because a planner with twenty years of experience is mostly adding value on the awkward items the model never saw.

So the comparison is not model versus planner. It is model versus the easy half of the planner's job. The 8% improvement is real arithmetic on a sample that does not represent next quarter's purchasing decisions.

## What a demand forecasting POC audit checks that a MAPE score never shows

The first thing I rebuild in an audit week is not the model. It is the evaluation harness, because every claim about the pilot rests on it and it is almost always the least reviewed code in the repository.

![Why Your Demand Forecasting POC Audit Beats a MAPE Score](/images/blog/demand-forecasting-poc-audit/1.jpg)

Concretely, in a week I want answers to these:

- **Is the split rolling-origin, or one fixed cut?** A single train/test boundary tells you how the model performed under one set of market conditions. Walk-forward evaluation across six or eight origins tells you whether it degrades in Q4, after a price list change, or when a supplier lead time moves.
- **Does the forecast horizon match the replenishment horizon?** If the backtest scores one week ahead and the purchase order covers a six-week lead time plus a weekly review cycle, the measured accuracy has nothing to do with the decision the model would be making. Error grows with horizon, and it does not grow linearly.
- **Is the forecast produced at the level the PO is placed?** National monthly accuracy is a comfortable number. SKU, location, week is the number that matters, and it is always worse.
- **What is the baseline?** Not the raw spreadsheet. A seasonal naive forecast and a simple moving average, plus the planner's output *after* their manual overrides. I have seen pilots that beat the spreadsheet formula and lose to the planner who edits it.
- **Is bias measured separately from error?** MAPE and WAPE are symmetric about zero. A model that is consistently 4% low has excellent error scores and will quietly drain safety stock over a quarter.

That list is the time-series equivalent of the gaps I keep writing up across verticals in [the findings that repeat in every POC audit](/en/blog/ai-poc-audit-recurring-findings). Different model class, same structural problem: the demo was built to produce a number, not to survive a decision.

## Promotions, stockouts and new items: what the pilot quietly skipped

Three blind spots account for most of the damage when a forecasting pilot goes live, and all three are invisible in an aggregate accuracy score.

**Stockouts.** Your ERP records sales, not demand. When an item was out of stock for nine days, the training data says demand was low that week. Train on that and the model learns to forecast your own stockouts, which suppresses the order, which causes the next stockout. In the hypothetical wholesaler, roughly 3% of SKU-weeks had zero available inventory. Censored demand needs to be identified and either masked out of training or reconstructed, and the audit has to confirm which was done. "We used sales history" is the answer that should stop the steering committee.

**Promotions and price changes.** In the backtest the model knows the promotion ran, what the final discount depth was, and which stores participated. At inference time, six weeks before delivery, none of that is settled. The commercial team is still negotiating the folder. This is a feature availability problem, not a modelling problem: if a feature is not known at the moment the forecast must be produced, it cannot be in the model, no matter how much it improved the backtest.

**New and successor SKUs.** Cold start is where planners earn their salary and where the model has nothing. A successor article replacing a discontinued one has no history under its new code, and whether your ERP maintains that predecessor link is a master data question, not a data science one. In most of the Dutch mid-market systems I have worked in, the link exists in someone's head and in a comment field.

## Leakage: when the backtest knew a future it should not have

Leakage in a time-series pipeline is rarely one dramatic mistake. It is a handful of preprocessing steps applied to the whole dataset before splitting.

The ones I find most often, roughly in order:

text
1. Scalers / normalisers fit on the full series, then applied per fold
2. Target encodings (mean sales per SKU, per category, per store)
   computed across all periods including the test window
3. Rolling features with a window that straddles the split boundary
   (a 4-week mean that includes week t when predicting week t)
4. Master data joined at today's state: current price, current
   supplier, current category, applied to three-year-old rows
5. Hyperparameters tuned on the same window used for the final score

Number four is the sneakiest and the hardest to fix, because almost no ERP keeps a clean history of article master changes. If a SKU moved category in 2024 and the training data labels all four years with its 2026 category, the model has information the real system will never have.

The audit test is mechanical: freeze a cutoff date, regenerate every feature using only data timestamped before it, rescore. In the hypothetical, that exercise is what turns 19% into something closer to 24%, and the honest version of the steering committee slide starts there. The same discipline applies to any pilot whose reported score came from a notebook, which is a theme I went into for [extraction pilots reporting 98% accuracy](/en/blog/document-extraction-poc-audit).

## A 20% underforecast and a 20% overforecast are not the same error

This is the part supply chain people grasp instantly and data teams often skip. Forecast too low on a fast-moving C-part and you lose a sale, maybe a customer, maybe a line stop at the customer's plant. Forecast too high and you carry stock, tie up working capital, and eventually write off slow movers. Those costs differ by a factor of five or more depending on the item, and they differ *per item*.

A point forecast tuned to minimise MAPE does not encode any of that. Worse, MAPE is itself asymmetrically bounded: a forecast that is too low can never exceed 100% error on that observation, while a forecast that is too high can. Optimising it nudges the model systematically low, in exactly the direction that causes stockouts.

What I want to see instead, before any model drives replenishment:

- Quantile forecasts, not a single point. The buying decision needs a service level, so the model should output the quantile that service level implies.
- An explicit cost of underage versus overage per item group, even a crude one from the ops lead. A critical ratio of 0.9 for A-items and 0.6 for slow movers changes the orders more than another two points of accuracy ever will.
- Backtest results split by ABC class and by movement pattern, with intermittent-demand items evaluated separately. MAPE on an item selling two units a month is noise.
- Measured bias over a simulated quarter, with minimum order quantities and lead times applied, so you see the cumulative effect rather than the weekly one.

## What "ready to drive replenishment" has to mean

By the end of an audit week I want a go/no-go that is specific about what the model is allowed to touch. The useful form is a staged write path, not a switch.

Stage one: the model proposes, the planner approves every line, and every override is logged with a reason code. That log is the eval set you do not have yet. After six weeks you know which item groups the planner never corrects and which ones they always do.

Stage two: auto-release inside bounded conditions. A-items with at least 18 months of history, no active promotion, order value under a threshold the ops lead sets, forecast inside a tolerance band of the trailing average. Everything else routes to a human. The bounds come from stage one data, not from a workshop.

Stage three is whatever stage two's evidence supports, and it may never cover the long tail. That is a reasonable outcome. The planner was always the right tool for the 400 items where judgement beats history.

Alongside that, forecasting model production readiness needs the plumbing nobody demos: a feature pipeline that runs on schedule against the live ERP, a retraining cadence with a replayable backtest in CI, monitoring on forecast bias per item group rather than global accuracy, and an alert when the input data distribution shifts because someone renumbered a product hierarchy. The ownership question behind all of it is the same one I described in [getting from demo to production before the budget conversation](/en/blog/ai-demo-to-production-audit).

## Where the override sits once the pilot ships

The 90-day plan that comes out of the audit has to name a person, not a process. Someone owns the decision to pause auto-release, and that someone needs a button that works on a Friday afternoon without a deployment. In practice that is a feature flag per item group, held by the planning lead, with the model's proposals still visible so the fallback is "approve manually" rather than "go back to the spreadsheet".

Write down the three conditions that trigger a pause before you launch: cumulative bias beyond a set threshold over four weeks, service level below target on auto-released items, or any week where the data pipeline failed and the forecast ran on stale inputs. If nobody can state those in a sentence, the pilot is not ready regardless of its accuracy.

A POC Audit is a one-week sprint for exactly this decision: rebuild the evaluation harness, test the backtest against leakage, promotions and cold-start items, quantify the asymmetry, and hand back a 90-day plan with an owner for the override. You can see how that engagement is scoped on the [services page](/en/services), and if you have a forecasting pilot heading for a go/no-go, [get in touch](/en/contact) and we will look at the backtest first.
