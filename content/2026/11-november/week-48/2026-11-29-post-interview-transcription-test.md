---
title: "Test Speaker-Labeled Interview Transcripts Before Editing"
status: idea
stage: research-complete
platform: youtube-shorts|tiktok|instagram-reels|linkedin
content_type: show-and-tell-workflow
pillar: ai-workflows
goal: attract-leads
publish_date: 2026-11-29
cta_keyword: TRANSCRIPT
audience: freelance-video-editors
difficulty: intermediate
created: 2026-11-29
modified: 2026-11-29
tags:
  - gemini-transcribe
  - vercel-ai-gateway
  - interview-editing
  - speech-to-text
  - workflow
---

## Audience + difficulty
- **Audience:** freelance video editors who repeatedly turn two-person interviews into selects, captions, and rough cuts.
- **Difficulty:** intermediate; requires a Vercel AI Gateway account, AI SDK 7, an approved non-sensitive audio file, and a human editor.
- **Input:** one 60-second two-speaker interview sample plus an approved list of names or specialist terms.
- **Output:** a timestamped, speaker-labeled transcript that the editor checks against the audio before using it for selects or captions.
- **Workflow score:** Trigger 5/5 | Input clarity 5/5 | Mechanism 5/5 | Output clarity 5/5 | Human gate 5/5 | Evidence 5/5 | Reproducibility 4/5 | Audience value 5/5 | 35–45s showability 5/5 = **44/45**.
- **Evidence status:** Sheet launch and model capabilities **verified** against Vercel's dated August 26 changelog; 85-plus language detection, custom vocabulary, speaker identification, word-level timestamps, recorded-versus-live model split, and AI SDK requirement **verified** in the same source and corroborated by current Google model documentation, accessed 2026-11-29. The sample transcript result is **illustrative** until reproduced on the editor's own audio.
- **Reproducibility gate:** use an approved 60-second two-speaker clip, run the recorded-audio model through current AI SDK packages, add only necessary custom vocabulary, compare speaker labels and timestamps against the source audio, and do not generate captions or edit decisions until a human passes the sample.
- **Duplicate gate:** passed on 2026-11-29. No post from the previous 30 days uses recorded-audio transcription, custom vocabulary, speaker labels, and timestamp verification to prepare interview edits. Recent voice coverage tested latency and multilingual synthesis, not transcript-to-edit preparation.

## Why now (1 sentence)
Vercel's August 26 AI Gateway release made Google's recorded and live Gemini 3.5 Transcribe models available through AI SDK 7, including speaker identification and word-level timestamps for complete recordings.

## 3 hook options (<12 words each)
1. Test your interview transcript before editing from it.
2. Speaker labels can speed edits—after one accuracy check.
3. Turn interviews into reviewable selects, not blind transcripts.

## Final record-ready script
Test your interview transcript before editing from it.

Gemini 3.5 Transcribe can label speakers, add word-level timestamps, detect more than eighty-five languages, and learn uncommon names from custom vocabulary.

For a freelance editor, start with one approved sixty-second, two-speaker clip.

Run the recorded-audio model through Vercel AI Gateway, then compare every speaker switch, name, and timestamp against the source audio.

Only after that check should the transcript drive selects or captions.

If you edit interviews every week, save this sixty-second transcript test.

## Shot list by timestamp (A-roll/B-roll)
- **0:00–0:03 — A-roll:** Point from an interview waveform to a transcript with a warning icon.
- **0:03–0:06 — B-roll:** Show the dated Vercel changelog headline.
- **0:06–0:09 — B-roll:** Highlight recorded and live model names.
- **0:09–0:12 — B-roll:** Reveal two speaker labels beside transcript lines.
- **0:12–0:15 — B-roll:** Zoom into word-level timestamps.
- **0:15–0:18 — B-roll:** Flash the 85-plus language note.
- **0:18–0:21 — B-roll:** Add an uncommon name to custom vocabulary.
- **0:21–0:24 — B-roll:** Trim an approved interview to sixty seconds.
- **0:24–0:27 — B-roll:** Send the sample through the recorded-audio model.
- **0:27–0:30 — B-roll:** Compare the first speaker switch with the waveform.
- **0:30–0:33 — B-roll:** Check a name against the source audio.
- **0:33–0:36 — B-roll:** Check a timestamp, then mark the sample pass or fail.
- **0:36–0:39 — B-roll:** Unlock selects and captions only after a pass.
- **0:39–0:42 — A-roll:** Deliver the gated save CTA over the test checklist.

## On-screen text cues
- `Don't edit from an unchecked transcript`
- `Recorded model: labels + timestamps`
- `60 seconds • 2 speakers`
- `Add names to custom vocabulary`
- `Check switches • names • timestamps`
- `Human pass before selects or captions`
- `Edit interviews weekly? Save this test`

## Caption options
1. A fast transcript only helps when speaker switches, names, and timestamps survive a check against the source audio.
2. Pilot interview transcription on sixty seconds before it drives selects, captions, or a full rough cut.
3. Custom vocabulary can help with uncommon names, but the editor still owns the accuracy gate.

## CTA type + exact line
- **Type:** gated save CTA; only for editors who repeatedly prepare interview footage.
- **Exact line:** If you edit interviews every week, save this sixty-second transcript test.

## Thumbnail text options (3)
1. TEST BEFORE YOU EDIT
2. CHECK THE SPEAKER LABELS
3. 60-SECOND TRANSCRIPT TEST

## Risk check (claims needing cautious phrasing)
- Say the recorded-audio model supports speaker identification and word-level timestamps; do not imply the live streaming model provides the same metadata.
- More than 85 languages, code-switch detection, and custom vocabulary are vendor-documented capabilities, not guarantees of accuracy on every accent, recording, or specialist term.
- The sample output is illustrative until tested on the editor's own approved audio; never invent an accuracy rate or time-saving result.
- Confirm current model access, AI SDK compatibility, pricing, audio limits, and provider behavior before scaling beyond the pilot.
- Obtain permission to process the recording, minimize sensitive material, and follow client confidentiality and retention rules.
- Keep the human gate: transcript output must not automatically create captions, selects, or edit decisions.

## Sources
- https://vercel.com/changelog/gemini-3-5-transcribe-now-available-on-ai-gateway — **verified**, Sheet source URL; published 2026-08-26 and accessed 2026-11-29. Confirms the recorded/live model split, 85-plus languages, custom vocabulary, speaker identification, word-level timestamps, and AI SDK 7 workflow.
- https://ai.google.dev/gemini-api/docs/models/gemini-3.5-transcribe — **verified**, current official Google model documentation accessed 2026-11-29. Corroborates model capabilities and constraints.
- https://ai.google.dev/gemini-api/docs/generate-content/transcribe — **verified**, current official Google transcription guide accessed 2026-11-29. Corroborates the recorded-audio implementation and reviewable transcript workflow.

## QA Scorecard
- Accuracy: 5/5 — claims are limited to vendor-documented capabilities, with recorded/live distinctions and uncertainty preserved.
- Specificity: 5/5 — defines one editor, one clip length, two speakers, three checks, and one downstream gate.
- Clarity: 5/5 — follows one sample from approved audio through transcript verification to an edit decision.
- Actionability: 5/5 — names prerequisites, pilot scope, evidence checks, and a human stop rule.
- Format match: 5/5 — exact headings, ordered schema, bullet URLs, 3-second visual changes, and one gated CTA are present.
- Creator usefulness: 5/5 — converts transcription features into a bounded interview-preparation workflow an editor can demonstrate.
- Evidence quality: 5/5 — the dated Sheet source was revalidated and corroborated by current first-party Google documentation.
- Duplicate safety: 5/5 — no prior 30-day post matches the tool, problem, result, and angle.
- Reproducibility: 4/5 — the sample is tightly specified, but account access, provider behavior, and transcript quality must be confirmed locally.
