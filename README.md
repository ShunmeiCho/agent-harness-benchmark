# Agent Harness Benchmark

> WIP. Structure may change. Numbers, methodology, and conclusions are pending.

Comparison study of agent harness implementations.
Primary focus: **OpenClaw** vs **Hermes Agent**.

## Why this exists

"Agent harness" is the runtime layer that drives an LLM agent's turn loop:
session, tool dispatch, permission, memory, trace.
Recent literature (e.g. WildClawBench) suggests that **the same model can score
dramatically differently depending on harness alone** — making harness a first-class
research subject, not a wrapper detail.

This repository tracks scope, methodology, and reproducible benchmarks.

## Status

- [ ] Scope finalized
- [ ] Comparison axes defined (6-dim: gateway / session / tool / harness / provider / eval)
- [ ] Environment plan
- [ ] Benchmark plan
- [ ] First numbers
- [ ] Writeup

## Structure

```
docs/         Scope, environment, comparison axes (curated public versions)
methodology/  How we compare (axes, metrics, judges)
benchmarks/   Reproducible scripts
results/      Sanitized numbers (CSV / JSON / charts)
scripts/      Trace collector, runner
figures/      Diagrams for presentation
```

## Hardware

Primary: NVIDIA DGX Spark (GB10, aarch64).
Secondary (planned): RTX 6000 Ada (x86_64).

## Affiliation

Internal research project. Authors and citation will be added when scope is signed off.

## License

MIT for code, see `LICENSE`. Documentation under MIT for now (may switch to CC-BY-4.0 later).

## Non-affiliation

Not affiliated with openclaw.ai, NousResearch, or any other third party
beyond use of their public software.
