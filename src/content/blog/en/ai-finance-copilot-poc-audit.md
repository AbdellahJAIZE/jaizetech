---
title: "Finance AI Copilot Audit: Why 'Close Enough' Isn't Safe"
description: "A finance AI copilot audit checks arithmetic, provenance, and sign-off gaps a demo never reveals before a wrong figure reaches the board."
published: "2026-12-09"
tags: ["finance AI copilot audit", "AI in finance", "LLM hallucination", "data governance", "AI risk management"]
ogImage: "/images/blog/ai-finance-copilot-poc-audit/cover.jpg"
primaryService: "ai-audit"
---
No. A finance copilot that lands within a few hundred euros of the right figure in a demo has told you almost nothing, and that gap is the whole reason a finance AI copilot audit works differently from the POC checks I run on text assistants. A support copilot that gets a sentence slightly wrong produces a slightly wrong sentence. A reporting copilot that gets a figure slightly wrong produces a board pack that someone signs, circulates, and defends in a meeting.

I have audited enough numeric copilots to know where the demo gets its confidence from. The demo ran on a clean export: one entity, one currency, post-close, no manual journals in suspense, no cost centre renamed halfway through the year. On that data almost any pipeline looks competent. The question an audit answers is whether the figure can be traced to a row in a source system, whether it survives the real general ledger, and who is supposed to catch it if it does not.

The uncomfortable part is usually the third one. In most pilots I see, nobody decided who signs off on an AI-drafted number before it reaches a board pack. The analyst who used to write the commentary now reviews the commentary, which is not the same control, and nobody wrote that change down.

## Does "close enough" in the demo mean the copilot can be trusted?

"Close enough" is the specific failure mode you should be most worried about, because it is indistinguishable from correct at reading speed. A number that is wildly wrong gets caught by anyone who knows the business. Revenue down 4.1% when it was down 3.7% gets through, lands in a slide, and becomes the thing the CFO says out loud.

Worth separating two sources of wrongness here. One is retrieval: the copilot pulled the wrong figure, from the wrong period, the wrong entity, or a draft version of a report. The other is generation: the model produced a number that appears in no source at all, usually because it was asked to compute something and did the arithmetic in tokens. LLM number hallucination is rarely a dramatic invention. It is a plausible subtotal, a correctly-shaped percentage, a year-over-year delta that is internally consistent with the sentence around it and consistent with nothing in your ledger.

I have seen a copilot produce a variance table where every line was traceable and the total was not, because the model wrote the total instead of summing the lines. Nothing in a faithfulness score catches that. The sentence was fully supported by the retrieved context.

## What a finance AI copilot audit checks that a text eval never catches

Standard LLM evaluation asks whether an answer is grounded in the retrieved material and whether retrieval found the right documents. Both matter and both are necessary. I use the same metrics I describe in [RAG evaluation metrics for production](/en/blog/rag-evaluation-metrics-production). They just do not cover the part where a figure is assembled rather than quoted.

![Finance AI Copilot Audit: Why 'Close Enough' Isn't Safe](/images/blog/ai-finance-copilot-poc-audit/1.jpg)

So the audit adds a different set of checks on top:

- **Who does the arithmetic.** Every sum, ratio, variance and growth rate should come out of SQL, a tool call, or the reporting layer, with the model allowed to describe the result and not to produce it. If any figure in the output was generated as text, that is a finding regardless of how accurate the demo looked.
- **Aggregation boundaries.** Does "Q3 revenue" mean the fiscal quarter or the calendar one, before or after intercompany eliminations, actuals only or actuals plus accruals, at transaction rate or at period-end FX? A copilot will answer confidently under any of these definitions and will quietly switch between them across questions.
- **Sign conventions.** Credit and debit handling, negative revenue from credit notes, contra accounts, provisions released. This is where I see the most arithmetic that is technically correct and financially backwards.
- **Silent partial data.** If one subsidiary's journals have not been posted, does the copilot say the consolidation is incomplete, or does it report a smaller number with full confidence? Refusal behaviour under incomplete input is a measurable property, and almost no pilot has measured it.
- **Reproducibility.** Ask the same question twice on frozen data and compare figures to the cent.
- **Staleness.** A figure can be right, traceable, and six days old because the index has not been rebuilt since the last period adjustment.

Those six take a couple of days to test properly against a real dataset, and they are what separates an audit from a demo review.

## Can the copilot show which ledger row a figure came from?

Citation is not provenance. Most finance copilots I open up cite at the document level: a management report PDF, a Power BI export, a month-end workbook. That proves the number appeared somewhere. It does not prove the number is the one you would get by querying the source today.

What I want to see behind every figure is closer to this:

json
{
  "figure": "opex_q3_2026",
  "value": -2184930.44,
  "computed_by": "sql",
  "query_id": "opex_by_period_entity_v4",
  "filters": {
    "entity": ["NL01", "NL02", "DE01"],
    "period": "2026-Q3",
    "ledger": "actuals",
    "include_accruals": true,
    "currency": "EUR",
    "fx_method": "period_end"
  },
  "source": "exact_online.gl_transactions",
  "row_count": 11842,
  "snapshot_at": "2026-10-04T23:11:07Z",
  "excluded": ["suspense_9999", "intercompany_elim"]
}

A trace like that makes three things testable. A controller can drill from the narrative sentence to the row set and recognise the filters as the ones she would have used. I can change one journal entry in a copy of the ledger and verify the figure moves by exactly that amount. And when the number is disputed in three months, the snapshot timestamp tells you which version of the truth it was computed against.

If the pilot cannot produce something equivalent, the honest finding is that the copilot is a very good drafting tool sitting on top of numbers nobody can defend.

## Then you point it at the real general ledger

The demo export was prepared by a human who knew what the demo needed. The production ledger was not prepared for anybody. In the audit week I ask for an anonymised copy of a real closed period and a real open one, and the gap between them is where most findings come from.

What tends to show up: a chart of accounts that was restructured in May, so twelve months of comparatives map through a translation table that lives in one analyst's spreadsheet. Cost centres renamed after a reorg, with the old names still present in prior-period rows. Manual journals parked in a suspense account because the right treatment was still under discussion. An adjustment period 13 that the pipeline reads as a thirteenth month and double-counts into the full-year figure. A period reopened after close, so the number in last month's board pack no longer matches the number the ledger returns today, and both are defensible if you know why.

None of that is a model problem. It is the same data readiness gap I wrote about in the [AI feature data readiness checklist](/en/blog/ai-feature-data-readiness-checklist), except the output here is a number with a euro sign in front of it, which raises the cost of getting it wrong. A pilot that has only ever seen the clean export has not been tested. It has been rehearsed.

## Who signs off before the board sees the number?

Ask the pilot owner this question directly and listen for a name. In most pilots the answer is a role ("finance reviews it"), which usually means the step that used to be authorship has become review, and review degrades fast once the drafts are mostly right. People stop checking what has been correct nine times running. That is the actual financial AI copilot risk in an internal reporting workflow: not a dramatic hallucination, but an attentive control replaced by a quick read.

The fix is not more human oversight in the abstract. It is a specific reviewer, a specific artefact to review, and a reason to look. In practice that means the copilot surfaces what changed since the last version of this figure, flags which lines it could not fully trace, and records who approved before export. A reviewer given a diff and three flagged lines will actually check them. A reviewer given a finished eight-page narrative will skim it.

For internal management reporting, the binding constraint is usually your own internal control framework and what your auditor expects to see evidenced, rather than any AI-specific rule. Which means the sign-off design is a finance decision that engineering has to implement, and it needs to be made before launch, not after the first wrong figure.

## The finding that ends a pilot fastest

Take last quarter's board pack, the signed version. Ask the copilot the twenty questions that pack answers, on the ledger as it stood at the time. Then compare figure by figure.

I have never run this test without finding something, and the result that stops a pilot in its tracks is not a large error. It is when the copilot cannot reproduce a figure it produced correctly the day before. Non-determinism in a number-bearing output is not a tuning problem to be smoothed over later, for reasons I go into in [why LLM non-determinism isn't just temperature](/en/blog/llm-non-determinism-production). It means there is no version of this feature you can put a signature under.

If you want to run the cheap version of this yourself before involving anyone, the first few checks in [the AI POC self-audit](/en/blog/ai-poc-self-audit-checklist) apply directly, and the hallucination triage in [the first-hour field guide](/en/blog/llm-hallucination-in-production) will tell you whether you are looking at a retrieval problem or a generation one.

## What ready actually looks like here

A reporting copilot I would let near a real board pack has a clear division of labour: deterministic queries produce every figure, the model writes prose about figures it did not invent, and each number carries a trace a controller can follow back to rows. It has a reconciliation suite that runs against the trial balance on every deploy and fails the build on a mismatch, not a human spot-check. It refuses, visibly, when the consolidation is incomplete. And it has one named person who approves before export, looking at a diff rather than a finished document.

Getting there is rarely a rebuild. It is usually moving arithmetic out of the model, adding provenance to the query layer, and writing down a sign-off step that somebody assumed already existed.

That is what the one-week [POC Audit](/en/services) is built for: a reconciliation pass against your source systems, numeric hallucination testing on real rather than demo data, and a written report with a 90-day plan you can hand to whoever has to approve the budget. If you have a finance copilot that works on the clean export and you are about to point it at the real ledger, [get in touch](/en/contact) before that first report goes out.
