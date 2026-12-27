# Voice Muffin models

Speech model files for [Voice Muffin](https://github.com/fbdesignpro/voice-muffin),
free voice control and dictation for Windows.

You don't need to download anything here yourself. Voice Muffin offers the
model when you turn on **GPU-enhanced recognition**. It downloads from
Hugging Face first and uses this copy if that doesn't work.

## Whisper Small (English)

Release: [`whisper-small-en-v1`](https://github.com/fbdesignpro/voice-muffin-models/releases/tag/whisper-small-en-v1)

- **Model:** OpenAI Whisper Small.en, Copyright (c) 2022 OpenAI
- **Conversion:** [Systran/faster-whisper-small.en](https://huggingface.co/Systran/faster-whisper-small.en),
  revision `d1d751a5f8271d482d14ca55d9e2deeebbae577f`
- **License:** [MIT](LICENSE)

The four model files are unmodified copies of Systran's. Voice Muffin checks
each one against a SHA-256 hash built into the app. `SHA256SUMS` lists the
same hashes, and `PROVENANCE.json` gives the original address of each file.

A release here never changes. A new version of a model gets a new tag.

## Questions and problems

Please use the [Voice Muffin issue tracker](https://github.com/fbdesignpro/voice-muffin/issues).
