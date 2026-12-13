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
