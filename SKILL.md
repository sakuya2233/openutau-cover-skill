---
name: openutau-cover
description: Plan, create, diagnose, or refine a CPU-friendly Chinese vocal cover workflow that separates a reference song, aligns lyrics and phonemes, builds an editable OpenUtau project, follows the source pitch and expression, renders a singer, and mixes the result.
metadata:
  short-description: CPU OpenUtau cover workflow
---

# OpenUtau CPU Cover Workflow

Use this skill when a user wants an automated or assisted vocal-cover workflow built around OpenUtau, especially on a Windows computer without a dedicated GPU. Adapt tools and paths to the user's installed versions; the process does not depend on one fixed local installation.

Read [references/workflow.md](references/workflow.md) for the stage-by-stage method, the lessons from alignment, pitch, expression, and mix revisions, and delivery checks.

## Operating principles

- Keep every stage on the same source timeline. Preserve the original duration and account for encoder delay or leading silence before comparing stems, notes, or renders.
- Prefer correct user-supplied lyrics. Treat ASR output as a draft, especially for homophones, repeated phrases, backing vocals, and dense arrangements.
- Use sentence or line timestamps only to place lyric groups. Refine each syllable's consonant onset, vowel onset, and ending against the separated vocal.
- Treat the note sequence and the sung pitch as separate evidence. Use note transcription for note boundaries and an actual voiced/unvoiced F0 track for bends, vibrato, and rests.
- Keep the result editable in USTX. Preserve an original vocal reference track for comparison when useful, but do not accidentally include it in the final mix.
- Build expression from the source where possible. Avoid flattening every note to a constant pitch or dynamics value; the singer voicebank still limits how much emotion can transfer.
- Make mix balance adjustable. If the synthetic lead is quiet or uneven, inspect the vocal/instrumental balance and short-term level variation before raising final loudness, which affects both stems.
- Preserve user-edited projects. Reuse completed analysis stages when valid and make a backup before rebuilding a project that may contain manual edits.
- Separate reusable guidance from local assets. Never copy songs, lyrics, generated stems, voicebanks, model weights, private paths, credentials, or bundled runtimes into a public skill repository.

## Workflow

1. Establish the user's platform, CPU and memory limits, available OpenUtau renderer, singer/voicebank, and intended output. On a CPU-only machine, use CPU-compatible model builds and modest thread counts; explain that first-run model loading and separation can take much longer than rendering.
2. Prepare a stable audio reference and keep all derived files aligned to its timeline.
3. Separate lead vocal and accompaniment. Listen for instrumental bleed and accompaniment damage; imperfect separation can affect lyrics, F0, and mix decisions downstream.
4. Transcribe lyrics, then prefer corrected TXT or LRC supplied by the user. LRC timestamps are line anchors, not phoneme boundaries.
5. Obtain note timing and pitch from note transcription, then extract source F0 with voiced/unvoiced flags. Do not interpolate pitch through silence.
6. Align syllables/phonemes to the vocal. Review low-confidence spans and verify that each lyric maps to the intended note and singer phonemizer output.
7. Generate USTX with source-following pitch and expression curves. Keep timing, lyrics, note pitch, and expressive deviations independently editable.
8. Render through the installed OpenUtau/DiffSinger setup. Check the renderer's phoneme output and logs; fix lyric or phonemizer problems before treating the render as a mix issue.
9. Mix the synthetic vocal with the instrumental. Balance the lead first, then use gentle compression or level stabilization only as needed. Keep the original vocal out of the sum unless the user explicitly requests it.
10. Deliver the editable project, aligned stems, final audio, and a concise report. Follow the check list in the reference.

## Diagnose common feedback

- **Lyrics sound late or early:** verify the source/stem timeline and lyric text first, then inspect consonant and vowel boundaries in the alignment report. Correct line-level timestamps alone may not fix within-line drift.
- **Pitch sounds strange:** compare source F0 and note pitch in voiced regions; check octave errors, unvoiced gaps, transposition, and whether expressive curves were clamped or flattened.
- **Singing sounds stiff:** retain source pitch movement and phrase-level dynamics; add or tune tension/breathiness curves only when the voicebank supports them. Do not promise emotional imitation from F0 alone.
- **Vocal is too quiet:** compare vocal and instrumental levels over the same active regions and adjust vocal gain/presence before master loudness normalization.
- **Vocal jumps in and out:** inspect short-window level changes and gaps between phonemes. Apply moderate leveling/compression with a conservative setting so consonants and phrase dynamics remain audible.

When exact software versions or command-line flags matter, inspect the installed tool's help or documentation instead of assuming that another setup has the same interface.
