# POC execution plan

## Goal

Reach the first verified cloned audiobook chapter with the least new engineering.

The POC should answer:

1. Can an authorized voice be cloned at acceptable quality?
2. Are English, Spanish, and code switching usable?
3. Can generated speech be checked automatically against expected text?
4. Can the selected backend be controlled through a stable adapter/API?
5. Can one complete chapter be rendered reproducibly?

## Controlled source first

Do not start with historical voices.

Use controlled benchmark text:

- neutral English;
- long sentences;
- neutral Spanish;
- English/Spanish code switching.

Use roughly 800–1,500 words for preview work and 1,500–4,000 words for the first full chapter.

## Authorized reference

Use an authorized recording, preferably the operator's own voice.

Keep:

```text
reference_master.wav
reference_clone_clip.wav
reference_clone_clip.txt
```

The transcript must match the chosen reference clip.

## Experiment 1 — direct clone

Generate ~100–150 words.

Record:

- backend/model/version;
- hardware;
- actual compute device;
- reference hash;
- input character count;
- generation time;
- output duration;
- real-time factor;
- errors.

Pass if audio is produced, intelligible, recognizable, and free of obvious missing/invented phrases.

## Experiment 2 — multilingual

Run:

- English;
- Spanish;
- code switching;
- long-sentence case.

Score intelligibility, speaker similarity, naturalness, accent stability, and switching.

## Experiment 3 — verification

```text
expected text
  ↓ normalize
generated audio
  ↓ ASR
ASR transcript
  ↓ normalize
alignment + metrics
```

Compute at minimum:

- WER;
- coverage;
- extra-content ratio;
- repetition flags;
- ending/truncation check.

Classification:

- PASS: no material omissions, repetitions, invented phrases, or truncation;
- REVIEW: minor ASR/pronunciation differences without content loss;
- FAIL: dropped/duplicated sentence, substantial invented content, truncation, or low coverage.

Numeric thresholds are provisional; error type takes priority over one aggregate score.

## Experiment 4 — long form

Render one 1,500–4,000 word chapter.

Capture:

- job/run ID;
- segment count;
- generation time;
- final duration;
- cache/resume behavior if available;
- failure list;
- backend/model summary.

Listen to at least ten continuous minutes in addition to automated checks.

## Manifest

One sidecar manifest per run should contain:

```json
{
  "schema_version": "0.1",
  "source": {"sha256": "..."},
  "text": {"sha256": "..."},
  "voice": {"reference_sha256": "..."},
  "tts": {
    "backend": "...",
    "model": "...",
    "version": "...",
    "language": "..."
  },
  "output": {"file": "...", "sha256": "..."},
  "verification": {
    "asr_backend": "...",
    "wer": null,
    "coverage": null,
    "result": "PASS",
    "issues": []
  }
}
```

## POC pass gate

The POC passes when:

1. one cloning-capable backend runs on target hardware;
2. the authorized reference voice is recognizable;
3. English is intelligible;
4. Spanish is usable or a tested alternate is identified;
5. one full chapter renders;
6. no material omissions/repetitions/hallucinations are found;
7. verification detects meaningful mismatches;
8. resumability is proven if the backend claims it;
9. the run can be reconstructed from its manifest;
10. the adapter does not depend on private backend internals.

## Out of scope for the POC

Do not build yet:

- historical-person voices;
- downloader integrations;
- OCR;
- production GUI;
- database;
- model dashboard;
- job queue;
- custom cache;
- custom exporter;
- large model zoo.
