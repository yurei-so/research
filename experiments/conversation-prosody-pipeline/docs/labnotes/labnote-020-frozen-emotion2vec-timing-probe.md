---
schema_version: 1
id: "prosody-020"
title: "Frozen emotion2vec acoustic timing probe"
date: "2026-12-27"
status: "complete"
outcome: "inconclusive"
question: "Do frozen emotion2vec frame representations preserve a known internal-pause cue in held-out synthetic wording?"
tags: ["conversational-prosody", "synthetic-audio", "prosody-fingerprint", "inconclusive-result"]
lineage: ["prosody-019"]
relations: [{"target": "prosody-019", "type": "reuses-data", "rationale": "Reuses its sixteen provenance-checked synthetic candidate recordings."}]
publish: true
---
# Labnote 020: Frozen emotion2vec acoustic timing probe

## Protocol

Frozen [emotion2vec base](https://huggingface.co/emotion2vec/emotion2vec_base) (revision `0c9a3152734f9d7a7a05b4ee6bfb3c109d288664`) was loaded from verified weights using CPU inference. Its pretraining approach combines global and frame-level representation objectives ([Ma et al., ACL Findings 2024](https://aclanthology.org/2024.findings-acl.931/)). The sixteen Kokoro clips from Labnote 019 were resampled from 24 kHz to 16 kHz, then encoded into finite sequences of 768-dimensional frame features at approximately 50 frames per second. No encoder parameters were trained.

An exploratory nearest-centroid pause probe used relative RMS under −40 dB and internal runs lasting at least 100 ms as labels. The two other wording groups supplied 440 training frames (6 pause frames); all readings of the third wording group were held out.

## Result

| Held-out frame result | Count |
| --- | ---: |
| Correctly identified pause frames | 6 of 9 |
| False positives | 0 of 334 |
| Balanced frame accuracy | 83.3% |

The known manual hesitation contained an RMS-defined gap at approximately 1020–1200 ms; predicted pause frames occupied 1040–1160 ms. The encoder therefore preserves a useful timing signal in this narrow diagnostic.

This is not evidence of emotion recognition, a context-conditioned prosody representation, or an advantage over RMS (which defined the labels). All clips share one synthetic voice, observations within frames are correlated, only one held-out pause is present, and no natural human utterances were used. The representation is suitable for further controlled probing, not yet an objective emotion or naturalness score.

## Follow-up

Compare these features with duration, pitch and energy baselines on consented matched-word human recordings. Hold out speakers and wording; test emphasis, timing and contour independently.
