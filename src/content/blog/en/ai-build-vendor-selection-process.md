---
title: "AI Feature Vendor Selection: A Process, Not a Pitch Review"
description: "AI feature vendor selection fails when quotes aren't normalized first. Here's the shortlist, discovery sprint and scoring rubric that actually works."
published: "2026-12-26"
tags: ["AI feature vendor selection", "vendor selection", "AI projecten", "softwareleveranciers", "due diligence"]
ogImage: "/images/blog/ai-build-vendor-selection-process/cover.jpg"
primaryService: "ai-features"
---
A three-times spread between the cheapest and the most expensive quote for the same AI feature is not evidence that someone is overcharging you. It usually means five vendors read the same two-page brief and each imagined a different product. That is the thing nobody warns you about in **ai feature vendor selection**: by the time the numbers land in your inbox, you are not comparing prices. You are comparing five private interpretations of a project that has not been defined yet.

I have been on both sides of this. I have written the quote, and I have been hired to score somebody else's pile of them. The buyers who get this right are rarely the most technical ones. They are the ones who run a process instead of a series of meetings.

Here is that process, in the order you should actually do it. A non-technical founder can run the whole thing in about a week of real work, spread over two or three calendar weeks.

## Five quotes, and no two numbers within 30 percent

Before you touch the comparison, understand where the spread comes from. It is almost never hourly rate. Rates between a Dutch freelancer, a small studio and a mid-size agency vary by maybe a factor of two, not a factor of five.

The spread comes from scope assumptions that nobody wrote down:

- **Data readiness.** One vendor assumed your documents are clean and exportable. Another priced four weeks of extraction and cleanup, because they have been burned before.
- **The UI.** One quoted an API and a test harness. Another quoted screens, states, error handling and a design pass. That line is [almost always hidden in the quote](/en/blog/ai-feature-build-ui-scope) rather than stated.
- **Evaluation.** Some quotes include an eval suite, a ship gate and a regression run on every prompt change. Some include the word "testing".
- **Who runs it after launch.** Monitoring, cost controls, on-call, the first model deprecation.
- **Non-functional work nobody lists:** auth, tenant isolation, audit logging, rate limit handling.

A [full AI feature build has roughly seven layers and most quotes price three of them](/en/blog/full-ai-feature-build-scope-cost). The cheap quote is usually not cheaper work. It is less work, priced honestly, by someone who read your brief narrowly. The expensive quote is sometimes padding and sometimes the only vendor who read it completely.

So the first rule of any **ai build vendor comparison**: never rank the quotes until you know which layers each one covers.

## AI feature vendor selection starts with three vendors, not ten

The most common mistake I see is treating breadth as diligence. Ten quotes feels thorough. It is actually a way to spend six weeks reading sales decks and end up more confused than you started, because every additional vendor adds another set of assumptions you now have to reconcile.

![AI Feature Vendor Selection: A Process, Not a Pitch Review](/images/blog/ai-build-vendor-selection-process/1.jpg)

Build your **vendor shortlist for an AI project** with three hard filters, applied before any pricing conversation:

1. **Have they shipped this failure class before?** Not "AI experience". The specific class. A document extraction build and a customer-facing agent with write access are different jobs with different ways of going wrong. Ask for two projects in the same class and what broke in them.
2. **Will the person who talks to you write the code, or at least sit in the repo weekly?** If the answer involves a delivery manager, a solution architect and an unnamed offshore team, you are buying coordination, not engineering. [One senior engineer usually beats four juniors](/en/blog/ai-feature-build-team-size) on a build this size.
3. **Can they tell you what they would not build?** Vendors who say yes to everything have not thought about your project. Vendors who say "the part where you want it to draft the email and send it, that is where this gets expensive" have.

Three vendors who pass those filters give you a real comparison. Ten who did not get filtered give you a spreadsheet.

If none of the three pass filter one, that is useful information too. It usually means the feature is further from standard than you thought, and the right move is a smaller first commitment rather than a bigger search.

## Normalize the quotes before you compare the numbers

Now make the quotes describe the same project. Not by asking vendors to re-quote, which costs you another two weeks, but by rewriting them yourself into a common shape.

Send every shortlisted vendor the same short questionnaire and ask for written answers. Six questions is enough:

1. Does your price include a production UI, or an API only?
2. How many weeks of your estimate are data preparation, and what state do you assume our data is in?
3. What is your definition of "accurate enough to ship", and who measures it?
4. Who owns the cloud account and the API keys on day one?
5. After go-live, who gets paged at 2am in month two?
6. What is explicitly out of scope?

Question three and question six do most of the work. The answers come back in wildly different lengths, and the length itself is a signal.

Then rebuild each quote as weeks per layer: data, retrieval or model work, integration, UI, evals, deployment, handover. Suddenly the €95k quote and the €210k quote are not two prices. They are a 9-week project and a 19-week project, and you can see which one matches what you actually want shipped. If you want the questionnaire in a heavier form, [the spec template](/en/blog/ai-feature-spec-template-vendor-quotes) covers the full version.

One more normalization step people skip: check whether you are comparing fixed price against time and materials. Those are not the same product even at the same number, because [the risk lands in different places](/en/blog/fixed-price-vs-time-materials-ai-build). A fixed price with a vague spec is a change-request machine.

## The paid discovery sprint that outperforms any pitch deck

After normalization you will usually have two credible candidates and one you are keeping warm out of politeness. This is where I would stop reading documents and buy some evidence.

Pay both finalists for a short discovery engagement. One week, same brief, same data access, same deliverable, paid at their normal rate. Make the deliverable concrete: a technical approach, an architecture sketch, a list of the three things most likely to break, a revised estimate with ranges, and one thing actually built or measured against your real data.

A **paid discovery sprint** costs a fraction of the build and tells you things no sales process will:

- How they behave when your data turns out to be messier than the brief said. That reaction is the single best predictor of how the build goes.
- Whether their revised estimate moves toward or away from the original. Both directions can be fine. What matters is whether they explain the delta.
- How they write. You will read their documents for three months. Find out now whether they are readable.
- Whether they ask for access to things you did not expect, and whether their reasons hold up.

Two caveats. Pay for it, because free discovery is sales work and it produces sales artifacts. And be honest that it is a competitive evaluation. Vendors are fine with that. The ones who are not have told you something.

## A rubric that stops price from quietly winning

Score the finalists before the final call, not after it, and write the weights down before you see the discovery output. Otherwise the number at the bottom of the page dominates the conversation and everything else becomes a reason to justify it.

A weighting that has held up for me on build selection:

- **Domain and failure-class fit: 25%.** Have they solved this specific shape of problem.
- **Discovery quality: 25%.** What the paid week actually produced.
- **Measurement discipline: 15%.** Do they have a real definition of done, evals, a ship gate.
- **Operational handover: 15%.** Monitoring, runbook, the plan for month four.
- **Price and commercial terms: 20%.**

Price at 20% is deliberate. It still matters, and a quote that is double the others with no scope difference will lose on this axis. What it cannot do at 20% is overturn a vendor who scored higher on everything that determines whether the thing ships.

Score independently, with at least two people, then compare. The disagreements are where the useful discussion lives. If your technical reviewer and your commercial reviewer rank the same vendor first, you are probably done.

## The two reference questions that actually surface problems

Most reference calls are worthless because the questions invite a testimonial. "Were you happy with the work?" gets you "yes, great team". Any useful **ai vendor reference check** needs questions a satisfied client can still answer honestly.

Two of them do nearly all the work:

**"What did you end up doing yourselves after handover that you had assumed they would do?"** This is the scope-gap question. Every project has one. The answer tells you exactly which layer that vendor habitually under-scopes, and you can go check whether it is priced in your quote. If the reference says "nothing, really", push once: no monitoring setup, no documentation, no retraining?

**"When something first went wrong in production, how did you find out: from them or from your users?"** This separates vendors who instrument their work from vendors who ship and wait. It also surfaces how they behaved under pressure, which no deck will tell you.

Ask for a reference on a project that went badly, or at least went long. Any vendor with a few years behind them has one, and the willingness to put you in touch is itself a data point.

## The red flag that ends it regardless of score

One answer should disqualify a vendor no matter how well they score elsewhere: an unwillingness to be measured.

It shows up as "we'll fine-tune it until you're happy", or a refusal to put a number and a method next to "accurate enough", or a proposal where acceptance is defined as your satisfaction rather than a test result. That is not flexibility. It means the vendor has no way to prove the feature works and you will have no way to dispute it, which is how milestone fights start. [Acceptance criteria that survive a real disagreement](/en/blog/ai-feature-acceptance-criteria-contract) look nothing like "the client approves".

The same applies to a vendor who will not name the engineer writing the code. You are not buying a logo for six to twelve weeks. You are buying specific people, and [the engagement shape determines who you actually get](/en/blog/ai-project-engineer-engagement-shapes).

Run the shortlist, normalize, buy a discovery week, score with weights you set in advance, make two reference calls. That is about a week of your time against a contract that will run a quarter.

If you want the winning scope built rather than scored, a Full Build is six to twelve weeks of senior engineering that owns the feature and the product around it end to end, from data through evals to handover. The scope sits on the [services page](/en/services), and if you are holding quotes right now and want a second read on them, [get in touch](/en/contact).
