# Work mode handoff

## Objective

Turn this repository from a single-purpose YouTube transcript page into a modular media-to-voice pipeline without breaking the existing extractor.

## Working branch

`work/voice-pipeline-migration`

Do not make migration work directly on `main` until the architecture and first POC are reviewed.

## Current repository reality

The original repository is intentionally small:

- `index.html` contains the complete static UI.
- `package.json` only declares `youtube-transcript`.
- `netlify.toml` points at `netlify/functions`.
- `netlify/functions` is currently a one-byte placeholder file, not a function directory.
- the browser calls `/.netlify/functions/get-transcript`, so the deployed backend path must be repaired before treating the extractor as a working module.

## First Work-mode task

1. Inspect every file on this branch.
2. Preserve the current extractor UI behavior.
3. Repair transcript extraction as an isolated module/service.
4. Introduce a clean project layout:
   - `apps/` for user-facing surfaces;
   - `src/transcript/` for transcript acquisition/cleanup;
   - `src/voice/` for VoiceStudio client/adapters;
   - `src/verify/` for ASR alignment and integrity checks;
   - `src/manifests/` for provenance;
   - `benchmarks/` for T01/T03/T07/T10 and later fixtures;
   - `docs/` for architecture and decisions.
5. Keep model choice configuration-driven.
6. Implement only the minimum code needed for the first verified clone benchmark.
7. Do not add GUI frameworks, databases, queues, historical-voice workflows, or download integrations yet.

## Definition of first useful milestone

From one controlled text sample and one authorized voice reference, the repo can:

- invoke one configured VoiceStudio backend;
- generate speech;
- transcribe the result;
- compare expected vs generated content;
- write a manifest;
- report PASS / REVIEW / FAIL.

## Important design rule

Transcript extraction and audiobook generation are related but distinct capabilities.

Merge them at the repository/product level, not by mixing implementation concerns. A transcript should become just one possible text source alongside EPUB/text/manual input.

## Review gate

Before merging to `main`, show:

- repaired transcript extraction;
- proposed package/folder boundaries;
- one adapter interface;
- one successful T01 run;
- verification output;
- manifest example;
- documented hardware/model result.
