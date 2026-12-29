---
schema_version: 1
id: "prosody-023"
title: "Blinded stock WhisperSpeech comparison"
date: "2026-12-29"
status: "complete"
outcome: "mixed"
question: "Does stock WhisperSpeech supply an acceptable perceptual baseline relative to stock Kokoro on new conversational utterances?"
tags: ["conversational-prosody", "synthetic-audio", "blinded-review", "naturalness", "mixed-result"]
lineage: ["prosody-022", "prosody-021"]
relations: [{"target": "prosody-022", "type": "extends", "rationale": "Tests the stock model perceptually after the mechanical gate."}, {"target": "prosody-021", "type": "motivated-by", "rationale": "Uses the previous synthesizer as a baseline rather than extending its handcrafted controls."}]
publish: true
---
# Labnote 023: Blinded stock WhisperSpeech comparison

## Protocol

Six fresh matched-text conversational utterances, each rendered once with the stock WhisperSpeech tiny T2S/S2A/Vocos path (default speaker, CPS 15) and once with stock Kokoro-82M (am_adam, speed 1.0). No adapter or modified native predictor was used. All twelve outputs passed mechanical integrity checks. The six A/B pairs were counterbalanced in randomized order, with a 1.2-second silent gap, constant per-clip gain to match RMS, and no pitch, timing or emphasis edits. The answer key was retained separately until one listener submitted judgments.

Contexts included correction of color, correction of speaker, postponing a conversation, unexpected success, reassurance, and an invitation. Only the listener received these contexts; neither stock synthesis model was provided dialogue history. The two models do not share the same speaker identity. Familiarity with the voices may weaken the nominal blinding.

## Observations

| Pair | Naturalness preferred | Explicit contextual fit preferred |
| --- | --- | --- |
| 01: color correction | Neither / not selected | Kokoro |
| 02: speaker correction | WhisperSpeech | WhisperSpeech |
| 03: postpone conversation | WhisperSpeech | Unscored |
| 04: unexpected success | Neither | Unscored |
| 05: reassurance | WhisperSpeech | Unscored |
| 06: invitation | Neither | Unscored |

Three of six naturalness decisions favored WhisperSpeech, zero favored Kokoro, and three did not produce a winner. Explicit contextual-fit labels were supplied in only two cases, one for each system. The remaining four were not scored or imputed.

The qualitative observations are more instructive than an aggregate rate. WhisperSpeech emphasized the intended color on pair 01, but its contour sounded like a question rather than a correction. Pair 04 had an unnatural onset resembling an inhale, and pair 06 had unusual rhythm. Pair 05 sounded natural despite a slow opening. The listener described the comparison voice as less expressive and explicitly identified possible voice bias. In pair 03 the preferred reading sounded reassuring even though the intended situation concerned timing.

## Interpretation

This exploratory result supports keeping WhisperSpeech as a candidate baseline: it was preferred for naturalness when a winner was chosen, yet half the trials did not yield a winner. It does not establish model superiority, speaker-independent preference, contextual reasoning, or learned prosody transfer. In particular, greater pitch variation is not necessarily appropriate expression. The emphasis-position/contour mismatch is a concrete target for the next experiment.

Reserve held-out context/word-stress examples for evaluation; train and evaluate any reference-conditioned adapter on disjoint, appropriately licensed matched recordings. Retain the stock baseline and unmodified comparisons. No source voice recordings, trained models or private review records are published with this note.
