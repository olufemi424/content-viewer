---
title: "Catch Proposal Contradictions Before the Client Does"
status: idea
stage: research-complete
platform: youtube-shorts|tiktok|instagram-reels|linkedin
content_type: show-and-tell-workflow
pillar: ai-workflows
goal: attract-leads
publish_date: 2026-12-08
cta_keyword: CHECK
audience: freelance-consultants|small-agencies|founders|client-service-teams
difficulty: intermediate
created: 2026-12-08
modified: 2026-12-08
demand_confidence: high
tags:
  - claude
  - proposal-qa
  - client-services
  - document-workflow
  - human-review
---

## Audience + difficulty

- **Audience:** freelancers, consultants, small agencies, and founders who send estimates, scopes, project charters, or contracts to clients.
- **Difficulty:** intermediate; requires an approved document template, one sample proposal package, and a human who can verify numbers and commitments.
- **Input:** one client brief, the current estimate, scope or charter, contract draft, rate table, and approved terms.
- **Output:** a discrepancy report plus a corrected proposal package whose numbers, dates, names, and scope agree across documents.
- **Workflow score:** Trigger 5/5 | Input clarity 5/5 | Mechanism 5/5 | Output clarity 5/5 | Human gate 5/5 | Evidence 5/5 | Reproducibility 5/5 | Audience value 5/5 | 35–45s showability 5/5 = **45/45**.
- **Evidence status:** two YouTube demonstrations and their public subtitles are verified. The videos show proposal generation and cross-document checking, but neither proves that this exact audit workflow works for every client package. The Reddit and GitHub signals are public search results and repository metadata; Reddit completeness is not verified.
- **Reproducibility gate:** use synthetic or redacted documents, ask the model to report conflicts before editing, compare every flagged item against the source files, then approve or reject each correction yourself.
- **Duplicate gate:** passed on 2026-12-08. Recent content and open PRs include meeting-to-proposal drafting, Upwork proposal drafts, an automation handoff pack, and project scoping. This workflow starts with an existing multi-document proposal package and produces a contradiction report plus a consistency-checked revision. It does not draft a proposal from a meeting, qualify a lead, document an automation, or create a scope from scratch.

## Why now (1 sentence)

Recent public demonstrations show freelancers and consultants using AI to create complete proposal packages, which makes the next useful question how to catch mismatched figures and commitments before delivery.

## 3 hook options (<12 words each)

1. Your proposal can look polished and still contradict itself.
2. Audit every client document before you send the package.
3. Let AI find the mismatch; keep the approval human.

## Final record-ready script

A polished proposal can still contain three different prices.

Or a date in the contract that does not match the project plan.

The useful result is a contradiction report and one checked client package.

Step 1: gather the client brief, estimate, scope, charter, and contract draft.

Give the AI the approved rate table and the terms you are allowed to use.

Now it knows which files are evidence and which rules it must not invent.

Step 2: ask it to build a cross-document check before changing anything.

Have it compare names, dates, scope, hours, rates, totals, discounts, and payment stages.

The first output should be a table with the source, conflict, evidence, and proposed fix.

Step 3: open every flagged conflict in the original file.

If the estimate says 74 hours and the charter says 64, do not let the model choose.

Check the approved source, then make the decision yourself.

Step 4: ask the AI to update the package only after you approve the corrections.

Have it list every changed field and recalculate totals from the approved rate table.

Step 5: compare the revised estimate, scope, and contract one more time.

The finished artifact is a clean package plus an audit trail of what changed.

Use it as your final review screen before sending a proposal or asking for a signature.

AI is useful here because it can compare a pile of documents without losing the checklist.

It still cannot approve your price, promise a delivery date, or replace your judgment.

If you send multi-document proposals, save this review sequence.

## Shot list by timestamp (A-roll/B-roll)

- **0:00–0:03 — A-roll:** Show three proposal documents with different highlighted totals.
- **0:03–0:06 — B-roll:** Zoom into a mismatched project date and a different hour count.
- **0:06–0:09 — B-roll:** Place the brief, estimate, scope, charter, and contract into one redacted folder.
- **0:09–0:12 — B-roll:** Add the approved rate table and terms checklist.
- **0:12–0:15 — B-roll:** Show the prompt asking for a report before any edits.
- **0:15–0:18 — B-roll:** Display the contradiction table with source, conflict, evidence, and proposed fix.
- **0:18–0:21 — B-roll:** Open the original estimate beside the flagged charter line.
- **0:21–0:24 — B-roll:** Mark one correction as approved and one as rejected.
- **0:24–0:27 — B-roll:** Show the revised estimate recalculating from the rate table.
- **0:27–0:30 — B-roll:** Compare the revised estimate, scope, and contract side by side.
- **0:30–0:33 — B-roll:** Show the final change log with the reviewer and date.
- **0:33–0:36 — A-roll:** Hold up the checked package and deliver the grounded takeaway.
- **0:36–0:39 — A-roll:** Deliver the single save CTA.

## On-screen text cues

- POLISHED DOES NOT MEAN CONSISTENT
- INPUT: BRIEF + ESTIMATE + SCOPE + CONTRACT
- RULE: REPORT CONFLICTS BEFORE EDITING
- CHECK: NAMES / DATES / HOURS / RATES / TOTALS
- HUMAN: APPROVE OR REJECT EACH FIX
- OUTPUT: CLEAN PACKAGE + CHANGE LOG
- NEVER LET AI APPROVE PRICE OR TERMS

## Caption options

1. Before sending a multi-document proposal, ask AI to find conflicts first. Verify each one against the approved source, then update the package and keep a change log.
2. The best use of AI in proposal work may be consistency checking, not blind generation. Compare the estimate, scope, charter, and contract before a client finds the mismatch.
3. A clean layout can hide a wrong total. Run a contradiction report, approve the fixes, and check the package again before signature.

## CTA type + exact line

- **Type:** gated save CTA for people who send multi-document client proposals.
- **Exact line:** If you send multi-document proposals, save this review sequence.

## Thumbnail text options (3)

1. FIND THE CONTRADICTION
2. CHECK BEFORE YOU SEND
3. ONE PACKAGE, ONE SOURCE OF TRUTH

## Risk check (claims needing cautious phrasing)

- Treat the YouTube view and like counts as observed attention signals, not proof that any tool saves a guaranteed amount of time or produces correct documents.
- The selected demonstrations use Claude, n8n, Gamma, Word, Excel, and templates in different setups. This post presents a bounded review workflow, not a claim that every interface supports the same file handling.
- Require the model to report conflicts before editing. Do not allow it to invent prices, dates, legal terms, or delivery promises.
- Verify calculations in the source spreadsheet and read the contract yourself or obtain appropriate professional review.
- Use synthetic or redacted files in recordings. Do not expose client data, credentials, or private documents.
- The Reddit results came from public search results; ranking, full post text, and all comments were not verified.
- The final package is illustrative until reproduced with the operator's own templates and approved terms.

## Sources

1. Nate Herk | AI Automation, **I Built an AI System That Automates My Proposals (n8n + Gamma)**. Published 2026-01-19; 87,258 views and 995 likes observed 2026-12-08 through Agent-Reach `youtube read`. The description and subtitles show a workflow from meeting transcript to proposal agent to Gamma deck, with Slack approval, Google Sheet status tracking, and a warning that the output needs human edits. https://www.youtube.com/watch?v=KGXFkUlBHxw
2. Microsoft 365 In Practice, **I Built an Entire Client Proposal Package with Claude AI in Under an Hour**. Published 2026-06-30; 469 views and 3 likes observed 2026-12-08 through Agent-Reach `youtube read`. The description and subtitles show Claude using an estimate, project charter, contract, and company information, then checking formulas, formatting, pricing updates, and document consistency; the creator reports a 58-minute run for the fictional package. https://www.youtube.com/watch?v=nUM1bXvUSEE
3. Reddit, **My workflow for turning a messy client brief into a website proposal with Claude (agency perspective)**, r/ClaudeAI. Posted 2026-10-02; 6 points and 3 comments shown in the public search result on 2026-12-08. The excerpt describes turning raw notes, emails, and call transcripts into a structured brief, then flagging ambiguity before committing to scope. Search-results scope only; completeness not verified. https://www.reddit.com/r/ClaudeAI/comments/1wvv6le/my_workflow_for_turning_a_messy_client_brief_into/
4. GitHub search for **AI proposal generator client brief**, run through Agent-Reach GitHub API on 2026-12-08. Results included `Cavezzo/ProposalAI` (AI proposal generator for freelancers; 0 stars; pushed 2026-05-11), `ricvale/proposal-engine` (brief in, structured draft out, browser edit, PDF export; 0 stars; pushed 2026-07-06), and `Dapper434/ProjectGen` (two-agent meeting-notes-to-proposal pipeline; pushed 2026-11-10). Repository search is a corroborating implementation signal, not proof of adoption. https://github.com/Cavezzo/ProposalAI

Demand confidence: **High.** One proposal-automation video has 87,258 observed views and 995 likes, while a second independent demonstration uses a complete multi-document package and reports a concrete 58-minute build. Reddit shows agency-side buyer intent around ambiguous briefs and scope risk, and GitHub shows multiple public implementations. The selected result is highly demonstrable: a contradiction table, approved corrections, revised documents, and a change log.

## QA Scorecard

| Criterion | Score | Check |
|---|---:|---|
| Accuracy | 5/5 | Product claims are limited to observed descriptions and subtitles; no guaranteed savings or correctness claim is made. |
| Demand Evidence | 5/5 | Two specific YouTube videos include titles, channels, dates, views, likes, and teaching evidence, plus Reddit and GitHub corroboration. |
| Final-Result Clarity | 5/5 | The output is a contradiction report, corrected package, and change log. |
| Audience Desire | 5/5 | Proposal senders recognize mismatched totals, dates, and scope as an immediate client-risk problem. |
| Showability | 5/5 | The workflow can be shown with redacted documents and a visible conflict table. |
| Reproducibility | 5/5 | Inputs, comparison fields, approval gate, correction step, and final recheck are explicit. |
| Save/Share Value | 5/5 | Viewers can reuse the comparison checklist and change-log pattern for each proposal package. |
| Business Relevance | 5/5 | A consistency check protects paid scope, pricing, dates, and client trust without automating the final decision. |
| Audience Fit | 5/5 | The language fits consultants, freelancers, agencies, founders, and small client-service teams. |
| Actionability | 5/5 | The script gives five concrete steps and names what AI knows or produces at each step. |
| Record-Readiness | 5/5 | The script is spoken, result-first, numbered, one short beat per line, and ends with one CTA. |
| Duplicate Safety | 5/5 | The angle is document consistency auditing, not proposal drafting, lead qualification, project scoping, or automation handoff. |

Editorial note: applied a restrained humanizer pass to the spoken script. It removes generic AI phrasing, varies sentence rhythm, and keeps the approval boundary explicit.

Gate result: **Pass.** Demand confidence is High; Demand Evidence, Final-Result Clarity, Showability, Reproducibility, and Record-Readiness are all 4+.
