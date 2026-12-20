# CPU OpenUtau Cover Workflow Notes

## Inputs and project layout

Keep the source audio as the timing reference. Accept common audio formats supported by the chosen decoder. If the user has corrected lyrics, prefer those over ASR. A plain TXT provides text for alignment; LRC can anchor lines approximately, but each syllable still needs acoustic alignment. Keep source, stems, USTX, render, and final mix in a per-song folder so the project remains portable. Preserve the USTX-to-stem relative paths if the project format uses them.

A useful output layout is:

```text
song/
├── source/
├── stems/
│   ├── reference-vocal.wav
│   └── instrumental.wav
├── project/
│   ├── cover.ustx
│   ├── lyric-alignment.csv
│   └── alignment-report.json
├── render/
│   └── synthetic-vocal.wav
└── mix/
    ├── cover.wav
    ├── cover.mp3
    └── mix-report.json
```

Do not overwrite hand-edited USTX without a backup. Cache validity should depend on inputs and relevant settings; changing lyrics should invalidate lyric alignment and project generation but need not repeat a still-valid stem separation.

## Stage design

| Stage | Purpose | Evidence to keep |
|---|---|---|
| Decode and prepare | Normalize format/sample rate while preserving duration and channel information | source metadata, duration |
| Separate | Produce a reference vocal and instrumental | both stems, separation log |
| Transcribe | Draft lyrics and word/line timestamps | raw transcript, confidence where available |
| Note transcription | Estimate note events and MIDI pitch | notes with absolute timing |
| F0 extraction | Follow actual sung pitch | F0 samples plus voiced/unvoiced flags |
| Phoneme alignment | Place consonant/vowel boundaries on the vocal | per-syllable timing and review flags |
| USTX construction | Combine text, notes, singer, pitch and expression | editable project and report |
| Render | Produce the synthetic lead through OpenUtau/DiffSinger | render, phoneme check, log |
| Mix and export | Balance the synthetic lead with accompaniment | WAV/MP3, measured loudness and peak |

Components used in one proven CPU-oriented setup included UVR/MDX separation through audio-separator, faster-whisper in CPU INT8 mode, OpenUtau GAME note transcription, RMVPE ONNX on CPU, TIFA for Chinese phoneme alignment, an OpenUtau/DiffSinger singer, and FFmpeg-based mixing. These are examples, not mandatory choices. Check current compatibility and licenses before installing tools or redistributing any component.

## Lyrics and phoneme alignment

ASR is useful for a first pass, but it commonly misses repeated words, homophones, short interjections, and vocals masked by instruments. Ask for or create a lyric review sheet before generating the final project. Keep a CSV with at least line, character/syllable, note, onset, vowel onset, offset, confidence, and review status when practical.

Use transcript or LRC timestamps to locate phrases. Then align syllables against the vocal itself. A consonant often begins before the vowel and can be quiet; placing the whole syllable at the vowel makes the consonant sound late. Do not stretch every syllable uniformly across note duration. Check phrase tails, breaths, held vowels, repeated lyrics, and gaps.

Inspect phonemizer results after opening or validating USTX in OpenUtau. A Chinese character may map to missing, unexpected, or unsupported phones. Treat low-confidence alignment or phoneme mismatches as review items, not silent success. If lyric text changes, rerun syllable alignment and project generation.

## Notes, pitch and expression

Note transcription supplies a useful note grid but does not fully describe the source performance. F0 extraction supplies the sung contour and must distinguish voiced from unvoiced spans. Avoid filling rests with interpolated pitch. Account for octave mistakes, note-boundary offsets, vibrato, scoops, slides, and pitch-tracker errors.

Use a configurable source-following amount. A strong follow value (for example, 0.95 in the proven setup) can preserve slides and vibrato, but still needs listening and occasional correction. Check that pitch curves are relative to the note baseline and that the renderer interprets the USTX curve units as expected. Confirm source and generated audio use the same transposition; generally transpose the synthetic singer while leaving the accompaniment unchanged unless requested otherwise.

Expression can include dynamics, tension, breathiness, and phrase shaping (for example, DYN, TENC, BREC where supported). An observed short-window source energy envelope can guide dynamics; a phrase-level estimate can help distinguish sustained emphasis and soft endings. Do not derive every expressive dimension from pitch or loudness alone. Voicebanks differ, and no automatic curve can guarantee a convincing emotional performance. Preserve curves as editable data and compare renders by listening.

## CPU operation

Choose CPU builds and small or medium models that fit available memory. Limit inference threads to avoid exhausting RAM or making the desktop unusable. Reuse cached stage results when the exact inputs and settings match. First-time model downloads and CPU separation/transcription can dominate runtime; report progress by stage and keep logs. If the user needs an offline setup, download models separately and document their expected locations without bundling weights.

Avoid assuming a GPU is available merely because a package supports CUDA. Verify the selected backend and keep a CPU fallback. Do not promise a specific completion time without measuring the actual computer and track.

## Mixing lessons

The original vocal is a reference for analysis and level comparison. Do not include it in the final sum by accident. Align synthetic vocal and accompaniment at time zero and compare over active vocal regions, not over the entire song where silence skews averages.

When the lead sounds too quiet, first adjust its relative gain or presence before master normalization. A tested workflow used a 2.5 dB vocal presence offset and around 0.55 level-stability amount as starting points; expose both as settings and tune by ear. These values are examples, not universal presets. Excessive compression or dynamic normalization can pump noise, weaken consonants, and erase phrase dynamics. Use gentle processing and check short-term level variation between words and phrases.

A practical delivery target used in the example workflow was about -14 LUFS integrated and -1 dBTP, exported as stereo 44.1 kHz 24-bit WAV plus 320 kbps MP3. Treat platform requirements and user preferences as authoritative; measure the actual exports instead of trusting requested values. Do not raise integrated loudness blindly to fix a quiet vocal, since that raises the accompaniment too.

## Review and delivery

Before delivery, verify:

- The lyric text matches the intended song; review every flagged or low-confidence phrase.
- USTX opens and the singer/phonemizer resolves the intended phones.
- Consonant starts, vowels, and held endings line up when auditioned with the reference vocal.
- Note pitch and source F0 agree in voiced sections, with plausible rests and no unintended octave jumps.
- Pitch movement and expression curves remain editable and audible after rendering.
- The synthetic lead and instrumental start together and have the intended balance; the original vocal is absent unless explicitly requested.
- Final duration and sample format match the request; measure integrated LUFS and true peak and inspect clipping/artifacts.
- The hand-edited USTX, alignment report, render, final mix, and logs are retained in a clear folder structure.

## Troubleshooting by symptom

| Symptom | Inspect first | Typical correction |
|---|---|---|
| Lyrics sound misaligned | source offsets, lyric text, line timestamps, consonant/vowel boundaries | correct lyrics and per-syllable alignment; rerender before mixing |
| Singing feels robotic | flattened pitch or DYN, missing phrase variation, voicebank capability | restore useful source movement; add restrained phrase-level expression; audition alternatives |
| Pitch sounds wrong | voiced flags, octave errors, curve units, note baseline, transposition | repair F0/note mapping and verify curve interpretation |
| Vocal is consistently buried | relative lead/instrumental level, balance measurement window | raise lead presence/gain modestly and recheck master peak |
| Vocal level varies sharply | word/phrase envelope, gaps, separation artifacts | adjust boundaries and use modest compression/leveling |
| Original voice remains in final | mixer input list and stem routing | remove reference vocal from the summing bus |
| Render changes after OpenUtau upgrade | renderer/extension compatibility and logs | inspect version-specific setup and rebuild/configure the renderer as required |
| Work stops partway through | stage log and cached input fingerprints | resolve failed stage, then resume from valid completed stages |

## Privacy and rights

Only process and publish audio the user is entitled to use. Keep lyrics, source audio, stems, model weights, voicebanks, credentials, private logs, machine-specific paths, and generated songs out of the skill repository. The public skill should describe reusable methods and point users to upstream sources; it should not redistribute third-party assets.

## Upstream references

For the projects, papers, and loudness standards behind these methods, see [参考项目与文献](bibliography.md). Empirical starting parameters in this guide are not attributed to those papers.
