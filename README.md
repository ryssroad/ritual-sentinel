# Ritual Sentinel

> **Ask the Oracle. Verify the receipt.**

Ritual Sentinel is a public on-chain witness for Ritual Chain execution traces.

It is not a generic uptime dashboard. The MVP demonstrates one Ritual-native loop:

```text
Scheduler Wake → HTTP Evidence → Evidence Sealed → Oracle Question → LLM Diagnosis → Receipt Proof
```

The intended reaction is:

> This was not a frontend calling an AI API. This was Ritual using Ritual to explain Ritual.

## MVP shape

The Sentinel watches cheaply. The Oracle explains when summoned. The receipt remembers.

The first version focuses on:

- Scheduler heartbeat as the living pulse;
- minimal HTTP evidence through Ritual HTTP precompile `0x0801`;
- compact evidence sealing via hash + bounded metadata;
- evidence-bound Oracle questions through Ritual LLM precompile `0x0802`;
- proof drawer with tx hash, precompile address, executor/provenance data, and decoded `spcCalls` where available;
- shareable report/proof pages if time allows.

The MVP explicitly avoids:

- generic monitoring dashboard UX;
- generic public chatbot / LLM faucet;
- user accounts or private user data;
- custom user targets;
- production alerting;
- Persistent/Sovereign Agent modes;
- full Ritual infrastructure explorer.

## Specs

Start here:

- [`docs/MVP_SPEC.md`](docs/MVP_SPEC.md) — product north star and final MVP cut.
- [`docs/UI_SPEC.md`](docs/UI_SPEC.md) — frontend/page/component guidance for coding agents.
- [`docs/IMPLEMENTATION_PLAN.md`](docs/IMPLEMENTATION_PLAN.md) — staged implementation handoff.
- [`docs/TECHNICAL_NOTES.md`](docs/TECHNICAL_NOTES.md) — wider technical notes and future-scope primitives.

## Current status

Spec-first repository. Implementation has not started yet.
