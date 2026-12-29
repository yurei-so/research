---
schema_version: 1
id: "prosody-022"
title: "Modular WhisperSpeech baseline and conditioning seam"
date: "2026-12-29"
status: "complete"
outcome: "positive"
question: "Can a small trainable global/local prosody adapter receive gradients through a frozen semantic-to-acoustic speech model?"
tags: ["conversational-prosody", "synthetic-audio", "prosody-fingerprint", "latency", "positive-result"]
lineage: ["prosody-020", "prosody-021"]
relations: [{"target": "prosody-020", "type": "extends", "rationale": "Applies the frozen encoder to a new stock synthesizer's waveform."}, {"target": "prosody-021", "type": "motivated-by", "rationale": "Tests a modular native conditioning interface instead of manually manipulating an existing predictor."}]
publish: true
---
# Labnote 022: Modular WhisperSpeech baseline and conditioning seam

## Architecture and hypothesis

[WhisperSpeech](https://github.com/WhisperSpeech/WhisperSpeech) separates text-to-semantic (T2S) from semantic-to-acoustic (S2A) generation, with a Vocos decoder. The S2A implementation adds its existing speaker vector to the encoded semantic sequence before decoder cross-attention. This is a candidate interface for an independent prosody condition. Prosody and emotion conditioning are listed as future work upstream. The hypothesis here concerns mechanical trainability only; perceptual transfer is a separate gate.

## Frozen components and provenance

- [WhisperSpeech implementation](https://github.com/WhisperSpeech/WhisperSpeech/tree/a45964589f0a5c7b8518b2fda1b60e334872c4bd), revision `a45964589f0a5c7b8518b2fda1b60e334872c4bd`.
- [Official checkpoint snapshot](https://huggingface.co/WhisperSpeech/WhisperSpeech/tree/0f05dcab0838f1afc061063d432c2664901a5eef): `t2s-tiny-en+pl.model` (SHA-256 `9c140ea5a622735f6bbe4d5751f9115216976f81909e13194fc1fd831a4c43d5`) and `s2a-q4-tiny-en+pl.model` (SHA-256 `fa622951961ee329b5a536462aed4aae8f52d4f082230bac79787a4956508efa`).
- [Vocos EnCodec 24 kHz](https://huggingface.co/charactr/vocos-encodec-24khz/tree/4e61d082c08045a4c11e5b148ad93b1d0c591a14), checkpoint SHA-256 `7e95bb260b74a1bfc43c52d355831c951acb81c8960e9c62b79bd2b3ab1e3a90`. Decoded using the stored codebook table and upstream backbone and ISTFT head.
- Frozen emotion2vec checkpoint from Labnote 020. Verified hashes, CPU-only inference, offline runtime, PyTorch 2.6.0, three CPU threads, stock speaker vector, no model weights modified or promoted.

## Stock rendering gate

Text: “I said the blue one.” Seed 20261229, native characters-per-second setting 15, English. The models emitted 34 semantic tokens and 4 × 98 acoustic tokens; the vocoder produced 31,360 finite samples at 24 kHz (1.307 s). Measured generation was 0.415 s T2S, 1.955 s S2A and 0.011 s Vocos, excluding model load. This is a single local CPU observation, not a performance benchmark.

A further stock listening set included questions, reassurance, excitement in the text, and narration. The two pace variants held text, speaker and random seed constant: CPS 11 produced 4.267 s; CPS 18 produced 2.667 s. Both were generated natively, not retimed audio. The listener accepted all six unblinded samples qualitatively.

## Differentiable conditioning gate

The stock waveform was encoded by emotion2vec into 65 × 768 frame features. A global mean plus centered local features were used as an oracle, with local time alignment by interpolation to the 34 semantic positions. Two separate 768→64→384 projections (linear, tanh, linear, no bias; zero-initialized final layer) added a residual only at valid semantic positions after the original speaker-conditioned S2A encoder output.

A frozen teacher-forced acoustic-token reconstruction of this one same-text synthetic example tested the adapter's mechanical behavior.

| Check | Result |
| --- | --- |
| Trainable adapter parameters | 147,456 |
| Zero-initialized logits exactly match stock | Pass |
| Global and local branch gradients finite and nonzero | Pass |
| Frozen backbone receives no parameter gradients and fingerprint unchanged after one optimizer step | Pass |
| Padding and supplied speaker vector unchanged | Pass |
| Same-example acoustic-token cross-entropy before and after a single step | 2.1055 → 2.0951 |

The fixed speaker *input* does not establish preserved speaker identity in the output. Same-example reconstruction does not establish useful learned control or generalization, and no trained adapter was retained. The result is positive only for the mechanically verified conditioning seam.

## Next evidence gate

Train on licensed, consented matched-text readings. Include no-adapter, aligned-reference, shuffled-reference and handcrafted-feature comparisons; hold out both wording and speakers. Judge intelligibility, target emphasis, contour and speaker similarity separately. Semantic token count already constrains timing (typically 25/s vs 75/s acoustic), so duration changes or pauses may require a separate T2S intervention. Neither stage has yet been trained on real reference speech.
