---
title: "Use Your Own Contract Playbook Before You Sign"
status: idea
stage: research-complete
platform: youtube-shorts|tiktok|instagram-reels|linkedin
content_type: workflow
pillar: ai-workflows
goal: attract-leads
publish_date: 2026-12-15
cta_keyword: CLAUSE
audience: creators|freelancers|founders|agencies|small-teams
difficulty: beginner-to-intermediate
demand_confidence: medium
created: 2026-12-15
modified: 2026-12-15
tags:
  - contract-review
  - freelancer-operations
  - negotiation
  - clause-checklist
  - privacy
  - human-review
---

## Audience + difficulty

- **Audience:** freelancers, creators, founders, agencies, and small teams that receive client, vendor, NDA, or partnership contracts without an in-house legal team.
- **Difficulty:** beginner-to-intermediate; needs a redacted contract, a short playbook of non-negotiables, an AI tool that can read files, and a human reviewer who understands the business terms.
- **Input:** one incoming contract, the operator's preferred positions, the role of each party, and any deal facts such as price, payment dates, deliverables, ownership, territory, and term.
- **Output:** a clause-by-clause evidence table with preferred, acceptable, walk-away, or unsure labels; missing clauses; negotiation questions; and a draft reply for human editing.
- **Finishing detail:** tell the model to quote the exact clause behind every label, redact personal information before upload, and separate missing language from language the model could not confirm.
- **Trust boundary:** AI can organize a first pass against the user's rules. It cannot decide what is legally enforceable, approve a risky deal, or replace qualified legal review.
- **Use cases:** freelance services agreements, creator brand deals, NDAs, vendor contracts, subcontractor terms, and small agency statements of work.
- **Workflow score:** Trigger 5/5 | Input clarity 5/5 | Mechanism 5/5 | Output clarity 5/5 | Human gate 5/5 | Evidence 4/5 | Reproducibility 5/5 | Audience value 5/5 | Showability 5/5 = **44/45**.
- **Demand status:** medium, with clear buyer intent. Two independent videos teach contract-review or contract-testing workflows, and a public GitHub project is being built specifically for freelancers and small law firms around playbooks, clause evidence, privacy, and negotiation replies. The evidence supports a useful workflow and visible pain, not legal accuracy or market size.
- **Duplicate gate:** passed on 2026-12-15. Recent content includes proposal consistency auditing across an estimate, scope, charter, and contract; this workflow starts with one incoming contract and the operator's own clause playbook, then produces evidence-linked labels and a negotiation queue. It does not reconcile a proposal package or generate a proposal.

## Why now (1 sentence)

Freelancers and small teams are using AI to get a first contract read, but the useful version compares the document with their own rules and shows the words behind each warning.

## 3 hook options (<12 words each)

1. A polished contract can still break your non-negotiables.
2. Give AI your rules, then make it show the evidence.
3. Find the clause you would regret signing.

**Demand evidence**

| Source | Date | Observable metric or teaching evidence | What it supports |
|---|---|---|---|
| [GritAI Studio, “How to Review Legal Contracts with Claude AI (Prompt Included)”](https://www.youtube.com/watch?v=D99-aPH-v9A) | Published 2025-10-03; 6,258 views and 56 likes observed 2026-12-15 | The public description teaches a project with standard terms, an incoming contract, red/yellow/green flags, tracked changes, a one-page risk summary, and a deviation matrix. Subtitles show the creator adding standard terms, uploading the contract, reviewing red flags, and telling viewers to consult legal. | A directly demonstrable contract-review workflow with a playbook and human legal boundary. |
| [Solo Stack, “I Tested 4 AI Contract Tools for Freelancers (Same BrightSmile Deal)”](https://www.youtube.com/watch?v=7ed_mozAid4) | Published 2026-09-14; 28 views observed 2026-12-15 | The video tests the same sanitized freelance agreement across four tools. Its subtitles name fixed facts and must-haves: scope, payment, IP on final payment, revisions, termination, kill fee, governing law, confidentiality, and export. The creator records which draft they would start from after a human read, and rejects a tool whose filled inputs did not appear in the contract body. | Buyer intent from a freelancer comparing tools against a concrete deal, with a useful test method based on fixed facts and clause coverage. |
| [Mohamed Benoughidene, “clause-tracer”](https://github.com/mohamed-benoughidene/clause-tracer) | Repository read 2026-12-15; 12 stars, 3 forks; pushed 2026-12-14 | The public project is built for freelancers and small law firms. It uses a user's playbook, links each label to exact contract evidence, redacts PII locally, separates missing and unsure items, and drafts a negotiation reply. The README marks the app as in build, so this is implementation and buyer-intent evidence, not proof of a finished product. | Independent corroboration that privacy, evidence, playbooks, and negotiation output are meaningful requirements for this job. |

**Demand confidence: Medium, with buyer intent and high demonstrability.** The two YouTube sources are specific and independently produced, with observable metrics and teaching or test transcripts. Their attention levels differ sharply, so they do not justify a high-demand claim on their own. The GitHub project adds a concrete, recent implementation signal for the same audience and output shape. Reddit search was attempted through public access but returned an upstream error and insufficient public content; no Reddit claim is made. This supports a pilotable workflow, not guaranteed savings, legal correctness, or willingness to pay.

**Tools and inputs**

- **Contract:** use a synthetic or redacted PDF, DOCX, or pasted text. Keep the private original outside the AI workspace.
- **Playbook:** write five to ten plain-language positions, such as payment within 30 days, liability capped at fees, IP transfers after final payment, two revision rounds, and no broad non-compete.
- **Deal facts:** include parties, role, scope, price, milestones, term, territory, governing law, and the decision you need to make.
- **AI tool:** Claude, ChatGPT, Gemini, or a document tool that can quote source text. The workflow is the subject, not a product launch.
- **Working surface:** a table with playbook rule, contract quote, label, confidence, missing language, question, proposed change, and reviewer decision.
- **Output surface:** a private review note and a human-edited reply. Do not let the workflow sign, send, or accept anything automatically.
- **Privacy boundary:** remove names, addresses, account numbers, signatures, and confidential client details. Use a lawyer for high-stakes, regulated, employment, or jurisdiction-sensitive work.

**Final result**

The visible result is a clause review pack containing:

1. A playbook table that states the user's preferred and acceptable positions.
2. An evidence table that quotes the exact contract language behind each label.
3. A missing-and-uncertain list that does not pretend silence is agreement.
4. A negotiation queue with questions and suggested edits for human review.
5. A final reviewer mark: `START NEGOTIATION`, `NEEDS LEGAL REVIEW`, or `DO NOT PROCEED`.

**Workflow**

1. **Write the playbook.** List the terms that matter to your side before uploading the contract. The AI now has a decision rubric instead of a generic request to find risks, which keeps the review tied to the deal.
2. **Prepare the contract.** Redact personal and confidential information, then add the deal facts and your role. The AI receives the context needed to interpret clauses without receiving unnecessary private data.
3. **Request evidence before advice.** Ask for one row per playbook position with the exact quote, page or section, label, confidence, and reason. The result is auditable because a reviewer can open the source wording instead of trusting a summary.
4. **Separate missing from unclear.** Ask the AI to list positions that are absent, vague, contradicted, or outside the playbook. The review now shows what needs a question rather than turning every uncertainty into a red flag.
5. **Build the negotiation queue.** Turn walk-away or unsure items into questions and proposed edits, then draft a reply without sending it. The output becomes a conversation starter for the counterparty or lawyer.
6. **Approve the pack.** Check every quote, calculation, defined term, cross-reference, and label against the original. Mark each item accepted, corrected, or escalated before anyone negotiates or signs.

**Finishing detail**

Do not ask the model whether the contract is “good.”

Ask it to compare the contract with a fixed playbook and quote the evidence.

Keep `MISSING`, `UNCLEAR`, and `CONTRADICTED` as separate labels.

If a rule is not in the playbook, put it in an `OUTSIDE SCOPE` list instead of inventing a conclusion.

The useful artifact is the evidence table beside the negotiation queue, not a confident paragraph with no source lines.

**Use cases**

- A freelancer checks payment timing, IP transfer, revision limits, and kill fees before accepting a web project.
- A creator reviews usage rights, exclusivity, deliverables, approval rounds, and payment dates in a brand deal.
- A small agency compares a vendor agreement with its insurance, liability, privacy, and termination positions.
- A founder prepares questions on an NDA or partnership agreement before asking counsel for a focused review.
- A contractor keeps a private clause checklist for repeat client work and updates it when their business rules change.

**Short-form outline**

- **0:00–0:05 — Hook:** show a contract with a highlighted payment term and a blank playbook.
- **0:05–0:10 — Promise:** reveal the evidence table, missing-clause list, and negotiation queue.
- **0:10–0:18 — Step 1:** write five playbook rules before showing the document to AI.
- **0:18–0:26 — Step 2:** redact the contract and add the party role and deal facts.
- **0:26–0:35 — Step 3:** generate one evidence row per rule with an exact quote and label.
- **0:35–0:43 — Step 4:** separate missing, unclear, contradicted, and outside-scope items.
- **0:43–0:51 — Step 5:** turn two flagged clauses into negotiation questions and a draft reply.
- **0:51–0:58 — Step 6:** verify quotes against the source, correct one label, and escalate one item.
- **0:58–1:03 — Output and CTA:** show the final review pack and invite viewers to comment `CLAUSE`.

## Final record-ready script

You can sign a contract that looks professional and still miss the one term that matters to you.

Maybe payment is late.

Maybe the client owns your pre-existing work.

Maybe the contract has no limit on liability.

This workflow turns your own clause checklist into an evidence-linked review pack.

You get the exact contract wording, the missing terms, and a short negotiation queue.

Step 1: write your playbook before you upload the contract.

List five rules your side cares about.

For example, payment within 30 days, IP after final payment, and no broad non-compete.

The AI now has your business rules instead of a generic idea of risk.

Step 2: prepare the contract and the deal facts.

Redact names, addresses, signatures, and confidential details.

Add your role, price, milestones, scope, term, and governing law.

The review now has enough context to compare the clauses without exposing the whole client file.

Step 3: ask for evidence before asking for advice.

Request one row for every playbook rule.

Each row needs the exact quote, section, label, confidence, and reason.

You can now open the source line behind every warning.

Step 4: separate missing from unclear.

Ask for four buckets: missing, unclear, contradicted, and outside the playbook.

That stops silence from being treated as agreement.

It also gives you a cleaner list of questions for the other side.

Step 5: build the negotiation queue.

Turn the walk-away and unsure items into questions and proposed edits.

Ask for a draft reply, but do not send it automatically.

The result is a focused conversation instead of a vague risk summary.

Step 6: approve every row yourself.

Check the quote, the defined terms, the cross-references, and the label against the original contract.

Mark each item accepted, corrected, or escalated.

The finished output is a playbook, an evidence table, a missing-clause list, and a human-reviewed negotiation queue.

Use it before a client signature, a creator brand deal, or a vendor commitment.

AI can make the first pass easier to inspect.

It cannot tell you what the law allows or whether the deal is worth taking.

For a high-stakes contract, take the evidence table to a qualified lawyer.

Comment CLAUSE for the review-pack checklist.

## Shot list by timestamp (A-roll/B-roll)

- **0:00–0:05 — A-roll/B-roll:** Show a polished redacted contract with a highlighted payment clause and a blank checklist.
- **0:05–0:10 — B-roll:** Reveal the evidence table, missing-clause list, and negotiation queue.
- **0:10–0:18 — Screen capture:** Write five playbook rules and label preferred versus acceptable positions.
- **0:18–0:26 — Screen capture:** Redact the contract and enter role, scope, price, milestones, term, and governing law.
- **0:26–0:35 — Screen capture:** Show structured rows with exact quotes, sections, labels, confidence, and reasons.
- **0:35–0:43 — Screen capture:** Sort findings into missing, unclear, contradicted, and outside-scope buckets.
- **0:43–0:51 — Screen capture:** Turn a payment issue and an IP issue into questions and a draft reply.
- **0:51–0:58 — Screen capture:** Compare a flagged row with the source, correct one label, and escalate one item.
- **0:58–1:03 — A-roll/B-roll:** Show the review pack beside the original and deliver the lawyer and human-review boundary.

## On-screen text cues

- `A POLISHED CONTRACT CAN STILL MISS YOUR RULES`
- `WRITE THE PLAYBOOK FIRST`
- `REDACT PRIVATE DATA`
- `QUOTE THE EVIDENCE`
- `MISSING ≠ UNCLEAR`
- `BUILD THE NEGOTIATION QUEUE`
- `HUMAN: CHECK EVERY ROW`
- `AI IS NOT YOUR LAWYER`
- `COMMENT CLAUSE FOR THE CHECKLIST`

## Caption options

1. Use AI for a first contract pass, but give it your own playbook and require the exact quote behind every flag. Redact private data, verify every row, and take high-stakes questions to a qualified lawyer.
2. A generic “is this contract good?” prompt is weak. Compare the document with your rules, separate missing from unclear, and turn the result into a negotiation queue.
3. The useful contract workflow is not blind redlining. It is playbook, evidence, questions, and human approval before anyone signs.

## CTA type + exact line

- **Type:** gated comment-keyword CTA for freelancers, creators, founders, agencies, and small teams.
- **Exact line:** Comment CLAUSE for the contract review-pack checklist.

## Thumbnail text options (3)

1. CHECK YOUR RULES FIRST
2. FIND THE CLAUSE YOU MISSED
3. CONTRACT → EVIDENCE TABLE

## Risk check (claims needing cautious phrasing)

- The GritAI video is a tutorial and reports observable attention, not proof that AI contract review is accurate or legally sufficient.
- The Solo Stack video is a small-sample tool test with 28 observed views; its transcript shows a method and a human-review boundary, not a representative benchmark.
- The GitHub project is marked in build. Its README describes intended behavior and prototype progress, not a finished or independently validated product.
- The workflow does not give legal advice, decide enforceability, or replace a lawyer. Escalate high-stakes, regulated, employment, jurisdiction-sensitive, or unfamiliar contracts.
- Use synthetic or redacted files in a recording. Do not expose client data, signatures, credentials, or confidential terms.
- AI may miss definitions, cross-references, exceptions, schedules, scanned text, or interactions between clauses. Check the original document.
- Never let the model sign, send, accept, or reject a contract automatically.
- A playbook is a business preference list, not a statement of what the law requires.
- Reddit search was attempted through public access but returned an upstream error and insufficient public content; no Reddit evidence is used.

## Sources

1. GritAI Studio, **“How to Review Legal Contracts with Claude AI (Prompt Included),”** published 2025-10-03; 6,258 views and 56 likes observed through Agent-Reach on 2026-12-15. The description and subtitles show standard terms, an incoming contract, red flags, tracked changes, a risk summary, a deviation matrix, and a final legal consultation boundary. https://www.youtube.com/watch?v=D99-aPH-v9A
2. Solo Stack, **“I Tested 4 AI Contract Tools for Freelancers (Same BrightSmile Deal),”** published 2026-09-14; 28 views observed through Agent-Reach on 2026-12-15. The description and subtitles show the same sanitized freelance agreement tested across four tools, fixed deal facts, clause coverage checks, export limitations, and a human-read-before-send rule. https://www.youtube.com/watch?v=7ed_mozAid4
3. Mohamed Benoughidene, **“clause-tracer,”** GitHub repository, 12 stars and 3 forks observed on 2026-12-15; pushed 2026-12-14. The README describes a local-first contract reviewer for freelancers and small law firms with user playbooks, exact clause evidence, PII redaction, missing and unsure lists, and negotiation replies. It is explicitly marked in build. https://github.com/mohamed-benoughidene/clause-tracer
4. Repository inspection, `olufemi424/content-viewer`, `origin/main`, recent content, and open PR list, accessed 2026-12-15. The nearest item is the proposal consistency audit, which compares a multi-document proposal package; this candidate compares one incoming contract with a user-defined playbook and produces clause evidence plus a negotiation queue. https://github.com/olufemi424/content-viewer

**Deduplication record:** Inspected recent `origin/main` content and open PRs on 2026-12-15. Recent items cover proposal consistency, survey exports to action plans, screen recordings to SOPs, invoice review, client feedback, website audits, meeting-to-project plans, and client proposals. The selected workflow has a distinct input, output, and intent: one contract plus a personal clause playbook becomes an evidence-linked review pack. It does not reconcile proposal documents, summarize survey comments, or document an operational process.

**Demand confidence:** **Medium.** Two independent YouTube videos provide exact titles, channels, dates, observable metrics, and teaching or test transcripts. The public GitHub project adds a recent implementation signal with 12 stars and 3 forks and directly names freelancers and small law firms. The buyer intent is clear and the final artifact is easy to demonstrate, but the second video's attention is small and no Reddit signal could be verified. This passes the medium-demand gate without claiming high demand, legal accuracy, or guaranteed savings.

## QA Scorecard

| Criterion | Score | Check |
|---|---:|---|
| Accuracy | 5/5 | URLs, dates, observable metrics, transcript evidence, repository status, and limitations are recorded without legal or performance guarantees. |
| Demand Evidence | 4/5 | Two specific YouTube sources plus an independent GitHub implementation signal; Reddit was unavailable and not overstated. |
| Final-Result Clarity | 5/5 | The output is a playbook, evidence table, missing-and-uncertain list, negotiation queue, and reviewer mark. |
| Audience Desire | 5/5 | Freelancers and small teams recognize the risk of missing payment, IP, liability, exclusivity, or termination terms. |
| Showability | 5/5 | Playbook rules, redaction, evidence rows, labels, negotiation questions, and one corrected row are visible on screen. |
| Reproducibility | 5/5 | Inputs, playbook fields, row schema, labels, approval gate, and escalation conditions are explicit. |
| Save/Share Value | 5/5 | The checklist can be reused for client agreements, NDAs, brand deals, and vendor terms. |
| Business Relevance | 5/5 | The workflow helps people prepare focused questions without automating acceptance or legal judgment. |
| Audience Fit | 5/5 | Examples and language fit creators, freelancers, founders, agencies, and small teams. |
| Actionability | 5/5 | Six numbered steps state what the person does, what the AI knows or produces, and why it matters. |
| Record-Readiness | 5/5 | The script uses short spoken beats, a visible result, practical use, one grounded close, and one CTA. |
| Duplicate Safety | 5/5 | The source input, clause-playbook mechanism, evidence output, and negotiation intent differ from recent posts. |

**Gate result:** **Pass.** The candidate meets the medium-demand exception with clear buyer intent, a highly demonstrable final result, two verified YouTube teaching/test sources, one independent corroborating implementation signal, explicit limitations, and a human/legal review boundary.

**Editorial note:** Applied a restrained humanizer pass to the spoken copy. It opens on a familiar signing risk, uses concrete clauses instead of product hype, varies the rhythm, and keeps the final decision with the operator and qualified counsel.
