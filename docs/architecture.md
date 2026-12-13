# Architecture

## Thesis

The transcript extractor and VoiceStudio-style audiobook workflow share a common core: both convert source material into controlled text and then transform or analyze it. They belong in one repository only if the shared text/provenance layer remains independent from the UI and from any specific speech model.

## Antithesis

A direct merge of the existing static web app and a TTS POC would create accidental coupling:

- browser/UI assumptions mixed with local inference;
- Netlify deployment concerns mixed with GPU/runtime concerns;
- one model becoming the architecture;
- difficult local testing;
- harder migration to newer speech models.

## Synthesis

Use a modular pipeline with explicit boundaries.

```text
                ┌──────────────────┐
YouTube ───────▶│                  │
EPUB/PDF/text ─▶│     ingest       │
SRT/VTT ───────▶│                  │
                └────────┬─────────┘
                         │ canonical text
                         ▼
                ┌──────────────────┐
                │   normalization  │
                └────────┬─────────┘
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
     ┌────────────────┐    ┌────────────────┐
     │  TTS adapters  │    │ verification   │
     └───────┬────────┘    └───────┬────────┘
             │ audio                │ ASR/alignment
             └──────────┬───────────┘
                        ▼
               ┌─────────────────┐
               │ manifest/report │
               └─────────────────┘
```

## Suggested Python surface

```text
src/voice_pipeline/
  ingest/
    base.py
    youtube.py
    text.py
    epub.py
  tts/
    base.py
    registry.py
    adapters/
  verify/
    normalize.py
    align.py
    metrics.py
    classify.py
  manifests/
    schema.py
    hashes.py
```

## Adapter contract

A TTS adapter should expose capability metadata and a minimal render interface:

```python
class TTSAdapter:
    def capabilities(self) -> dict: ...
    def health(self) -> dict: ...
    def list_models(self) -> list[dict]: ...
    def clone_voice(self, reference_audio, transcript=None): ...
    def synthesize(self, text, voice, language=None, **settings): ...
    def synthesize_longform(self, text, voice, language=None, **settings): ...
```

Backends may implement these via local HTTP, CLI, or an SDK. Backend-specific objects must not leak into verification or ingestion modules.

## Provenance

Every output needs enough metadata to reconstruct the run:

- source hash;
- canonical-text hash;
- model/backend identity and version;
- voice-reference hash;
- settings;
- hardware/runtime route;
- output hash;
- ASR/verifier identity;
- metrics and detected issues.

## Main blind spot

Model quality and throughput on the target machine remain empirical. Architecture should make that uncertainty cheap to test rather than burying it in product code.
