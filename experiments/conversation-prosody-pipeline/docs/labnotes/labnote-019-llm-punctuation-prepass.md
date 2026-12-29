---
schema_version: 1
id: "prosody-019"
title: "Constrained LLM punctuation pre-pass"
date: "2026-12-27"
status: "complete"
outcome: "negative"
question: "Can a small language model improve conversational prosody through constrained text edits alone?"
tags: ["conversational-prosody", "synthetic-audio", "blinded-review", "negative-result"]
lineage: ["prosody-018"]
relations: [{"target": "prosody-018", "type": "motivated-by", "rationale": "Revisits context-conditioned delivery with an inexpensive text-only planning stage."}]
publish: true
---
# Labnote 019: Constrained LLM punctuation pre-pass

## Protocol

Six short conversational contexts reused three target utterances across contrasting delivery intentions. A local Gemma 3 4B text editor produced candidate punctuation/stress edits; unchanged text and manually authored controls formed the comparison. All approved candidates were synthesized with Kokoro-82M, the same preset voice (af_heart), speed 1.0, and CPU inference. The preservation gate rejected changes to spoken words or phoneme letters; two manual stress candidates failed that gate. Five editor responses initially used an unsupported Unicode ellipsis, which was explicitly normalized to ASCII punctuation for the listening run. No waveform-level prosody editing was applied. Sixteen mechanically valid clips were presented with randomized labels.

## Result

One listener selected a manual control twice, the model-edited arm zero times, the stock arm zero times, and no winner in four contexts. One manual selection reflected audible difference but was perceived as hesitation rather than the intended reassurance. A manual within-utterance pause did convey the intended hesitation in the later context. Exclamation-mark controls did not establish convincing enthusiasm.

The language-model punctuation edits did not demonstrate a perceptual improvement in this pilot. The listener already knew the editor's tendency to substitute ellipses before making the randomized-label judgments, and the two rejected manual focus candidates limit the comparison. This is not a general test of LLM planning or of syntactic emphasis. It narrows the failure to this constrained punctuation interface and the way the synthesizer realizes it.

## Follow-up

Separate the representation of acoustic intent from the text markup used to realize it. Probe a frozen speech encoder on these same experimental clips, and test native acoustic controls before considering a learned prosody adapter.
