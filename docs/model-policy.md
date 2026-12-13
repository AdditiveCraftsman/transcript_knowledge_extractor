# Model selection policy

The project must not be named around, structured around, or permanently coupled to one speech model.

## Required capability metadata

Each model/backend entry should record, where known:

- model/backend name;
- exact version or commit;
- license;
- supported languages;
- voice cloning support;
- reference-audio requirements;
- CPU support;
- GPU/VRAM requirements;
- quantized variants;
- long-form support;
- streaming support;
- resumability/cache support;
- API/CLI surface;
- benchmark status on our hardware.

## Selection rule

A newer model is not automatically a better model.

Adopt a model only when it improves the project on measured criteria such as:

- speaker similarity;
- intelligibility;
- English quality;
- Spanish quality;
- code-switching stability;
- long-form continuity;
- hallucination/omission rate;
- throughput;
- memory use;
- license fit;
- operational complexity.

## Current VoiceStudio candidate set — verified 2026-12-13

VoiceStudio currently exposes a much broader engine set than the original POC assumed. Relevant cloning-capable candidates include:

- OmniVoice GGUF — 600+ languages; cloning; CUDA/MPS/CPU; useful low-memory baseline.
- OmniVoice subprocess — 600+ languages; cloning; CUDA/MPS/CPU.
- IndexTTS 2.5 — cloning; ZH/EN/JA/ES/AR; CUDA/CPU; separate model-license constraints.
- PocketTTS — cloning; EN/FR/DE/PT/IT/ES; CPU-only; gated model access.
- MOSS-TTS-v1.5 — cloning; 31 languages; CUDA/CPU.
- dots.tts — cloning; 24 languages; CUDA/CPU, platform caveats.
- Confucius4-TTS — cloning; 14 languages; CUDA/CPU.
- CosyVoice 3 — cloning-capable; CUDA/CPU.
- GPT-SoVITS — cloning-capable through its external server path.

The POC should not hard-code OmniVoice GGUF as the permanent winner. It remains the first low-resource baseline, but the benchmark harness must allow candidate substitution.

## Initial comparison set

For the target old Windows laptop, start with:

1. OmniVoice GGUF — lowest-friction local baseline.
2. PocketTTS — CPU-only multilingual fallback for EN/ES.
3. One newer cloning model that is actually practical on the available hardware or a remote/stronger worker.

Do not install every engine. Add a candidate only when it can answer a specific failed benchmark or quality question.

## Benchmark tiers

### Tier 0 — smoke test
~100–150 words.

### Tier 1 — multilingual
English, Spanish, code switching, long sentence.

### Tier 2 — long form
1,500–4,000 word chapter.

### Tier 3 — reliability
interruption/resume, repeated runs, manifest reconstruction.

## Registry

Store model/backend choices in configuration rather than source-level conditionals. A future registry can look like:

```yaml
backends:
  - id: local-primary
    adapter: ...
    model: ...
    version: ...
    enabled: true
    capabilities:
      cloning: true
      languages: [en, es]
```

Do not populate a model entry until its current documentation has been checked.
