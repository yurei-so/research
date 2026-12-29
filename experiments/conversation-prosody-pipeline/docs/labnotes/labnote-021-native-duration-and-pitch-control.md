---
schema_version: 1
id: "prosody-021"
title: "Native duration and pitch-control pilots"
date: "2026-12-27"
status: "complete"
outcome: "mixed"
question: "Can bounded interventions in a frozen TTS predictor change perceived delivery without post-hoc waveform manipulation?"
tags: ["conversational-prosody", "synthetic-audio", "blinded-review", "naturalness", "mixed-result"]
lineage: ["prosody-019", "prosody-020", "prosody-009"]
relations: [{"target": "prosody-019", "type": "extends", "rationale": "Moves from text punctuation to native duration and pitch control."}, {"target": "prosody-020", "type": "reuses-apparatus", "rationale": "Reuses the frozen encoder as a diagnostic, not an emotion score."}, {"target": "prosody-009", "type": "extends", "rationale": "Tests internal prediction controls rather than phoneme stress markup."}]
publish: true
---
# Labnote 021: Native duration and pitch-control pilots

## Native synthesis path

On Kokoro-82M, the installed duration and F0 prediction path was reproduced before changing either signal. Stock inference and the reconstructed baseline agreed numerically within 1e-6. Whole-utterance synthesis used identical phoneme sequences, fixed seeds and voice conditioning within each group. Interventions changed bounded predicted token durations and a smooth semitone contour prior to waveform decoding; the predicted noise/excitation conditioning was unchanged. No post-hoc pitch shifting, time stretching or layering was performed.

The first pilot used three groups and nine clips with stock, intended-direction and contrasting controls. All clips passed duration, finite-value, amplitude and nonzero-energy checks. A single blinded listener preferred all three intended treatments. Embedding diagnostics detected displacement but did not establish a repeatable direction (cross-phrase target displacement cosine −0.069; subdued +0.211).

## Replication

Four new utterances were rendered in two stock voices: af_heart and am_adam. Eight groups each contained stock and two opposing focus treatments, for 24 synthesized clips with randomized treatment labels. The focus treatment lengthened the target token span by 25% (subject to bounded rounding and duration checks), then applied a smooth local pitch bump up to three semitones prior to decoding.

| Naturalness preference | Groups |
| --- | ---: |
| Modified native control | 6 |
| Stock | 0 |
| Neither | 2 |

The listener preferred a modified treatment in four of four af_heart groups and two of four am_adam groups. Six explicit matching-word observations appeared in the qualitative notes, including one weak match; a weak or misplaced emphasis was also identified. The per-clip direction-label fields were left unfilled, so no complete 16-intervention accuracy is defensible. A clipping-like artifact was heard in one group despite measured peaks below full scale; the source of that artifact is unresolved.

## Interpretation

Native manipulation is mechanically feasible and sometimes yields more natural delivery than stock. The voice-specific results, missing direction labels and one-listener evaluation prevent a stronger generalization claim. The frozen encoder has not been validated as a reliable target-direction objective. Retain these results as a comparison baseline rather than continuing to tune a hard-coded control path.
