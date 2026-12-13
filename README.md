# Media Voice Pipeline

This repository is being expanded from a YouTube transcript extractor into a reproducible media-to-voice pipeline.

## Current state

The existing application is a static transcript-extractor UI. Its frontend calls `/.netlify/functions/get-transcript`, but the repository currently does not contain that function implementation; `netlify/functions` is a one-byte file rather than a function directory.

Do not treat the current `main` branch as a working backend baseline.

## Target system

The project should support a pipeline like:

```text
source media / book / transcript
        ↓
ingestion + normalization
        ↓
controlled canonical text
        ↓
TTS model adapter
        ↓
chapter / segment render
        ↓
ASR verification
        ↓
integrity report + manifest
```

The transcript extractor becomes one ingestion adapter, not the whole product.

## Design rules

1. Keep ingestion, synthesis, verification, and presentation separate.
2. Do not hard-code one TTS model into the application.
3. Select models by capability and measured benchmark results.
4. Use only authorized voice references.
5. Preserve source text, hashes, settings, outputs, and verification results in manifests.
6. Prefer public/local APIs or adapters over importing internals from third-party applications.
7. Prove the smallest POC before adding GUI, queues, databases, historical voices, or download integrations.

## Planned repository shape

```text
apps/
  transcript-web/          # existing web extractor, migrated later

src/
  voice_pipeline/
    ingest/
    tts/
    verify/
    manifests/

benchmarks/
  text/
  references/

docs/
  architecture.md
  migration-plan.md
  poc-plan.md
  model-policy.md

outputs/                   # gitignored generated artifacts
```

## First milestone

Produce one verified cloned-voice chapter from controlled text:

- authorized reference voice;
- one model adapter;
- English baseline;
- Spanish/code-switching check;
- ASR transcript verification;
- manifest with hashes and settings;
- resumability test if the selected backend supports it.

See `docs/poc-plan.md`.

## Branch strategy

- `main`: preserve current extractor until migration is validated.
- `work/voice-pipeline-migration`: architecture and migration work.
- feature branches should target the migration branch until the replacement path is proven.
