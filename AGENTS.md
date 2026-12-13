# Work instructions

## Objective

Convert this repository into a maintainable media-to-voice pipeline while preserving the useful transcript-extraction capability.

## Before changing code

1. Read `README.md` and all files under `docs/`.
2. Inspect the current implementation; do not assume the Netlify backend works.
3. Confirm current model/backend documentation before adding a model-specific adapter.
4. Do not silently replace measured facts with assumptions.

## Architecture constraints

- Keep ingestion, TTS, verification, and manifests in separate modules.
- Model-specific logic belongs behind an adapter interface.
- Do not import private internals from third-party TTS applications if a public/local API exists.
- Generated audio, model weights, transcripts derived from private material, and large artifacts must not be committed.
- All voice-cloning tests must use authorized references.
- Every POC render should produce a machine-readable manifest.

## Validation order

1. controlled text;
2. authorized voice;
3. direct TTS sanity check;
4. multilingual checks;
5. verification pipeline;
6. chapter render;
7. resumability/cache behavior;
8. only then broader ingestion and historical-voice work.

## Change discipline

- Prefer small, reviewable commits.
- Add tests around normalization, alignment, coverage, repetition, and truncation.
- Record benchmark hardware and model identity/version.
- If a backend capability is uncertain, document it as unverified instead of coding around an assumption.
