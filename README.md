# Elder-Friendly Hindi–English Video Dubbing Pipeline

*🚧 Work in progress — actively being developed and evaluated.*

An end-to-end automated dubbing pipeline that converts Hindi content into naturally synthesized English speech (and vice versa), designed for accessibility: elderly viewers often struggle with code-switched audio or subtitle-heavy content, and this project replaces the original speech track with a synthesized dub rather than requiring the viewer to read.

**Team project** — built with Ashish Varma and Laasya Reddy.

## Pipeline overview
Diarization → ASR → Translation → TTS → Muxing

- **Diarization:** pyannote — segments speech by speaker
- **ASR:** WhisperX — timestamp-accurate speech recognition across accents and noise conditions
- **Translation:** NLLB-200 — low-resource-friendly Hindi↔English translation
- **TTS:** F5-TTS with zero-shot voice cloning, selected after benchmarking six candidate TTS engines on prosody naturalness, phonemic accuracy, and latency
- **Sync:** duration-aware text rewriting + Silero VAD-based segmentation to preserve lip-sync coherence
- **Muxing:** FFmpeg — reassembles the synthesized track into the source video

## Current status
- Core pipeline stages (diarization, ASR, translation, TTS, muxing) are implemented and functional
- Built a 36-clip Indian-speaker voice reference library across gender/age cohorts for speaker-conditioned cloning
- **In progress:** finalizing the end-to-end pipeline (expected complete within the coming week)
- **Next steps:** WER/CER/RTF evaluation and MOS perceptual scoring on test clips, followed by baseline comparisons against other TTS systems

## Planned outcome
Targeting a research paper submission to a Rank C conference (O-COCOSDA or LREC-COLING) once evaluation is complete.

## Tech stack
Python, WhisperX, NLLB-200, pyannote, F5-TTS, Silero VAD, FFmpeg

## Team
Ashish Varma · Jandhyala Dhanya · Laasya Reddy
