# Migration plan

## What exists today

The current repository contains:

- one static `index.html` transcript UI;
- `youtube-transcript` as the only package dependency;
- Netlify configuration;
- a path named `netlify/functions` that is a one-byte file.

The UI expects `/.netlify/functions/get-transcript`, but no implementation is present in the repository.

## Decision

Do not fold TTS code directly into the current root layout.

Preserve the current extractor until its useful behavior is recovered, then migrate it under `apps/transcript-web/`.

## Phase 1 — establish the core

Create:

```text
src/voice_pipeline/
  ingest/
  tts/
  verify/
  manifests/
```

Add tests before adding model-specific behavior.

## Phase 2 — recover transcript ingestion

Move the existing web UI to `apps/transcript-web/`.

Recreate or replace the missing transcript backend as a proper ingestion adapter.

The web app should call a stable application API rather than contain extraction logic itself.

## Phase 3 — TTS adapter

Implement one adapter against a currently verified backend.

Do not hard-code one model into the core.

## Phase 4 — verification

Implement normalization, word alignment, WER, coverage, repetition, and truncation detection.

## Phase 5 — POC benchmark

Run the controlled benchmark described in `poc-plan.md`.

## Phase 6 — integration decision

Only after evidence exists, decide whether:

- the transcript web app remains separately deployable;
- the local TTS pipeline gets its own CLI;
- a shared API is warranted;
- a desktop/UI layer is needed.

## What Work mode should do first

1. audit this branch and current `main`;
2. scaffold the Python package and tests;
3. repair transcript ingestion separately;
4. research current candidate speech backends/models;
5. implement exactly one adapter;
6. run the Tier 0 benchmark;
7. record results before expanding scope.
